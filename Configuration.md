# Configuration

Taskflow uses a configuration file to store its settings. The configuration file is located at `~/.config/taskflow/config.yaml` by default.

## Configuration Options

The following options are available:

*   `storage.path`: The path to the YAML file where tasks are stored. Defaults to `~/.config/taskflow/tasks.yaml`.
*   `calendar.storage.path`: The path to the YAML file where calendar events are stored. Defaults to `~/.config/taskflow/calendar.yaml`.

## Default Configuration

If the configuration file does not exist, Taskflow will create it with the following default values:

```yaml
storage:
  path: ~/.config/taskflow/tasks.yaml
calendar:
  storage:
    path: ~/.config/taskflow/calendar.yaml
```
