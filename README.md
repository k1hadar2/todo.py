def load_tasks():
    try:
        with open("tasks.txt", "r") as f:
            tasks = f.readlines()
        return [task.strip() for task in tasks]
    except FileNotFoundError:
        return []

def save_tasks(tasks):
    with open("tasks.txt", "w") as f:
        for task in tasks:
            f.write(task + "\n")

def show_tasks(tasks):
    if not tasks:
        print("No tasks yet!")
    else:
        print("\nYour To-Do List:")
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task}")

def main():
    tasks = load_tasks()
    
    while True:
        print("\n--- To-Do List Menu ---")
        print("1. View tasks")
        print("2. Add task")
        print("3. Delete task")
        print("4. Exit")
        
        choice = input("Enter choice: ")
        
        if choice == "1":
            show_tasks(tasks)
        
        elif choice == "2":
            new_task = input("Enter new task: ")
            tasks.append(new_task)
            save_tasks(tasks)
            print("✅ Task added!")
        
        elif choice == "3":
            show_tasks(tasks)
            task_no = int(input("Enter task number to delete: ")) - 1
            if 0 <= task_no < len(tasks):
                removed = tasks.pop(task_no)
                save_tasks(tasks)
                print(f"🗑️ Task '{removed}' deleted!")
            else:
                print("Invalid task number!")
        
        elif choice == "4":
            print("Goodbye 👋")
            break
        
        else:
            print("Invalid choice! Please try again.")

if __name__ == "__main__":
    main()
