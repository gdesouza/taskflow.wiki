# Components

Taskflow is composed of several components that work together to provide a unified task and calendar management experience.

## CLI

The command-line interface (CLI) is the primary way to interact with Taskflow. It provides a rich set of commands for managing tasks and calendars, as well as for configuring the application.

The CLI is implemented using the [Cobra](https://cobra.dev/) library and is organized into several sub-commands:

*   `taskflow task`: Commands for managing tasks.
*   `taskflow calendar`: Commands for managing calendars.
*   `taskflow display`: Commands for displaying tasks and other information.
*   `taskflow serve`: Starts a web interface for task management.
*   `taskflow notify`: Displays notifications for upcoming tasks and calendar events.
*   `taskflow version`: Prints the version number.

## Web Interface

Taskflow includes a simple web interface for viewing your tasks. The web interface is started with the `taskflow serve` command and is accessible at `http://localhost:8080` by default.

## Calendar Integration

Taskflow can integrate with your calendar to help you manage your time more effectively. It supports importing events from Google Calendar and ICS files.

### Google Calendar

Taskflow can import events from your Google Calendar. This feature requires you to authorize Taskflow to access your Google Calendar.

### ICS Files

Taskflow can import events from ICS files. This is useful for importing events from other calendar applications that support the ICS format.