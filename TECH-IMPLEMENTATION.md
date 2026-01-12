# Log Analyzer MVP - Technical Implementation

## Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | React 18 + TypeScript | Type safety, ecosystem |
| Build | Vite | Fast dev experience |
| Styling | Tailwind CSS | Utility-first, rapid UI |
| Components | shadcn/ui | Accessible, customizable |
| Charts | Recharts | React-native, simple API |
| Virtualization | @tanstack/react-virtual | Handle large lists |
| State | Zustand | Lightweight, simple |
| Date handling | date-fns | Tree-shakeable |

**No backend required** - all processing happens client-side in the browser.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     React Application                        │
├─────────────────────────────────────────────────────────────┤
│  Components                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │UploadZone│ │FilterBar │ │ LogTable │ │ ChartPanel    │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └───────┬───────┘  │
│       │            │            │               │           │
├───────┴────────────┴────────────┴───────────────┴───────────┤
│  Hooks                                                       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐    │
│  │useLogStore  │ │useSearch    │ │useChartData         │    │
│  └─────────────┘ └─────────────┘ └─────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│  Core Services                                               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐    │
│  │LogParser    │ │SearchEngine │ │LogStore (Zustand)   │    │
│  └─────────────┘ └─────────────┘ └─────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Data Model

```typescript
// Core log entry - normalized from any format
interface LogEntry {
  id: string;                    // Generated UUID
  timestamp: Date | null;        // Parsed timestamp
  level: LogLevel;               // Normalized level
  message: string;               // Main log message
  source?: string;               // File, service, or component
  correlationId?: string;        // Request/trace ID
  raw: string;                   // Original unparsed line
  metadata: Record<string, unknown>; // Extra fields
  lineNumber: number;            // Original line number
}

type LogLevel = 'debug' | 'info' | 'warn' | 'error' | 'unknown';

// Filter state
interface FilterState {
  search: string;
  isRegex: boolean;
  levels: LogLevel[];
  startTime: Date | null;
  endTime: Date | null;
  correlationId: string | null;
}

// Store state
interface LogStore {
  entries: LogEntry[];
  filters: FilterState;
  filteredEntries: LogEntry[];   // Derived/memoized
  isLoading: boolean;
  parseError: string | null;
  
  // Actions
  loadLogs: (content: string) => void;
  setFilter: (filter: Partial<FilterState>) => void;
  clearFilters: () => void;
  clear: () => void;
}
```

## File Structure

```
src/
├── components/
│   ├── UploadZone.tsx        # Drag-drop + paste input
│   ├── FilterBar.tsx         # Search, level, time filters
│   ├── LogTable.tsx          # Virtualized log table
│   ├── LogRow.tsx            # Single log row + expand
│   ├── LogDetail.tsx         # Expanded log view
│   ├── ChartPanel.tsx        # Container for charts
│   ├── VolumeChart.tsx       # Logs over time
│   └── LevelChart.tsx        # Level distribution
├── hooks/
│   ├── useLogStore.ts        # Zustand store hook
│   └── useChartData.ts       # Aggregate data for charts
├── lib/
│   ├── parser/
│   │   ├── index.ts          # Format detection + dispatch
│   │   ├── json.ts           # JSON log parser
│   │   ├── syslog.ts         # Syslog parser
│   │   ├── nginx.ts          # Nginx access/error parser
│   │   └── generic.ts        # Fallback timestamp parser
│   ├── search.ts             # Filter/search logic
│   └── utils.ts              # Helpers
├── types/
│   └── index.ts              # TypeScript interfaces
├── App.tsx
├── main.tsx
└── index.css                 # Tailwind imports
```

## Key Implementation Details

### Log Parser

```typescript
// lib/parser/index.ts
export function parseLogs(content: string): LogEntry[] {
  const lines = content.split('\n').filter(Boolean);
  const format = detectFormat(lines.slice(0, 10));
  
  const parser = {
    json: parseJsonLog,
    syslog: parseSyslog,
    nginx: parseNginx,
    generic: parseGeneric,
  }[format];
  
  return lines.map((line, i) => ({
    ...parser(line),
    id: crypto.randomUUID(),
    lineNumber: i + 1,
    raw: line,
  }));
}

function detectFormat(sample: string[]): string {
  // Try JSON first
  if (sample.every(l => l.trim().startsWith('{'))) return 'json';
  // Check syslog pattern
  if (sample.some(l => /^[A-Z][a-z]{2}\s+\d+/.test(l))) return 'syslog';
  // Check nginx combined format
  if (sample.some(l => /^\d+\.\d+\.\d+\.\d+\s+-/.test(l))) return 'nginx';
  return 'generic';
}
```

### Search Engine

```typescript
// lib/search.ts
export function filterLogs(
  entries: LogEntry[],
  filters: FilterState
): LogEntry[] {
  return entries.filter(entry => {
    // Level filter
    if (!filters.levels.includes(entry.level)) return false;
    
    // Time range
    if (filters.startTime && entry.timestamp < filters.startTime) return false;
    if (filters.endTime && entry.timestamp > filters.endTime) return false;
    
    // Correlation ID
    if (filters.correlationId && entry.correlationId !== filters.correlationId) {
      return false;
    }
    
    // Text/regex search
    if (filters.search) {
      const target = `${entry.message} ${entry.raw}`;
      if (filters.isRegex) {
        try {
          return new RegExp(filters.search, 'i').test(target);
        } catch {
          return false;
        }
      }
      return target.toLowerCase().includes(filters.search.toLowerCase());
    }
    
    return true;
  });
}
```

### Virtualized Table

```typescript
// components/LogTable.tsx
import { useVirtualizer } from '@tanstack/react-virtual';

export function LogTable({ entries }: { entries: LogEntry[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  
  const virtualizer = useVirtualizer({
    count: entries.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40,
    overscan: 20,
  });

  return (
    <div ref={parentRef} className="h-[600px] overflow-auto">
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map(virtualRow => (
          <LogRow
            key={virtualRow.key}
            entry={entries[virtualRow.index]}
            style={{
              position: 'absolute',
              top: virtualRow.start,
              height: virtualRow.size,
            }}
          />
        ))}
      </div>
    </div>
  );
}
```

## Implementation Phases

### Phase 1: Foundation (Day 1-2)
- [ ] Project setup (Vite + React + TS + Tailwind)
- [ ] Install dependencies (shadcn/ui, zustand, recharts)
- [ ] Core types and interfaces
- [ ] Basic log parser (JSON + generic)
- [ ] Zustand store skeleton

### Phase 2: Core UI (Day 3-4)
- [ ] UploadZone component (drag-drop + paste)
- [ ] LogTable with virtualization
- [ ] LogRow with expand/collapse
- [ ] Basic FilterBar (search + levels)

### Phase 3: Search & Filter (Day 5)
- [ ] Text search implementation
- [ ] Regex toggle
- [ ] Time range filter
- [ ] Level checkboxes
- [ ] Filter performance optimization

### Phase 4: Visualization (Day 6)
- [ ] VolumeChart (logs over time)
- [ ] LevelChart (pie chart)
- [ ] Chart data aggregation hooks

### Phase 5: Polish (Day 7)
- [ ] Additional parsers (syslog, nginx)
- [ ] Correlation ID filter
- [ ] Error handling & edge cases
- [ ] Responsive tweaks
- [ ] Performance testing with large files

## Performance Considerations

1. **Web Workers**: Move parsing to worker thread for files > 5MB
2. **Debounced search**: 150ms debounce on filter input
3. **Memoization**: useMemo for filtered results, chart data
4. **Lazy charts**: Only render charts when panel is open
5. **Index building**: Pre-index correlation IDs for O(1) lookup

## Commands

```bash
# Setup
npm create vite@latest log-analyzer -- --template react-ts
cd log-analyzer
npm install
npx shadcn-ui@latest init

# Dependencies
npm install zustand @tanstack/react-virtual recharts date-fns

# Dev
npm run dev

# Build
npm run build
```
