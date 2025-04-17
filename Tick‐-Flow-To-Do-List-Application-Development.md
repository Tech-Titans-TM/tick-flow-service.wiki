## Overview

The To-Do List Application is a simple yet effective task management tool that enables users to organize their daily activities by adding, editing, deleting, and completing tasks. It supports individual user accounts to ensure personalized task lists and a smooth user experience. The development process is guided by user stories, which describe features from the user's perspective. Each user story is accompanied by acceptance criteria that define the conditions under which the functionality is considered complete and acceptable, ensuring clarity, testability, and alignment with user needs.

### User Stories and Acceptance Criteria

| #  | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 1  | US1: User Registration | - The user can register with a valid name, email, and password. <br> - An error is shown if the email is already registered. <br> - On success, the user is redirected or shown confirmation. |
| 2  | US2: User Login | - The user can log in with valid credentials. <br> - An error is shown for an invalid login. <br> - On success, the user is redirected to the dashboard. |
| 3  | US3: User Logout | - The user can log out by clicking the logout button. <br> - Session ends, and the user is redirected to the login page. |
| 4  | US4: Add New Task | - Task is added with a valid title and description. <br> - The task appears in the task list. <br> - Error shown if required fields are missing. |
| 5  | US5: Edit Task | - The user can click "Edit", modify fields, and save changes. <br> - Updated task details are reflected in the list. |
| 6  | US6: Delete Task | - The user can delete a task with a delete button. <br> - Task is removed from the list, and a message confirms deletion. |
| 7  | US7: Mark Task as Completed | - The user can click "Mark as Completed". <br> - Task shows as completed in the UI. |
| 8  | US8: View All Tasks | - The user can view a list of all tasks (pending + completed). <br> - List updates automatically with changes. |
| 9  | US9: View Completed Tasks | - The user can apply a filter to see completed tasks only. <br> - List excludes pending tasks. |
| 10 | US10: View Pending Tasks | - The user can apply a filter to see pending tasks only. <br> - List excludes completed tasks. |
| 11 | US11: Edit Account Details | - The user can update name, email, and/or password. <br> - System validates input and saves changes. <br> - Error shown for invalid inputs. |
| 12 | US12: Delete Account | - The user can initiate the deletion of the account and confirm the action. <br> - On confirmation, the account and data are deleted. <br> - User is logged out and redirected. |
| 13 | **US13: View Progress with a Visual Progress Bar** | - The user is logged in and has at least one task.<br> - When the dashboard or task view loads, a progress bar should be visible indicating the percentage of completed tasks out of total tasks.<br> - When the user marks a task as completed or pending, the progress bar should automatically update to reflect the new completion percentage.<br> - If there are no tasks, the progress bar should show 0% or display a message indicating no tasks are available.<br> - If the user has a mix of completed and pending tasks, the progress bar should correctly display the completion percentage. |
| 14 | **US14: Search Specific Tasks** | - The user is logged in and viewing their task list. When the user enters text into the search field, the task list should filter to show only tasks that match the search query (case-insensitive).<br> - When the user types a partial match of a task title, all tasks containing the partial string should be shown.<br> - If no tasks match the search input, a message such as "No matching tasks found" should be displayed.<br> - When the search field is cleared, the full list of tasks should be displayed again. |

