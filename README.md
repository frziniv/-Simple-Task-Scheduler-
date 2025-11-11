# -Simple-Task-Scheduler-
def schedule_task(task_name, priority):
    """Schedules a task based on its priority."""
    print(f"Attempting to schedule task: {task_name}")

    if priority == "High":
        print(f"**ALERT**: Task '{task_name}' scheduled for IMMEDIATE execution.")
        return True
    elif priority == "Medium":
        print(f"Task '{task_name}' scheduled for execution within the next 2 hours.")
        return True
    else:
        print(f"Task '{task_name}' added to the low-priority queue.")
        return False

# Example Usage:
schedule_task("Database Cleanup", "Low")
schedule_task("Critical Backup", "High")
