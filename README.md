The Gym Membership Management System is a project.

This Python Gym Membership Management System is simple.

I created this project to simplify gym membership, payment, and member management. The terminal menu lets users manage information instead of keeping it in a notebook.

This project was about practicing Python, using classes and objects, and understanding how Python files work together.

Contents Table

1. [Project features]
2. [Requirements]
3. [Setting Up]
4. Project structure
5. [How to Use the Programme]
6. [How Files Work Together]
7. Code overview
8. Limitations
9. Future Improvements

Project Features

The programme lets users:

Recruit gym members.
Check out all registered members.
- Find members by ID.
System members should be removed.
Plan memberships.
Browse membership plans.
Register member payments.
Check payment history.
- Save member data as text.
Load saved member data at programme start.

Required

Pre-project requirements:

Version 3.6+ of PythonPyCharm, VS Code, or another Python editor.
Run the programme (Terminal).

I used Python and PyCharm on a MacBook to develop this project. ## Setup

Follow these steps to run the project on your computer.

Step 1: Make a project folder

Make a gym_project folder.

Step 2: Make Python files

Create these files in the folder:

Text gym_project/ │ ├── main.py ├── gym.py ├── member.py, membership.py, payment.py
Members.txt


The programme can automatically create members.txt when saving member data.

Add code in step 3.

Copy the right Python code to each file.

Correct file names are important because files import information from each other.

Step 4: Code check

I encountered indentation and syntax errors on this project.

Make sure:Your indentation is right.
You use proper quotation marks.
You spell file names correctly.Code saved.

Step 5: Run the programme

Enter this in your terminal:

bash cd gym_project python main.py


If your Mac uses Python3, enter:

Run bash python3 main.py


Display the main menu. ## Project Structure

File Purpose: Each Python file has its own responsibility.

main.py displays menus and accepts input.
gym.py controls membership, plans, and payments.
Fitness member data is stored in member.py.
membership.py Plans memberships.
payment.py stores payment data.
members.txt stores member data.

How to Use Programme

The following menu appears when running main.py:

text ================================
   Managing gym memberships:
1. Invite newcomer
2. Show all members
3. Find a member
4. Deleting member
5. Offer membership
6. Show membership plans
7. Register payments
8. Display all payments
9. Exit
Pick one (1-9):
## Enter the desired option number and press Enter.

Example 1: Member Addition

##text
Choose 1-9: 1

Use member ID 1234.
Member name: John
Age of member: 20
Phone number: 9887

Member added successfully! ##

Example 2: Member Search
Option 1-9: 3

Search by member ID: 1234
Information about member ID: 1234
Name: John
Age: 20 Phone: 9887 ##

Examples: Adding a Membership Plan
Name membership plan: Monthly
Membership length: 1 month
Membership cost: 30

Added membership plan successfully!

In Example 4, a payment is recorded.
Enter P001 payment ID.
Use member ID 1234.
Enter payment: 30

Payment recorded successfully! ##

Leaving the Programme

Select option 9 to save member data and close the programme.

Important: Always exit via option 9 to save members.

How Files Work Together

The files are linked and have different functions.
main.py displays the menu and accepts user input.
gym.py manages user choices and the system.
member.py holds member info.-- membership.py stores membership plan info.
payment.py stores payment info.
- members.txt stores member data between sessions.

When someone joins, main.py creates a Member object with their information. After sending the object to gym.py, it is added to the members list. #### 1. member.py

Member class is in this file.

It stores:Member ID
- Name
- Age
Phone number

It provides methods for displaying member information, updating phone numbers, and retrieving details. ### 2. membership.py

Membership class is in this file.

It stores:Name of plan
Duration of membership
The cost

It lets the programme display plans, update prices, and return membership information.

#3. payment.py

Payment class is in this file.

It stores:Payment ID
Member ID
Payment sum
Status of payment

New payments start Unpaid. You can also change the status to Paid.

#4. gym.py

Gym class is in this file.

It controls the main system components.

Includes methods to:Get members.
Member display.
Search for members.
Deleting members.
Include memberships.Show membership plans.
Register payments.
Show payments.
Save and load member data.

Fifth, main.py

Project main file.

It creates the gym, menu, and imports classes from other files.

It calls gym.py's correct methods based on user selections.

Six. members.txt

This file stores member data for programme startup.

As an example:

12.34, John, 20.9887


On separate lines, each member is saved.

This file is automatically created when member data is saved.

If I continue developing this project, I may add:

Members can update information.
Option to mark payments paid.
- Saving and loading membership plans and payments.
A duplicate member ID prevention system.
- Verifying a member before recording a payment.
- Payment totalling feature.
A better JSON or database storage method.
- Membership start and end dates.

Final thoughts

Building this project improved my Python knowledge of classes, objects, functions, lists, and files.

I learned how to split a large programme into smaller files instead of one.

I learned a lot and got to practice Python with my professor.

---
Rao Muhammad Ibrahim
