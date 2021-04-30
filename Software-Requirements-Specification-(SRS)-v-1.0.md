## **Software Requirements**

## **Glossary**

* [UML Diagrams](https://github.com/AkinCetin/SWE573/wiki/Glossary)


### **Functional Requirements**

1.1. As a user, I want to search a document using search bar.

1.2. As a user, I want to be able to filter my search by Author, Title, Publish Date.

1.3. As a user, I want to be able to create semantic tags.

1.4. As a user, I want to be able to filter my search using domain specific concepts such as anatomy, disease, patients.

1.5. As a user, I want to search using multiple words.

1.6. As a user, I want to be able to search a scientific document using queries

1.7. As a user, I want to see related research documents for my searches.

1.8. The users, shall submit an application in order to register to the system.

1.9. As a system admin, I want to review the submitted applications verify the applicants.

1.10. As a system admin, I want to change the tags if the articles' are tagged incorrectly.

1.11. As a user, I want to report an incorrect tag.

1.12. As a user, I want to see the articles that I tagged.

1.13. As a user, I want to see the last update dates if an article is tagged.


### **Non-Functional Requirements**

2.1. The system shall be accessible only to the registered users.

2.2. The system shall have at least 75 percent maintainability within 24 hours.

2.3. The system shall be available at least 98 percent of the time during a month.

2.4. The system shall have at least 85 percent reliability for a month.

2.5. The system shall display the research results within 2 seconds.

2.6. The system shall include 40k to 60k articles.

2.7. The system shall support The Entrez utilities for retrieving article information.

2.8. The system shall support the W3C Activity Stream to inform users of new activity.

2.9. The system shall use PubMed for articles.

2.10. The system shall use a web scraping technique to store articles in database.



## **Requirement Scenarios**

## **Scenario 1** 

### **Persona**

Amy is a famous doctor who has been working on headaches and she wants to find new documents to cite for her latest on going article.

### **Prerequisites**

Registration process is completed


### **Scenario**

1. Amy will login to the system.
2. After the login process is completed, Amy will search for an article about headache using the search tab.
3. The results will be displayed regarding to the user's search criteria.
4. If system fails to find any related documents about the topic, a notification will be displayed about the possible reasons.
5. The scenario will be considered as successful, if research results are displayed. 

### **Mockups**

### **1. Login**
<img width="458" alt="Login" src="https://user-images.githubusercontent.com/65657150/116692198-ac0ab880-a9c4-11eb-8f7f-2116f7f0ad22.png">

### **2.Search**
<img width="1395" alt="Search" src="https://user-images.githubusercontent.com/65657150/116692224-b1680300-a9c4-11eb-96e6-88306ebb80e9.png">

## **Scenario 2**

### **Persona**

Jackson is a bioengineering student who wants to do a research for his project. He discovers MedicalSearch and wants to give it a try.

### **Prerequisites**

Registration process is completed and he is logged on.
He already used the page to search for articles about headaches and tagged them.

### **Scenario**

1. He will use the sidebar to go the articles he recently tagged.
2. He will see the list of articles he tagged.
4. If there is no article tagged by Jackson, the screen will be empty.
4. If Jackson confirms the list the scenario will be considered as complete.

### **Mockups**

### **1. Main Page**
<img width="1365" alt="Main Page" src="https://user-images.githubusercontent.com/65657150/116692205-add47c00-a9c4-11eb-8ad9-c0ce0463eeee.png">

### **2. Tags**
<img width="1368" alt="My Tags" src="https://user-images.githubusercontent.com/65657150/116692216-af9e3f80-a9c4-11eb-8773-81f285d1d323.png">

## **Scenario 3**

### **Persona**

Emma is a researcher looking for articles constantly and discovers MediSearch and wants to contribute to the society.

### **Prerequisites**

She already finished the registration process and she has been using the system for almost a month.
She is logged on.

### **Scenario**

1. Emma will see the latest updates from the people she is currently following on the main page.
2. Emma will be able to see the list filtered by the update time from latest to oldest.
3. The scenario will be considered as successful, if a list filtered by date is listed on main page.

### **Mockups**

### **1. Main Page**
<img width="1365" alt="Main Page" src="https://user-images.githubusercontent.com/65657150/116692205-add47c00-a9c4-11eb-8ad9-c0ce0463eeee.png">

## **Scenario 4**

### **Persona**

Betty is a doctor who wants to do a research about headaches and discovers MediSearch.
After understanding the system she wants to report an article.

### **Prerequisites**

She already finished the registration process and she logged on to the system.

### **Scenario**

1. She will search for the article she would like to report
2. After clicking on the article she will see a report button at the loft bottom of the screen
3. She will use report screen and finish the process
4. The scenario will be considered successful if she can finish the process without a problem.

### **Mockups**

### **1. Main Page**
<img width="1365" alt="Main Page" src="https://user-images.githubusercontent.com/65657150/116692205-add47c00-a9c4-11eb-8ad9-c0ce0463eeee.png">

### **2. Article**
<img width="1375" alt="Report" src="https://user-images.githubusercontent.com/65657150/116692217-b036d600-a9c4-11eb-9a6e-221f31c62812.png">

### **3. Report**
<img width="1364" alt="Report Cont" src="https://user-images.githubusercontent.com/65657150/116692221-b0cf6c80-a9c4-11eb-863d-2c2e69ce4687.png">



