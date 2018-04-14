# **SDS - Software Design Specification**

## **Introduction Document Goals**
1. Description of the product structure.
2. Preparing for implementation according to the structure.
3. Testing for data correction.
4. Testing for user authentication.
5. Efficiency tests.
 
## **Main Product Features & Capabilities**
1. Create each student his own schedule based on information from DB.
Risk: dependence on outsource company which holds our DB. We are not in control of the servers maintenance.
in addition, a lack of updating the data in the server can cause a false results. 
Level: Critical.

2. Access to information without connection to the Internet.
Risk: we can't control network issues and we want to make sure the information from DB will be available even if network is off.
Level: Critical.

3. Users Permissions are different for each different user.
Risk: each user have different permissions in the system. we need to ensure security rules to prevent from unauthorized users to enter with wrong permissions to avoid unwanted changes in DB.
Level: Critical.

Note: after speaking with the client we realized that we don't have a lot of risks in the project, because this is a unique product that answers only this school's needs.

## **UML Modeling**
### **Deployment Diagrams**
<img src="https://i.imgur.com/wN50bCY.png" width = 600px, height = 250px><br>

### **CRC Cards & Class Diagrams**
<img src="https://i.imgur.com/6xrL7uR.png" width = 400px, height = 150px><br>
<img src="https://i.imgur.com/3W1VIv0.png" width = 400px, height = 150px><br>
<img src="https://i.imgur.com/ZzMzEzZ.png" width = 400px, height = 150px><br>
<img src="https://i.imgur.com/LWtj5LT.png" width = 400px, height = 100px><br>
<img src="https://i.imgur.com/OERaEDu.png" width = 400px, height = 100px><br>
<img src="https://i.imgur.com/6YWxKnv.png" width = 400px, height = 150px><br>
<img src="https://i.imgur.com/4cFONyL.png" width = 400px, height = 150px><br>
<img src="https://i.imgur.com/7R9REJ7.png" width = 400px, height = 150px><br>
<img src="https://i.imgur.com/h5q4zJi.png" width = 400px, height = 100px><br>

**Classes UML:**<br>
Please note: our project focuses on the DB structure so we do not have classes. The class diagram below represents the connections between the tables on the DB.<br>
<img src="https://i.imgur.com/UjfNXDP.png" width = 500px, height = 400px><br>
### **Behavior: State Diagrams**
<img src="https://i.imgur.com/9H99DbM.png" width = 300px, height = 400px><br>
### **Non-functional Requirements**
* All system’s components are based on ASP.NET, which is a very comfortable environment for achieving our design goals.
* All the tables are written in SQL so it will fit to any DB we will use.
* Our system is a web-application so it is approachable from any device with a browser.

### **Risk Management**
<img src="https://i.imgur.com/AkKh0X6.png" width = 400px, height = 250px><br>

### **Wireframes**
[wireframes](https://drive.google.com/open?id=1mkb7UHk0ytKUFbvTXS__npZcvInwP0kd)

### **Related Documentation**
[User Manual](https://github.com/danielhaffuta/Reshit-Project/wiki/User-manual)<br>
[SDS](https://github.com/danielhaffuta/Reshit-Project/wiki/SDS)<br>
