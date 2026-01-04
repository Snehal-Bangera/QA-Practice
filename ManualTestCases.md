To verify task creations are mandatory.
Test Case ID: 1
Title: Task Management
Preconditions: Internet connection
User logged in
Steps: Create task with title, assignee, priority and status
Test Data: N/A
Expected Result: Task is created successfully
Priority: High

To verify task manager without title
Test Case ID: 2
Title: Task Management
Preconditions: Internet connection
User logged in 
Steps: create task with out title
Test Data: N/a
Expected Result: Task should not be created
Priority: High

To verify non- admin cannot have access control 
Test Case ID: 3
Title: Task Management
Preconditions: Internet connection
User logged in as a member
Steps: create a project as non admin
Test Data: n/a
Expected Result: project cannot be created
Priority: High

To verify that when user tries to enter duplicate project name error message should be displayed
Test Case ID:4 
Title: Task Management
Preconditions:Internet connection
 user should be logged in
Steps: search for the project name 
Test Data: project should be created
Expected Result: error message should be displayed
Priority: High

To verify that project name accepts that project accepts 4 character
Test Case ID: 5
Title: Task Management
Preconditions: Internet connection
Steps: project name :Meta 
Test Data: N/a
Expected Result: Project should be created
Priority: High

 To verify that project name should accept 24 character
Test Case ID: 6
Title: Task Management
Preconditions: Internet connection
Steps: project name :MetaConnectionwithGoogle1
Test Data: N/a
Expected Result: Project should be created
Priority: High

To verify that project name should not accept 3 character
Test Case ID: 7
Title: Task Management
Preconditions: Internet connection
Steps: project name :Met
Test Data: N/a
Expected Result: Project should not be created
Priority: High

To verify that project name should accept 5 character
Test Case ID: 8
Title: Task Management
Preconditions: Internet connection
Steps: project name :Meta1
Test Data: N/a
Expected Result: Project should be created
Priority: High

To verify that project name should not accept 25 characters
Test Case ID: 9
Title: Task Management
Preconditions: Internet connection
Steps: project name :Connect12
Test Data: N/a
Expected Result: Project should notbe created
Priority: High

To verify that once the status id done it cannot be edited
Test Case ID: 10
Title: Task Management
Preconditions: Internet connection
user should be logged in
Steps: status: done
Test Data: Task should be created
Expected Result: Edit option is disabled
Priority: High

To verify that status of the task can move from To Do- In progress- Done
Test Case ID: 11
Title: Task Management
Preconditions: Internet connection
user should be logged in
Steps: Task status :To Do- In progress- Done
Test Data: Task should be created 
Expected Result: the task should move in forward direction
Priority: High

To verify that user cannot have more than 5 active tasks
Test Case ID: 12
Title: Task Management
Preconditions: Internet connection
user should be logged in
Steps: create 6th task when 5 tasks are active
Test Data: 5 Task should be created and it should be active
Expected Result: Error message should be displayed
Priority: High






