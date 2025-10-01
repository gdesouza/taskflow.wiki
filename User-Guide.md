# User Guide

This guide provides a comprehensive overview of how to use Taskflow, covering all the commands and features.

## Task Management

Taskflow provides a rich set of commands to manage your tasks.

### `taskflow task add`

Adds a new task.

**Usage:**

```bash
taskflow task add [title] --due-date [RFC3339 format]
```

**Example:**

```bash
taskflow task add "Buy milk" --due-date "2025-10-01T10:00:00Z"
```

### `taskflow task list`

Lists all tasks.

**Usage:**

```bash
taskflow task list
```

### `taskflow task done`

Marks a task as done.

**Usage:**

```bash
taskflow task done
```

This command will prompt you to select a task to mark as done.

### `taskflow task edit`

Edits a task's title.

**Usage:**

```bash
taskflow task edit
```

This command will prompt you to select a task to edit.

### `taskflow task search`

Searches for tasks.

**Usage:**

```bash
taskflow task search [query]
```

**Example:**

```bash
taskflow task search "milk"
```

### `taskflow task stats`

Shows task statistics.

**Usage:**

```bash
taskflow task stats
```

### `taskflow task prioritize`

Prioritizes tasks based on due dates and calendar events.

**Usage:**

```bash
taskflow task prioritize
```

### `taskflow task schedule`

Creates tasks from calendar events.

**Usage:**

```bash
taskflow task schedule
```

### `taskflow task interactive`

Starts interactive mode.

**Usage:**

```bash
taskflow task interactive
```

This mode provides a more user-friendly interface for managing tasks.

### `taskflow task completion`

Generates a completion script for your shell.

**Usage:**

```bash
taskflow task completion [bash|zsh|fish|powershell]
```

### `taskflow task config`

Manages configuration.

**Usage:**

```bash
taskflow task config
```

### `taskflow task undo`

Undoes the last operation.

**Usage:**

```bash
taskflow task undo
```

## Calendar Management

Taskflow can integrate with your calendar to help you manage your time more effectively.

### `taskflow calendar import gcal`

Imports from Google Calendar.

**Usage:**

```bash
taskflow calendar import gcal
```

This command will prompt you to authorize Taskflow to access your Google Calendar.

### `taskflow calendar import ics`

Imports from an ICS file.

**Usage:**

```bash
taskflow calendar import ics [file] [days_ahead]
```

**Example:**

```bash
taskflow calendar import ics "my-calendar.ics" 30
```

### `taskflow calendar list`

Lists calendar events.

**Usage:**

```bash
taskflow calendar list
```

### `taskflow calendar sync`

Syncs calendar events to tasks.

**Usage:**

```bash
taskflow calendar sync
```

## Other Commands

### `taskflow serve`

Starts a web interface for task management.

**Usage:**

```bash
taskflow serve
```

### `taskflow notify`

Displays notifications for upcoming tasks and calendar events.

**Usage:**

```bash
taskflow notify
```

### `taskflow version`

Prints the version number.

**Usage:**

```bash
taskflow version
```

### `taskflow display table`

Displays tasks in a table.

**Usage:**

```bash
taskflow display table
```
