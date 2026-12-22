# Spec Delta

## Purpose

Shows which nodes can run jobs, how large they are, and how much of each one is in use.

## ADDED Requirements

### Requirement: List nodes
The system SHALL list every configured node, in configured order, with its name, status, total CPU and memory, and used CPU and memory.

#### Scenario: Idle node
- **WHEN** a client lists nodes and no jobs are SCHEDULED or RUNNING on a node
- **THEN** that node shows zero used CPU and zero used memory

#### Scenario: Busy node
- **WHEN** a node has one RUNNING job that requests 1000 millicores and 512 MB
- **THEN** that node shows 1000 millicores and 512 MB used

### Requirement: Show nodes in the web app
The web app SHALL show each node's status and usage, and update them without a page reload.

#### Scenario: Usage changes
- **WHEN** the nodes page is open and a job starts on a node
- **THEN** that node's used CPU and memory update within 5 seconds

#### Scenario: No nodes
- **WHEN** a user opens the nodes page before any scheduler has started
- **THEN** the page says that no nodes are available and that the scheduler may not be running
