# Log Analyzer MVP - Product Requirements Document

## Overview

A web application for analyzing application and system/infrastructure logs. Enables developers and DevOps engineers to quickly search, filter, visualize, and trace issues across log data.

## Target Users

- **Developers** debugging application issues
- **DevOps engineers** investigating infrastructure problems
- **SREs** performing root cause analysis

## MVP Features

### P0 - Core (Must Have)

#### Log Ingestion
- **File upload**: Drag-and-drop or click to upload `.log`, `.txt`, `.json` files (up to 50MB)
- **Paste text**: Text area for pasting log snippets directly

#### Log Parsing
Automatic format detection and parsing for:
- JSON structured logs (one object per line)
- Syslog format
- Nginx access/error logs
- Apache access/error logs
- Generic timestamped logs

#### Search & Filter
- **Text search**: Full-text search across all log fields
- **Regex support**: Toggle for regex-based search
- **Log level filter**: Checkboxes for debug/info/warn/error
- **Time range**: Date-time pickers for start/end bounds
- **Clear filters**: One-click reset

#### Log Viewer
- Virtualized scrollable table (handles 100k+ entries)
- Columns: Timestamp, Level, Source, Message
- Syntax highlighting by log level
- Expand row to see full raw log + metadata
- Copy single log entry

### P1 - Enhanced (Should Have)

#### Visualization
- **Log volume chart**: Line chart showing log count over time (auto-bucketed)
- **Error rate chart**: Percentage of error/warn logs over time
- **Level distribution**: Pie chart of log levels

#### Root Cause Analysis
- **Correlation ID tracking**: Filter by correlation/request ID
- **Trace view**: Timeline view of related logs

## User Flows

### Primary Flow: Upload and Analyze
1. User lands on app → sees upload area
2. Drops log file or pastes text
3. Logs parse and display in table
4. User applies filters to narrow down
5. User clicks row to expand details
6. User views charts for patterns

### Secondary Flow: Trace Request
1. User finds error log entry
2. Clicks correlation ID link
3. Filters to show all related logs
4. Views trace timeline

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Initial load | < 2s |
| Parse 10k lines | < 1s |
| Filter 100k logs | < 200ms |
| Browser support | Chrome, Firefox, Safari (latest 2 versions) |
| Responsive | Desktop-first, functional on tablet |

## Requirements

### Functional Requirements

#### Ingestion
| ID | Requirement |
|----|-------------|
| FR-1 | The system SHALL accept log files via drag-and-drop upload |
| FR-2 | The system SHALL accept log files via file picker dialog |
| FR-3 | The system SHALL accept pasted log text via text input |
| FR-4 | The system SHALL support .log, .txt, and .json file extensions |
| FR-5 | The system SHALL support files up to 50MB in size |
| FR-6 | The system SHALL NOT require user authentication to use |

#### Parsing
| ID | Requirement |
|----|-------------|
| FR-10 | The system SHALL automatically detect log format |
| FR-11 | The system SHALL parse JSON-structured logs (one object per line) |
| FR-12 | The system SHALL parse syslog format |
| FR-13 | The system SHALL parse nginx access and error logs |
| FR-14 | The system SHALL parse Apache access and error logs |
| FR-15 | The system SHALL extract timestamp, level, and message from logs |
| FR-16 | The system SHALL normalize log levels to debug/info/warn/error |
| FR-17 | The system SHALL preserve original raw log content |
| FR-18 | The system SHALL NOT discard unrecognized log formats |

#### Search & Filter
| ID | Requirement |
|----|-------------|
| FR-20 | The system SHALL provide full-text search across log content |
| FR-21 | The system SHALL support regex-based search |
| FR-22 | The system SHALL allow filtering by log level |
| FR-23 | The system SHALL allow filtering by time range |
| FR-24 | The system SHALL allow filtering by correlation/request ID |
| FR-25 | The system SHALL provide one-click filter reset |
| FR-26 | The system SHALL NOT require exact match for text search |

#### Log Viewer
| ID | Requirement |
|----|-------------|
| FR-30 | The system SHALL display logs in a scrollable table |
| FR-31 | The system SHALL show timestamp, level, source, and message columns |
| FR-32 | The system SHALL color-code logs by level |
| FR-33 | The system SHALL allow expanding rows to see full details |
| FR-34 | The system SHALL allow copying individual log entries |
| FR-35 | The system SHALL support viewing 100,000+ log entries |

#### Visualization
| ID | Requirement |
|----|-------------|
| FR-40 | The system SHALL display log volume over time as a chart |
| FR-41 | The system SHALL display error rate over time as a chart |
| FR-42 | The system SHALL display log level distribution |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR-1 | The system SHALL load initial page in under 2 seconds |
| NFR-2 | The system SHALL parse 10,000 log lines in under 1 second |
| NFR-3 | The system SHALL filter 100,000 logs in under 200ms |
| NFR-4 | The system SHALL work in Chrome, Firefox, Safari (latest 2 versions) |
| NFR-5 | The system SHALL be usable on desktop and tablet screens |
| NFR-6 | The system SHALL NOT require a backend server |
| NFR-7 | The system SHALL NOT persist data between sessions |
| NFR-8 | The system SHALL NOT transmit log data to external servers |

### Out of Scope (SHALL NOT)

| ID | Requirement |
|----|-------------|
| OOS-1 | The system SHALL NOT support real-time log streaming |
| OOS-2 | The system SHALL NOT provide alerting or notifications |
| OOS-3 | The system SHALL NOT require user accounts |
| OOS-4 | The system SHALL NOT support cloud provider log formats (CloudWatch, GCP, Azure) |
| OOS-5 | The system SHALL NOT provide log export functionality |
| OOS-6 | The system SHALL NOT support multi-user collaboration |

## Success Metrics

- User can go from file upload to finding specific error in < 30 seconds
- Successfully parses 90%+ of common log formats without config
- Handles files up to 50MB without browser crash

## Open Questions

1. Should we support multi-file upload for comparing logs?
2. Maximum file size limit based on browser memory constraints?
3. Dark mode from launch or post-MVP?
