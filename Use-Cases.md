<!-- TEMPLATE
Use Case NUMBER:  USE CASE NAME

| Category | Description |
| --- | --- |
| Participating Actors | |
| Goal |  |
| Trigger |  |
| Preconditions | <ul><li></li></ul>|
| Postconditions | <ul><li></li></ul> |
| Basic flow | <ol><li></li><li></li><li></li><li></li></ol>  |
| Exceptions | <ol start="3"><li><ol><li></li><li></ol></li></ol> |
| Includes |  |
| Related Artifacts |  |
-->

Use Case 1:  Authenticate

| Category | Description |
| --- | --- |
| Participating Actors | User |
| Goal | Verify the user’s credentials |
| Trigger | System requires authentication |
| Preconditions | <ul><li>User has an account</li></ul>|
| Postconditions | <ul><li>User is authenticated and able to use the features of the app</li></ul> |
| Basic flow | <ol><li>System prompts user to enter username or to create an account</li><li>User enters username</li><li>System verifies that the credentials are valid</li><li>User is granted access to the application</li></ol>  |
| Exceptions | <ol start="3"><li>Credentials are invalid<ol><li>System notifies user that the entered credentials are invalid</li><li>System returns to step 1</ol></li></ol> |
| Includes | Create Account |
| Related Artifacts | US 03.01.01 |

Use Case 2: Create Account

| Category | Description |
| --- | --- |
| Participating Actors | User |
| Goal | Create a unique display username and associated contact info for the user |
| Trigger | User requests a new account |
| Preconditions | None |
| Postconditions | <ul><li>User has an account with a unique username and contact info associated with it</li></ul> |
| Basic flow | <ol><li>System prompts user to enter username</li><li>User selects to create a new account</li><li>System prompts user to enter contact information (email and phone number) and to create a new username (max 12 characters)</li><li>User provides the system with the requested information</li><li>System creates the account with the given credentials</li></ol> |
| Exceptions | <ol start="4"><li>Username already in use<ol><li>System notifies user that the requested username is already in use and requests the user choose a different one.</li></ol></li></ol> |
| Related Artifacts | US 03.01.01, US 03.01.02, US 03.01.03 |

Use Case 3: Edit Profile

| Category | Description |
| --- | --- |
| Participating Actors | User |
| Goal | Change details in the users profile |
| Trigger | User selects to edit profile |
| Preconditions | <ul><li>User has an account</li><ul> |
| Postconditions | <ul><li>Users account details are updated to the requested values</li></ul> |
| Basic flow | <ol><li>User selects to edit profile</li><li>System prompts the the user with the different details that are able to be changed</li><li>User changes the desired details</li><li>System Verifies the changes and applies them to the profile</li></ol>  |
| Alternate Flow | |
| Exceptions | <ol start="3"><li>A value entered is invalid<ol><li>System notifies the user that the entered value was invalid</li><li>System returns to step 2</ol></li></ol> |
| Related Artifacts | US 03.02.01 |

Use Case 4: View User Contact Info

| Category | Description |
| --- | --- |
| Participating Actors | User |
| Goal | Retrieve the contact information of a given username |
| Trigger | User requests the contact information of a given username |
| Preconditions | <ul><li>Requested username exists and has a profile</li><ul> |
| Postconditions | <ul><li>User is given contact information about the username</li></ul> |
| Basic flow | <ol><li>User requests contact information for a username</li><li>System retrieves the information and presents it to the user</li></ol>  |
| Exceptions | |
| Related Artifacts | US 03.03.01 |

Use Case 5: Add Task

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | Task is added to the requester's tasks and the system's database  |
| Trigger | Task requester chooses the add task option  |
| Preconditions | <ul><li>Task requester is authenticated</li></ul> |
| Postconditions | <ul><li>Task requester's tasks and the system are updated and reflect the new tasks addition</li></ul> |
| Basic flow | <ol><li>System prompts user to enter title, brief description, photographs (optional) and geolocation (optional) </li><li>Task requester inputs information</li> <li>System creates a task with the user input and initial status set to requested</li><li>System adds newly created task to requester's tasks and the system's database</li></ol> |
| Alternate flow | |
| Exceptions | <ol start="3"><li>If title and brief description are not filled<ol><li>System displays error</li><li>System returns to step 1</li></ol></li></ol> <ol start="3"><li>If title length is greater than 30 characters or brief description length is greater than 300 characters<ol><li>System displays error</li><li>System returns to step 1</li></ol></li></ol> |
| Qualities | Must be able to do this while offline |
| Related Artifacts | US 01.01.01, US 02.02.01, US 08.01.01 |

Use Case 6: View My Tasks

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | Task requester views a list of his requested tasks with their titles and statuses |
| Trigger | Task requester chooses the view my tasks option |
| Preconditions | <ul><li>Task requester is authenticated</li></ul> |
| Postconditions | <ul><li>Task requester views a list of his tasks with their titles and statuses</li></ul> |
| Basic flow | <ol><li>Task requester requests to view his tasks</li><li>System displays list of his requested tasks by displaying each tasks title and status</li></ol> |
| Alternate flow |  |
| Exceptions |  |
| Qualities | Must be able to do this while offline |
| Related Artifacts | US 01.02.01, US 08.01.01 |

Use Case 7: Edit One Of My Tasks

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | Task requester edits one of his tasks |
| Trigger | Task requester chooses edit option |
| Preconditions | <ul><li>Task requester is authenticated</li></ul> |
| Postconditions | <ul><li>The chosen task to be edited has been edited and is updated in the users task and systems database</li></ul> |
| Basic flow | <ol><li>System displays all details of task chosen</li><li>Task requester selects and modifies the fields that he would like to change</li><li>Task requester notifies the system that he has finished editing</li><li>System stores and updates the modified fields in the user tasks and the systems database</li></ol> |
| Alternate flow |  |
| Exceptions | <ol start="3"><li>User changes are illegal<ol><li>System displays an error</li><li>System returns to step 1</li></ol></li></ol> |
| Qualities | <ul><li>Must be able to do this while offline</li></ol> |
| Related Artifacts | US 01.03.01 US 08.01.01 |

Use Case 8: Delete One Of My Tasks

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | Task requester deletes one of his tasks |
| Trigger | Task requester chooses the delete option |
| Preconditions | <ul><li>Task requester is authenticated</li></ul> |
| Postconditions | <ul><li>The chosen task to be deleted has been removed from the user's task and systems database</li></ul> |
| Basic flow | <ol><li>System displays all details of chosen task</li><li>Task requester notifies the system that he would like to delete this task</li><li>System asks user to confirm that he'd like to delete task</li><li>Task requester confirms</li><li>System removes chosen task from user's tasks and the systems database</li></ol> |
| Alternate flow |  |
| Exceptions | <ol start="3"><li>Task has status assigned<ol><li>System displays warning or error</li><li>System returns to step 1</li></ol></li></ol> |
| Qualities | <ol><li>Task requester requests to view his tasks</li><li>Send a notification to all users who had bids on the deleted task</li></ol> |
| Related Artifacts | US 01.04.01 US 08.01.01 |

Use Case 9: View Task Details

| Category | Description |
| --- | --- |
| Participating Actors | Task requester or provider |
| Goal | View the details for a given task |
| Trigger | Task requester or provider selects a given task that they would like to see details for |
| Preconditions | <ul><li> Task requester or provider is authenticated </li></ul> |
| Postconditions | <ul><li> On success, task details for given task are displayed </li></ul> |
| Basic flow | <ol><li>Task requester or provider requests to view the task details for a task</li><li>System presents all the details for a given task, including its title, description, status, and lowest bid so far (if any)</li></ol> |
| Alternate flow | <ol><li>Task requester or provider requests to view the task details for a task</li><li>Depending on the status of the task, and if it is a Requestor or a Provider viewing the details, the Activity may display options to assign the Task or set it as complete, delete the Task, repost the Task or view bids on a Task.</li></ol> |
| Exceptions |  |
| Related Artifacts | US 02.01.01 |

Use Case 10: Make A Bid

| Category | Description |
| --- | --- |
| Participating Actors | Task Provider |
| Goal | To bid on a given task |
| Trigger | On a task window, the Task Provider selects the bid option |
| Preconditions | <ul><li>Task provider authenticated able to view tasks</li><li>Task is biddable</li></ul> |
| Postconditions | <ul><li>On success, the bid is placed on the task</li></ul> |
| Basic flow | <ol><li>Task provider finds a task that they want to bid on</li><li>Once the task is selected, the user is able to view more details on the task, such as other bids, and initiate bidding</li><li>They must provide the bid amount, and once placed, the task is updated with their bid</li></ol>  |
| Alternate flow |  |
| Exceptions | <ol start ="2"><li>Shows best previous bid<ol><li>Task provider is shown a bidding window with the best previous bid information to compare against</li></ol></li></ol> |
| Qualities | <ul><li>Sends a notification to the requestor notifying them of the bid </li></ol> |
| Related Artifacts | 05.01.01 |

Use Case 11: Task Provider Views List Of Tasks

| Category | Description |
| --- | --- |
| Participating Actors | Task Provider |
| Goal | To view requested and bidded tasks |
| Trigger | On main window, the Task Provider requests to view tasks|
| Preconditions | <ul><li>Task provider authenticated and logged in</li><li>The device is connected to the internet to update available tasks</li></ul> |
| Postconditions | <ul><li>On success, task provider can view tasks with the requester's username, photo, title, status, lowest bid so far, and the Task provider's bid if placed.</li></ul> |
| Basic flow | <ol><li>Task provider is logged in to the device</li><li>Task provider declares they would like to view their tasks</li><li> System shows the information asked by the task provider</li></ol>  |
| Alternate flow |  |
| Exceptions | <ol start ="3"><li>System unable to update tasks<ol><li>Task provider is shown previously loaded list of tasks</li></ol></li></ol> |
| Qualities |  |
| Related Artifacts | 05.02.01 |

Use Case 12: Task Requester Notification

| Category | Description |
| --- | --- |
| Participating Actors | Task requester and Task Provider |
| Goal | To notify task requester of a bid placed by a Task provider |
| Trigger | When a Task provider successfully bids on a task by the task requester |
| Preconditions | <ul><li>Task requester authenticated</li><li>The device is connected to the internet</li></ul> |
| Postconditions | <ul><li>Notification about a bid is shown to the Task provider in a window</li></ul> |
| Basic flow | <ol><li>Task provider is logged in to the device</li><li>Notification of a new bid is shown on the device</li><li>Once task provider addresses the notification, the system shows the details of the task bidded on</li></ol>  |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |
| Related Artifacts | 05.03.01 |

Use Case 13: Task Requester Views Tasks Bidded On

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | To see the list of tasks requested by the Task requester for which there is a bid|
| Trigger | Task requester requests to view bidded tasks |
| Preconditions | <ul><li>Task requester authenticated and logged in to the app</li><li>The device is connected to the internet</li><li>The task requester has at least one bidded task</li></ul> |
| Postconditions | <ul><li>List of tasks bidded on, with information about the number of bids and best bid prices</li></ul> |
| Basic flow | <ol><li>Task provider is logged in to the device</li><li>Task provider requests to view bidded tasks</li><li>The system displays tasks bidded on with relevant information including the minimum bid</li></ol>  |
| Alternate flow |  |
| Exceptions | <ol start ="2"><li>If Task provider has no tasks or no bids on a task<ol><li>Once clicked on the prompt, a message pops up showing no bids or tasks, no window is changed</li></ol></li></ol> |
| Qualities |  |
| Related Artifacts | 05.04.01 |

Use Case 14: Task Requester Views Bids on a Task

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | To see the list of bids on a Task they posted|
| Trigger | Task requester clicks on a bidded Task owned by the requester |
| Preconditions | <ul><li>Task requester authenticated and logged in to the app</li><li>The device is connected to the internet</li><li>The task requester's task has at least one bid </li></ul> |
| Postconditions | <ul><li>The bids on the task, with the name and price are display</li></ul> |
| Basic flow | <ol><li>Task provider is logged in to the device</li><li>Task provider requests to view bids on a given task</li><li>System displays the bids with relevant information such as amount and bidder name</li></ol>  |
| Alternate flow |  |
| Exceptions | <ol start ="3"><li>If the task has no bids<ol><li>The user is notified there are no bids</li></ol></li></ol> |
| Qualities | 05.05.01 and 05.04.01 |

Use Case 15: Task Requester Accepts Bid on a Task

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | To accept a bid on the request|
| Trigger | Task requester clicks on the "accept" button on a bid placed on the task |
| Preconditions | <ul><li>Task requester authenticated and logged in to the app</li><li>The device is connected to the internet</li><li>The task requester's task has at least one bid </li></ul> |
| Postconditions | <ul><li>The bid is accepted, no new bids will show, and the task will no longer be visible in the list of tasks for task providers</li></ul> |
| Basic flow | <ol><li>Task requester is logged in to the device and able to view bids of a given task</li><li>Task requester selects the "accept" button on the bid they prefer to accept</li><li>Once bid is accepted, other bids are removed from the task</li><li>The task is updated to assigned at which point it can be reposted or assigned as done</li></ol>|
| Alternate flow |  |
| Exceptions | <ol start ="4"><li>If the accepted bid is removed<ol><li>User notified the bid is removed and asked to accept another bid</li></ol></li></ol> |
| Qualities | <ul><li>Sends a notification to the provider notifying them they have been assigned to a task </li></ol> |
| Related Artifacts | 05.06.01 |

Use Case 16: Task Requester Declines Bid

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | To remove a bid on a task|
| Trigger | Task requester clicks on Reject on a bid placed on the task |
| Preconditions | <ul><li>Task requester authenticated and logged in to the app</li><li>The device is connected to the internet</li><li>The task requester's task has at least one bid </li></ul> |
| Postconditions | <ul><li>The bid is rejected, will be removed from the list of bids and the bid's task provider will be notified</li></ul> |
| Basic flow | <ol><li>Task provider is logged in to the device and able to view the bids of a given task</li><li>Task provider selects a bid to remove</li><li>Once bid is rejected, removed from the list of bids</li></ol>  |
| Alternate flow |  |
| Exceptions | </li></ol> |
| Qualities | <ul><li>Sends a notification to the provider notifying them of their declined bid </li></ol> |
| Related Artifacts | 05.07.01 |

Use Case 17: Search for Available Tasks

| Category | Description |
| --- | --- |
| Participating Actors | Task Provider |
| Goal | Find Available Tasks (Status either Requested or Bidded) that match with the Task Providers Keyword Query |
| Trigger | Task Provider chooses the Search Option |
| Preconditions | <ul><li>Task provider is authenticated and logged into app</li><li>The device is connected to the internet</li></ul> |
| Postconditions | <ul><li>On Success, Matching Tasks are displayed </li></ul> |
| Basic flow | <ol><li> Device prompts Task Provider to enter Keywords</li><li> Task Provider submits Keywords</li><li>  Device lists matching Tasks with relevant information including the Task's title, status, lowest bid so far (if any) and the username of the Task Requester who requested the Task</li></ol>  |
| Alternate flow | <ol><li> Device prompts Task Provider to enter Keywords</li><li> Task Provider does not provide Keywords</li><li>  Device displays a random assortment of Tasks with relevant information including the Task's title, status, photo, lowest bid so far (if any) and the username of the Task Requester who requested the Task</li></ol> |
| Exceptions | <ol start ="3"><li> No Tasks found that match the Task Providers submitted Keywords <ol><li> Device notifys the Task Provider that no Tasks were found and suggests the use of new Keywords </li><li> Device returns to step 1 </li></ol></li></ol> <ol start ="3"><li> Search Query fails <ol><li> Device notifys the Task Provider that the search has Failed </li><li> Device returns to step 1 </li></ol>|
| Qualities |  |
| Related Artifacts | US 04.01.01 and 04.02.01 |

Use Case 18: Add Task Photograph

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | Task requester attaches one or more photographs as a viewable detail of a task |
| Trigger | Task requester chooses the add photos option|
| Preconditions | <ul><li> Task requester authenticated and logged in to the app </li><li> Task requester is editing their task's details or posting a new task </li></ul> |
| Postconditions | <ul><li> On success, the photograph is added to the viewable information for the requester's task </li></ul> |
| Basic flow | <ol><li> System displays all details of the requesters chosen task </li><li> Task requester requests to add a photograph </li><li> System verifies the adding of the photograph </li><li> Task requester returns to the editing of their task details </li></ol> |
| Alternate flow |  |
| Exceptions | <ol start ="2"><li> Photograph being added is larger than 65535 bytes <ol><li> System notifies the task requester that there photograph being added exceeds the maximum size allowed </li><li> Device trys to compress the photo before returning to the task detail editing </li></ol> |
| Qualities |  |
| Related Artifacts | US 09.01.01 and 09.03.01|

Use Case 19: View Task Photograph

| Category | Description |
| --- | --- |
| Participating Actors | <ul><li> Task requester </li><li> Task provider </li></ul>|
| Goal | View the photograph that is attached to the task that is currently being viewed |
| Trigger | Task requester/provider selects one of the photos in a specific task's details |
| Preconditions | <ul><li> Task requester authenticated and logged in to the app </li> <li> Task requester/provider is viewing a task's details </li></ul> |
| Postconditions | <ul><li> On success, the task requester or provider is displayed the selected photograph </li></ul> |
| Basic flow | <ol><li>System displays all details of chosen task </li><li> Task requester or provider selects to view a photograph found in the task's details </li><li> System displays the selected image to the task requester or provider</li></ol> |
| Alternate flow |  |
| Exceptions | | |
| Qualities |  |
| Related Artifacts | US 09.02.01|

Use Case 20: Geolocation Set

| Category | Description |
| --- | --- |
| Participating Actors | Task requester |
| Goal | To add a geographical location as a viewable detail of the requester's task |
| Trigger | Task requester chooses a location on a map |
| Preconditions | <ul><li> Task requester authenticated and logged in to the app </li><li> Task requester is editing their task's details </li></ul>  |
| Postconditions | <ul><li> On success, there will be a geo location attached to the task's details</li></ul> |
| Basic flow | <ol><li> System displays all details of the requesters chosen task</li><li> Task requester selects to add a geo location to the task details </li><li> System requests the location from the task requester</li><li> System verifies the location added </li><li> Task requester returns to the editing of their task details </li></ol> |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |
| Related Artifacts | US 10.01.01 |

Use Case 21: Geolocation View

| Category | Description |
| --- | --- |
| Participating Actors | <ul><li> Task Provider </li><li> Task Requester </li></ul>|
| Goal | Task requester or provider can view the geo location on a map for the currently selected task |
| Trigger | Task requester or provider selects to view the geo location of the task that's currently being viewed |
| Preconditions | <ul><li> Task requester authenticated and logged in to the app </li><li> Task requester or provider is viewing the details of a task </li></ul> |
| Postconditions | <ul><li> On success, the geo location of tasks within 5km of the task provider current location is displayed on a map for the task requester or provider to see</li></ul> |
| Basic flow | <ol><li>System displays all details of chosen task </li><li> Task requester or provider selects to view a photograph found in the task's details </li><li> System displays the selected image to the task requester or provider</li></ol> |
| Alternate flow |  |
| Exceptions | <ol start="2"><li>Task has no geo location data to view <ol><li>System does not offer the task requester or provider the ability to view the geo location information on a map </li></ol> | |
| Qualities | <ol> User can select to get directions from their current location to t tasks location</ol> |
| Related Artifacts | US 10.02.01|

Use Case 22: Geolocation Nearby

| Category | Description |
| --- | --- |
| Participating Actors | <ul><li> Task Provider </li></ul>|
| Goal | Task provider can view a map with all the geo location positions and status of tasks within 5km from your location  |
| Trigger | Task provider selects to view the geo location of nearby tasks |
| Preconditions | <ul><li> Task requester authenticated and logged in to the app </li><li> Task provider's current location is available to the system </li></ul> |
| Postconditions | <ul><li> On success, the geo location and status of nearby task is displayed on a map for the task provider to see</li></ul> |
| Basic flow | <ol><li>	Task provider selects to view tasks near them </li><li> System gets the task provider's current location </li><li> System compares this location to the tasks that have a geo location </li><li> System finds locations that are within 5km<li> Displays the relevant locations with there status on a map</li></ol>|
| Alternate flow |  |
| Exceptions | <ol start="2"><li>There are no tasks within 5km <ol><li> System notifies the task provider that there are no tasks within 5km this and returns them to their previous action </li></ol></li></ol><ol start="3"><li>The task provider's location is not available to the system<ol><li> System notifies the task provider their location is unavailable and returns the task provider to their previous action </li></ol></li></ol> |
| Qualities |  |
| Related Artifacts | US 10.03.01 |

Use Case 23: View Task Assigned to Me

| Category | Description |
| --- | --- |
| Participating Actors | Task Provider |
| Goal | Task provider views a list of tasks that are assigned to him |
| Trigger | Task Provider chooses the option to view tasks assigned to him |
| Preconditions | <ul><li>Task Provider is authenticated</li></ul> |
| Postconditions | <ul><li>Task Provider views a list of task he is assigned</li></ul> |
| Basic flow | <ol><li> Task Provider requests to view task assigned </li><li>System displays a list of task he is assigned, each with its task requester username, title, status, and accepted bid. </li></ol>  |
| Alternate flow |  |
| Exceptions | |
| Related Artifacts | US 06.01.01 |

Use Case 24: View Tasks of Mine with Status Assigned

| Category | Description |
| --- | --- |
| Participating Actors | Task Requester |
| Goal | Task requester views a list of his tasks have status assigned  |
| Trigger | Task Requester chooses the option to view his tasks that have status assigned |
| Preconditions | <ul><li>Task Requester is authenticated</li></ul> |
| Postconditions | <ul><li>Task Requester views a list of task with status: Assigned</li></ul> |
| Basic flow | <ol><li> Task Requester request to view his tasks with status "Assigned" </li><li> System displays his tasks with status "Assigned",  each with its task provider username, title, status, and accepted bid. </li></ol>  |
| Alternate flow |  |
| Exceptions |  |
| Related Artifacts | US 06.02.01 |

Use Case 25: Change Status for One of My Tasks

| Category | Description |
| --- | --- |
| Participating Actors | Task Requester |
| Goal | Change task status for one of my tasks with status assigned |
| Trigger | Task Requester chooses the change status option |
| Preconditions | <ul><li>Task Requester is authenticated</li><li>There is a task with status assigned</li></ul> |
| Postconditions | <ul><li>A task that had status assigned is now set to done or requested</li></ul> |
| Basic flow | <ol><li>System displays tasks with status assigned</li><li>Task requester picks a particular task</li><li>System displays information of task</li><li>Task requester chooses the change status option</li><li>Task requester sets the task status to done or requested</li></ol>  |
| Alternate flow |  |
| Exceptions |  |
| Related Artifacts | US 07.01.01, US 07.02.01 |


<!-- Alden's old version
Use Case 25: Set Task Status to Done

| Category | Description |
| --- | --- |
| Participating Actors | Task Requester |
| Goal | set task status to done |
| Trigger | Task Requester chooses a Task and chooses the change status option and chooses done |
| Preconditions | <ul><li>Task Requester is authenticated</li><li>There is a task with status assigned</li></ul> |
| Postconditions | <ul><li>Particular Task status is set to done</li></ul> |
| Basic flow | <ol><li> Task requester request to view his list of task </li><li> Task requester picks a particular task </li><li> Task requester chooses the change status option </li><li> Task requester sets the task status to done </li></ol>  |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |
| Related Artifacts | US 07.01.01 |

Use Case 26: Set Task Status to Requested

| Category | Description |
| --- | --- |
| Participating Actors | Task Requester |
| Goal | Set task status to requested |
| Trigger | Task Requester chooses a Task and chooses the change status option and chooses requested |
| Preconditions | <ul><li>Task Requester is authenticated</li><li>There is a task with status: assigned</li></ul> |
| Postconditions | <ul><li>Particular Task status is set to requested</li></ul> |
| Basic flow | <ol><li> Task requester request to view his list of task </li><li> Task requester picks a particular task </li><li> Task requester chooses the change status option </li><li> Task requester sets the task status to requested </li></ol>  |
| Alternate flow |  |
| Exceptions |  |
| Qualities |  |
| Related Artifacts | US 07.02.01 |
-->

**Wow Factor**\
After a task has been successfully completed, the task provider and task requester rate the transaction. 
The system will then look at the last 5 ratings and if it surpasses a given threshold, the user's profile 
will be visibly marked as a Preferred User.   

Use Case 26: Preferred User

| Category | Description |
| --- | --- |
| Participating Actors | Task Provider and Task Requestor |
| Goal | Rate the quality of service provided and the authenticity of the task posting  |
| Trigger | A Tasks status changes from Assigned to Done |
| Preconditions | <ul><li>Task requester and provider authenticated and logged in to the app</li><li>Task requestor has a task assigned to a Task provider</li></ul>|
| Postconditions | <ul><li>The Task Provider and Task Requestor receive a rating from one another </li></ul> |
| Basic flow | <ol><li>Upon task completion, the system prompts both parties to rate one another via a notification </li><li>Task provider/requestor choose a rating and submit</li><li>System registers the ratings and saves them to the respective profiles</li></ol>  |
| Alternate flow | <ul><li>If a Task Requestor chooses to repost an assigned task, they will be sent a notification to rate the Task Provider in the case that their inadequate service was the reason the task was reposted.</li></ul> |
| Exceptions | <ol start="2"><li> One or Both Users decline to provide a rating <ol><li> System will save any rating it can, if any exsists</li></ol> |
| Qualities | A Task provider or requestor can gain a preferred status associated with their profile if the average of their recent ratings is above a threshold value. This will show up as a star next to the user's profile throughout the app |
| Includes |  |
| Related Artifacts | Wow Factor |