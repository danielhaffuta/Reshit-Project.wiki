## Iteration Goals
* build educator and coordinator pages.
* finish principal page.
* set a student page.
* finish all teachers interfaces.
* set print option to the schedules.
* set SMS system.

## Team Roles
* Idan: Build educator and coordinator pages.
* Mor: Finish principal page with all it's permissions.
* Dana: Set print option to the schedules and set a student page.
* Daniel: Continue with designing the pages and set SMS system.
* Lotem: Integration and testing.

### Issues and boards
this iterations is detailed in this milestone page: [iteration 3](https://github.com/danielhaffuta/Reshit-Project/milestone/4)<br>
Our main project Kanban board is on this page: [board](https://github.com/danielhaffuta/Reshit-Project/projects/1)

## Visual board before iteration 3:
![before1](https://i.imgur.com/YjOpX9X.png)
![before2](https://i.imgur.com/ZZJSsL5.png)

## Visual board after iteration 3:
![after1](https://i.imgur.com/kFNV1vM.png)
![after2](https://i.imgur.com/QtNgaaz.png)

### Total Estimation
in the issue of iteration 3 attached to the milestone there is an estimation with lables.

### Product review summary
Up to now, our application include:
* login page.
* An admin page that has access to all the DB tables.
* A main form that points to all the pages in the system: 
  * Classes 
  * Courses
  * Teachers
  * Students
  * Bell system
  * Evaluation (not covered in this iteration).
  * All the classes that related to the logged in teacher.
* A class page that shows the schedule of this class:
  * An option to add and see groups in the schedule.
* A principal page that has editing options like in the main form and in addition editig schedules. 
* An educator page that contains:
  * The schedule of the class
  * A list of all the students in the class.
* A coordinator page that includes all the classes under his resposibility and with the same access as an educator
to thise classes.
* A student page which contains his details and his personal schedule.
our project can be found in this link: [here](https://idandvd.hopto.org:8090/)<br>

## Documentation
### Meeting summary
after meeting the representative of the school we got the following notes:
* add to each teacher (regular teacher, educator, coordinator and principal) a schedule of their lessons.
* set navigation buttons in the educator page.
* build a page to show all the students in the class and not in the main educator page.
* option to change evaluations in the student page and not from the course page.
* the coordinator could add a student only to his classes.

## Retrospective
we completed all the tasks in the iteration except the SMS system, because we didn't get the useable phone number from 
the school so we couldn't set the SMS system. this task will be continued in the next iteration.

## Code
#### Tests we made on the code:
Educator scenario:
- enter with an educator user name and password.
- after login check that the access is for his class only including adding students to his class.
- check access for student's details, scedules and editing the student details.
- check if group adding works.
- check if the printing of schedule works.
- check that the educator has access to all his courses and groups that he teaches.

Coordinator scenario:
- enter with an coordinator user name and password.
- after login check that the access is for his classes only.
- check access for student's details, scedules and editing the student details in his classes.
- check if group adding works.
- check if the printing of schedule works.
- check that the coordinator has access to all his courses and groups that he teaches.

Code review can be found in our project issues.
after reviewing and confirming the code is understandable and correct we closed the issues.
[project issues](https://github.com/danielhaffuta/Reshit-Project/issues)

### Next Iteration Planning
The next iteration planning is on this page: [iteration 4](https://github.com/danielhaffuta/Reshit-Project/wiki/Iteration4-Evaluations)