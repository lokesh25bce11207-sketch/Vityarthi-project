School Record Management System (SRMS)

● Overview of the project
The School Record Management System is a console-based (CLI) Python application designed to streamline the administrative task of managing data for educational institutions. It serves as a centralized database for storing, retrieving, and modifying details regarding Students and Teachers.

The system utilizes Python's dictionary data structures for fast lookups and the pandas library to render professional, tabular reports in the terminal.


● Features
The system is divided into two primary modules: Student Management and Teacher Management.

1. General Features
Menu-Driven Interface: Easy-to-navigate numerical menus using nested loops.

Error Handling: Robust try-except blocks to prevent crashes from invalid numeric inputs.

Tabular Display: Uses Markdown-formatted grids to display data clearly.


2. Student Module
Add Records: Captures Roll No, Name, DOB, Gender, Class, Section, Contact, Address, and Parents' names.

Search Functionality:

Search by Name

Search by Class

Search by Gender

Search by Address

Update Records: Allows specific updates to any of the 10 data fields without re-entering the whole record.

Delete Records: Removes a student based on Admission Number.


3. Teacher Module
Add Records: Captures Name, DOB, Gender, Contact, Address, Subject, Qualification, Date of Joining, and Designation.

Search Functionality:

Search by Name, Gender, Address, Subject, Qualification, or Designation.

Update Records: Modify teacher details individually.

Delete Records: Removes a teacher based on Employee ID.

● Technologies/tools used
Programming Language: Python 3.13

Data Manipulation Library: pandas (for DataFrame creation and table visualization).

Formatting Dependency: tabulate (Required by pandas to generate markdown tables).

Core Concepts: Dictionary Data Structures, Exception Handling, Control Flow (While/If-Else).


● Steps to install & run the project
1. Prerequisites
Ensure you have Python installed on your machine. You can verify this by typing python --version in your command prompt/terminal.

2. Install Dependencies
This project requires pandas and tabulate. Open your terminal/command prompt and run:
Bash
pip install pandas tabulate

3. Setup the File
Copy the source code provided.

Paste it into a text editor (Notepad, VS Code, PyCharm, etc.).

Save the file as Schoolmanagement.py.

4. Run the Project
Navigate to the folder where you saved the file and run:

Bash

python Schoolmanagement.py

● Instructions for testing
Follow this workflow to test the core functionality of the application:

Launch the App: Run the script. You will see the main menu.

Select Student Module: Enter 1.

Add a Student:

Select option 1 (Add Students).

Enter 1 (to add 1 record).

Input a unique Admission Number (e.g., 101).

Fill in the dummy details for the remaining prompts.

View Data:

Back in the menu, select 2 (Display all Students).

Expected Result: A grid table showing the student you just added.


Search:

Select 3 (Search Students).

Choose 1 (Search by category) -> 2 (Search by class).

Enter the class you used in step 3.

Expected Result: The table should display only students from that class.


Modify:

Select 4 (Modify Students).

Choose 2 (Update name).

Enter the Admission Number (101).

Enter a new name.

Display all students again to verify the name changed.


Delete:

Select 5 (Delete Student).

Enter the Admission Number (101).


Expected Result: Message saying record removed.


● Output
1. Main Menu & Adding Data
Plaintext

Which data do you want to access:-
1)Students
2)Teachers
3)Quit
> 1
Accessing Students data...
What do you want to do:-
1)Add Students
2)Display all Students
...
> 1
How many Students do you want to add
> 1
Enter admission number
> 1001
Enter student's roll number
> 25
Enter student's name
> John Doe
... (remaining fields entered) ...
Student data added sucessfully
2. Displaying Data (Table View)
Plaintext

+--------------------+-----------+--------+------------+----------+---------+-----------+-----------+-----------+-----------------+-----------------+
|  Admission number  |  Roll no  |  Name  |    DOB     |  Gender  |  Class  |  Section  |  Contact  |  Address  |  Father's name  |  Mother's name  |
+====================+===========+========+============+==========+=========+===========+===========+===========+=================+=================+
|        1001        |    25     |  John  | 12/05/2008 |   Male   |   10    |     A     | 987654321 | New York  |    Mr. Doe      |    Mrs. Doe     |
+--------------------+-----------+--------+------------+----------+---------+-----------+-----------+-----------+-----------------+-----------------+

3. Searching for a Record
Plaintext

What do you want:-
1)Select student's by a category
2)Select a specific student
3)Quit
> 1
Enter your choice:-
1)Search by student's name
2)Search by class
...
> 2
Enter class
> 10
... (Table displays only Class 10 students) ...*