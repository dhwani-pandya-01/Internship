📌 TASK MANAGER (Python Project)
📖 Project Description

This is a simple Task Manager System developed using Python.
Each user has their own task list. Users can:

Login with username

Add new tasks

View their tasks

Mark tasks as completed

Logout

The project runs in the command-line interface (CLI).

🛠 Technologies Used

🐍 Python 3

datetime module (for date handling)

📂 Features
1️⃣ User Login

Users can login using predefined usernames:

alice

bob

2️⃣ Add Task

Enter task title

Enter deadline (YYYY-MM-DD format)

Default status: Pending

3️⃣ View Tasks

Displays:

Task number

Status (Pending / Completed)

Title

Deadline

4️⃣ Mark Task as Completed

Select task number

Status changes from Pending → Completed

5️⃣ Logout & Exit

Logout to switch user

Exit to close program

📌 How to Run the Project

Install Python (if not installed)

Save file as:

task_manager.py

Open terminal / command prompt

Run:

python task_manager.py
📊 Project Structure
TaskManager Class
│
├── login()
├── add_task()
├── view_tasks()
├── mark_completed()
📌 Example Output
Enter username: alice

1. View Tasks
2. Add Task
3. Complete Task
4. Logout
5. Exit
🎯 Project Objective

The objective of this project is to:

Understand Python classes and objects

Learn dictionary and list handling

Implement simple user-based task storage

Practice CLI-based application development
