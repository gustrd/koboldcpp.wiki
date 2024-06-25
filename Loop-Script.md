```
#!/bin/bash

set -e
set -u

# Configuration variables
WORKER_NAME="YOUR_WORKER_NAME"
SCRIPT_PATH="/home/your_user/scripts/horde-start.sh"
SLEEP_INTERVAL=120
LOG_FILE="/var/log/horde_monitor.log"
HORDE_URL="https://aihorde.net/api/v2/workers"

# Ensure the log file exists and has the correct permissions
initialize_log_file() {
    if [ ! -f "$LOG_FILE" ]; then
        touch "$LOG_FILE"
        chmod 644 "$LOG_FILE"
    fi
}

# Function to log messages with a timestamp
log_message() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $message" | tee -a "$LOG_FILE"
}

# Function to check if the worker name is in the JSON response
check_worker_in_json() {
    if curl -s -H "X-Fields: name" "$HORDE_URL" | grep -q "$WORKER_NAME"; then
        return 0  # Worker name found
    else
        return 1  # Worker name not found
    fi
}

# Function to terminate the specified process
terminate_process() {
    local process_id
    process_id=$(pgrep -f "koboldcpp" || true)
    if [ -n "$process_id" ]; then
        log_message "Terminating process with ID: $process_id"
        kill "$process_id"
    else
        log_message "No process found to terminate."
    fi
}

# Function to restart the process by calling the script
restart_process() {
    log_message "Calling $SCRIPT_PATH to restart the process."
    bash "$SCRIPT_PATH" &
    log_message "Process restarted."
}

# Initialize the log file
initialize_log_file

# Main loop that checks for the worker name and handles process management
while true; do
    if check_worker_in_json; then
        log_message "Worker name found in the JSON. No action needed."
    else
        log_message "Worker name not found in the JSON. Terminating the process and restarting..."
        terminate_process
        restart_process
    fi
    sleep "$SLEEP_INTERVAL"
done
```