Bug ID:BR-01
Title:Non- admin user able to access "create project" option
Environment: Web application
Severity: high
Priority: high
Steps to reproduce: 
1. Login as a non- admin user
2. Navigate to Project section
3. Observe the " create project" button
4. click on "create project" button
Expected result: Non- admin should not see or access the create project option
Actual result: Create project option is visible and clickable for non- admin users.


Bug ID:BR-02
Title: User allowed to create 6th active task
Environment: Web application
Severity: High
Priority: high
Steps to reproduce:
1. Login as user 
2. create 5 active status
3. try to create the 6th task
Expected result: 6th task should not be created and error message should be displayed
Actual result: 6th task is able to create


Bug ID:BR-03
Title: Task editable after the status code is done
Environment: Web application
Severity: Medium
Priority: Medium
Steps to reproduce:
1. Login as user
2. create a task
3. give the status code as complete
4. click on edit option
5. task is able to edit
Expected result: After the status code is changed to Done the edit option is disabled
Actual result: Task can be edited after the status code is changed to Done