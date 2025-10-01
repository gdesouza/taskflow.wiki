# Installation

Taskflow can be installed from source. Here are the detailed instructions for different operating systems.

## Prerequisites

*   Go 1.16 or higher.

## From Source

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/gdesouza/taskflow.git
    cd taskflow
    ```
2.  **Build the application:**
    ```bash
    make build
    ```
    This will create the `taskflow` binary in the `bin/` directory.

3.  **Install the binary (optional):**
    You can move the `taskflow` binary to a directory in your `PATH` to make it accessible from anywhere.

    *   **Linux/macOS:**
        ```bash
        sudo mv bin/taskflow /usr/local/bin/
        ```
    *   **Windows:**
        Move `bin/taskflow.exe` to a directory in your `PATH`.