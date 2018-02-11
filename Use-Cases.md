### TEMPLATE USE CASE
| User Story NUMBER | |
| --- | --- |
| Use Case Name |  |
| Participating Actors |  |
| Goal |  |
| Trigger |  |
| Preconditions | <ul><li>item1</li><li>item2</li></ul> |
| Postconditions | <ul><li>item1</li><li>item2</li></ul> |
| Basic flow | 1)  <br/>2) <br/>3)  <br/>4)  <br/>5)  |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |


| User Story 01.01.01 | |
| --- | --- |
| Use Case Name | Add request task |
| Participating Actors | Task requester |
| Goal | Task is added to the requester's tasks and the system's database  |
| Trigger | Task requester chooses the add task option  |
| Preconditions | Task requester is authenticated |
| Postconditions | <ul><li> Task requester's tasks and the system are updated and reflect the new tasks addition. </li> <li> Task requester is returned to main page </li></ul> |
| Basic flow | 1) System prompts user to enter title and brief description <br/>2) Task requester inputs title <br/>3) Task requester inputs brief description <br/>4) System creates a task with title and brief description set as the user input and initial status as requested <br/>5) System adds newly created task to requester's tasks and the system's database 6) Task requester is returned to main page |
| Alternate flow | |
| Exceptions | Title and brief description must not be empty. If empty, raise error. |
| Qualities | |

| User Story 01.02.01| |
| --- | --- |
| Use Case Name | View requester's tasks |
| Participating Actors | Task requester |
| Goal | Task requester views a list of his requested tasks with their titles and statuses |
| Trigger | Task requester chooses the view my tasks option |
| Preconditions | Task requester is authenticated |
| Postconditions | Task requester is returned to main page |
| Basic flow | 1) Task requester requests to view his requested tasks <br/>2) System displays list of his requested tasks by displaying each tasks title and status <br/>3) System waits for user to either request to be returned to main page or requests to edit/delete a particular requested task  |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |

| User Story 01.03.01| |
| --- | --- |
| Use Case Name | Edit requester's task |
| Participating Actors | Task requester |
| Goal | Task requester edits one of his tasks |
| Trigger | Task requester chooses one of his tasks from his task list |
| Preconditions | <ul><li> Task requester is authenticated </li><li> Task requester is viewing his task list (see use case for User Story 01.02.01) </li></ul> |
| Postconditions | <ul><li> The chosen task to be edited has been edited and is updated in the users task and systems database </li><li> Task requester is returned to viewing his task list </li></ul> |
| Basic flow | 1) System displays all details of task chosen <br/>2) User selects and modifies the fields that he would like to change <br/>3) User notifies the system that he has finished editing <br/>4) System stores and updates the modified fields in the user tasks and the systems database <br/>5) Task requester is returned to viewing his task list |
| Alternate flow |  |
| Exceptions | User changes are illegal. Refuse to update the chosen task and notify the task requester. |
| Qualities |  |

| User Story 01.04.01 | |
| --- | --- |
| Use Case Name | Delete requester's task |
| Participating Actors | Task requester |
| Goal | Task requester deletes one of his tasks |
| Trigger | Task requester chooses one of his tasks from the task list |
| Preconditions | <ul><li> Task requester is authenticated </li><li> Task requester is viewing his task list (see use case for User Story 01.02.01) </li></ul> |
| Postconditions | <ul><li> The chosen task to be deleted has been removed from the user's task and systems database </li><li> Task requester is returned to viewing his updated task list </li></ul> |
| Basic flow | 1) System displays all details of chosen task<br/>2) User notifies the system that he would like to delete this task <br/>3) System asks user to confirm that he'd like to delete task <br/>4) User confirms <br/>5) System removes chosen task from user's tasks and the systems database <br/>6) Task requester is returned to viewing his task list  |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |