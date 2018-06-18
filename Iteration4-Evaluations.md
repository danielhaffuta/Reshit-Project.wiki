## Iteration Goals
* set printing option for report cards and student schedules.
* set evaluation pages for student and for course.
* set deleting option in every editing file.
* finish all teachers interfaces.
* fix last iteration code according to the client's notes. 
* set SMS system.

## Team Roles
* Idan: Set printing option for report cards and student schedules.
* Mor: Set evaluation pages for student and for course and set deleting option in every editing file.
* Dana: Finish all teachers interfaces.
* Daniel: Continue with designing the pages and set SMS system.
* Lotem: Integration and testing.

### Issues and boards
this iterations is detailed in this milestone page: [iteration 4](https://github.com/danielhaffuta/Reshit-Project/milestone/5)<br>
Our main project Kanban board is on this page: [board](https://github.com/danielhaffuta/Reshit-Project/projects/1)

## Visual board before iteration 4:
![before1](https://i.imgur.com/YjOpX9X.png)
![before2](https://i.imgur.com/ZZJSsL5.png)


### Total Estimation
in the issue of iteration 4 attached to the milestone there is an estimation with lables.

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
to these classes.
* A student page which contains his details and his personal schedule.
* option for printing a single student report card with a format from the school.
* option for printing a single student schedule.
* new form for editing student evaluations.
our project can be found in this link: [here](https://idandvd.hopto.org:8090/)<br>

## Documentation
### Meeting summary
after meeting the representative of the school we got the following notes:
* add an option to print all student schedules with a press of a button.
* add a new teacher type - teacher for children with special needs.
* in the student evalution form add a link list of all the students in the class for transition between evaluations.

## Retrospective
In this iteration we finished all forms that are related to the evaluations and the report card.
We finished most of the tasks on time and solved many bugs in the system.
we finished the SMS system that asks confirmation from the parents about moving the student to a group instead of a lesson.

## Code
#### tests we made in this iteration:
testing student evaluations form:
- enter an evaluation to the a curtain course.
- check if the evaluation was inserted to the right place in the DB.
- this test passed.
- we checked a fast transition between 2 fields of evaluation and it failed.
- currently working to fix it.

testing SMS answers:
- enter students to a certain group and then choose where to sent te SMS for confirmation.
- we answer the text with yes, no and verbal confirmation to check all the different ways.
- check if we got the answers right.
- this test passed.

Code review can be found in our project issues.
after reviewing and confirming the code is understandable and correct we closed the issues.
[project issues](https://github.com/danielhaffuta/Reshit-Project/issues)


# Project summary

### Delivery
The product will be delivered in two forms:
1. The actual product will be delivered as a Web site in the following address:.
2. The code releases and product documentation will be delivered in this GitHub repository.

### Project-wide retrospective
#### Lessons and conclusions
1. Solutions found in contradiction to the project director can be better than solutions provided by the director, and the team should always rely on their own intuitions as the actual developers.
2. Limitation should always be presented to the organization at each meeting since as non-developers the client usually doesn't understand the difficulties present to the team 
3. Documentation is important only to a point at which no one will need it. The project documents should always be concise and accurate to the nature of their purpose.

Overall, the project worked very well and communicatios both inside the team and with the organization were good. The code was written professionally and the product was delivered with high standards. Improvements could have been made by including all the team members in even minor decisions for comprehensive feedback. Challenges were encountered in the form of external services integration such as Firebase, but all challenges were consequentially resolved. The [risk management table](https://github.com/danielhaffuta/Reshit-Project/wiki/SDS) was accurate from the start and due to the risks being thought for the difficulties made by them were easier to handle. Work with the client was very productive and each meeting led to major improvements in the product. At this point, no further support for the product has been discussed.

### Work process
The work process was done in Agile. each iteration lasted about 2 weeks and in the end of each iteration we held a meeting with the client and got notes to improve our product. Commits were done to the master branch, because the iterations were frequent so was the commits. in the process we made code reviews to each other constently and made the code more efficient. this work process was veryy good for us because we saw advancement in each iteration and we got feedback from the client that helped us make a better priduct for them.

### Testing
all along the code writing we made scenarios testing to check if owr code does what it suppose to do. 
we didn't get a chance to do a full workupto the system and check it with all the data.

### Team values perspective
