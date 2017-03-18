#  Welcome to the Coffee Finder – Coffee Shop Review System wiki!
Welcome to the wiki for Team 3 Coffee Finder – Coffee Shop development.  
Our team is committed to the development of the Coffee-Finder application and services platform.  
We would like to focus on the goals of the application a customer is interested in building, what motivates these goals, and specifically what application and web services features are most important to support.  
Note: The important thing that we did is created a new service called createCoffeeShopFromCommonURl which accepts a Heroku coffee shop application URL and
implement a REST client in Java to automatically call the other group’s projects and populate
your database with their data. Anita implemented this function. The path is https://gentle-coast-59786.herokuapp.com/tcss360/coffeeShop/common but this maynot be found because it is in the backend and the purpose is to take input URL and create shops.

## Group Members
Anita Paudel  
Jisu Shin  
Michael Wilson   
Thanh Le  

## Project Demonstration  
[Project demonstration slides & videos](https://docs.google.com/presentation/d/1l1V454N-X2sSyHekj0hc4Dz_TUzCGWNFL__frD07Nqo/edit?usp=sharing)  
Videos are included in slides

## Pivotal Tracker Project
[Pivotal Tracker Project URL](https://www.pivotaltracker.com/n/projects/1969647)

## Sample Maven Web Application
[Heroku Deployment Link](https://gentle-coast-59786.herokuapp.com/)

## Available Service Endpoints  

****Coffee Shop Services from project phase 1 and phase 2. For phase 3 everything can be done via gui****    

Test data: Included in the Curl command itself in JSON form. Please see the .sh file.      
It will read from the .sh (where curl command, input is given for test.) create the data with the given input.    

Create: [Create Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/create_shop.sh)  
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/create_shop.sh)     
 
Get: [Get Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_shopById.sh) (General get takes the shopid in the path)     
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_shopById.sh)         

Update: [Update Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/update_shop.sh)     
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/update_shop.sh)       

Delete: [Delete Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/delete_shop.sh)     
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/delete_shop.sh)   

****Review Services****    

Create: [Create Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/create_review.sh)  
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/create_review.sh)     
 
Get: [Get Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_reviewById.sh)  
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_reviewById.sh)       

Update: [Update Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/update_review.sh)     
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/update_review.sh)       

Delete: [Delete Test Script](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/delete_review.sh)     
Test data object: [fred.json](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/delete_review.sh)    

## Data Sharing API Definition
For the common api data sharing, we agreed that we will use the path (projectPath)/api/shops. This will return all the shops that are in the database.
No team discussed about the api for review sharing. However, we have implemeted our review class in a way that if the people want to see the data of our review class then they can make a call to our getReview. That is if they use project/review url for the get, they will retrieve the data they needed. And if they want to retrieve information about particular review, they can put reviewid.   
Coffee Shop: [Get Shop](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_shop.sh)  
Review: [Get Review](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_review.sh)
Since one or two team did not follow the api guidelines it was not easy for us to create coffeeshop from their URL.      

## Showcase Feature Description
We will be implementing the geo-coding to the coffee shop. This feature will allow the user to keep track of coffee shops near them. We will get first 15 shops by location (since google map api throws error if we query more)and return to the users based on the location. Users should be able to see a web page that shows them all of the information about coffee shops near them. Also, since the onclick function for the map is slow you might need to double click.


## Project Phase I Meeting 
Date: Monday, January 30th 2017  
Date: Monday, February 6th 2017   
Date: Friday, February 10th 2017    

**Meeting Information**  
Meeting called by Anita Paudel, at University of Washington, Tacoma  
Meeting type:	Discussion about the project phase 1  
Note taker:	Anita Paudel  
Attendees:	Jisu Shin, Anita Paudel, Thanh le, Michael Wilson  

**Agenda Topics**  

Meet and Greet (10minutes)	  
Topic:	Saying Hello, Gathering all the user stories from all the team members  
Action Items:	N/A  
Takeaways or Notes:   
The meeting will be focused on the requirements of project phase1  
We will also divide the task among the team members.  
 
User Stories (1hour30minutes)  	  	       
Topic:	Evaluating all different types of user stories   
Action Items:	Choose the user stories that we want to implement in later phase.  
Takeaways or Notes:	Selected 3 different types of user stories  
Vote Score: Unanimous - Passed  

Design the lo-fi UI (30minutes)	   
Topic:	How to Design the UI   
Action Items:	 Draw the UI sketches for 3 different features  
Takeaways or Notes:  	
Thanh Le, Jisu Shin, and Anita Paudel Drew the sketches      
And Michael Wilson created different classes which are required to implement for the feature. 
   
Class Design (1hour)    	
Topic:	Create different classes for the project    
Action Items:	Michael created Review, Coffee-Shop, Person etc. classes and defined methods as suggested by all team members.
Vote Score: Unanimous - Passed  
Takeaways or Notes:  	
Anita and Jisu will implement all the methods required for create, read, and update object status  
where-as Thanh Le and Michael will implement the methods that will be needed for the review.     

Next Meeting (5minutes)  			
Topic:	Discussing when our next meeting should be  
Action Items:	Work more on CRUD and write more code in java  
Takeaways or Notes:	Our Next Meeting will be on Monday February 13th 2017  
Meeting Ended at 1:45 PM  

## Project Phase II Meeting  
Date: Friday, February 24th 2017  
Date: Monday, February 27th 2017  
Date: Wednesday, March 1st 2017  

**Meeting Information**  
Meeting type: Discussion about the project phase II  
Note taker: Jisu Shin  
Attendees: Anita Paudel, Jisu Shin, Thanh le and Michael Wilson  

**Agenda Topics**  
 
User Stories (30minutes)  
Topic: Review and Update User Stories and Tasks  
Action Items:  
-Write new user story tasks    
-Rank and Assign points to the stories    
-Decide which user stories to complete by the end of phase II    
-Mark tasks as completed    
Takeaways or Notes:     
With reference to the phase 1 grade report, the title of the user stories changed from develop tasks to user features  
Added more user stories and tasks for phase2 (Showcase feature, Data persistence)  
Moved user stories to Current Iteration or Backlog  

Assigning development tasks (15minutes)  
Topic: Assign development tasks to individuals or programming pairs  
Action Items: Consider what tasks are best done collectively, and which tasks can be assigned  
Takeaways or Notes:   
Jisu had an idea of assigning,  
Coffee shop Create&Delete services implementation -> Jisu  
Coffee shop Read&Update services implementation -> Anita  
Review Create&Delete services implementation -> Thanh  
Review Read&Update services implementation -> Michael  
Anita wanted to assign Coffee Shop CRUD services to Anita and Jisu and Review CRUD services to Michael and Thanh (programming in pairs)  
Vote Score: 		Jisu’s idea – 1		Anita’s idea – 2  
Therefore, we decided pair programming for implementation of Model and Controller development

Model and Controller development (2hours 30minutes)    
Topic: Implementation of 70-80% of the core services with primary focus on the model and controller.    
Action Items:    
-Implemented Coffee Shop CRUD services into model and controller    
-Implemented Review CRUD services into model and controller    
Vote Score: Unanimous - Passed    
Takeaways or Notes:    
Need to persist data to a database. Current implementation does not connect to the database. Anita will create a table on the database and persist data to a database. Also, we need to revise the model and controller functionality.  

Showcase Feature (30minutes)  
Topic: New Showcase Feature  
Action Items:    
-Propose new showcase feature  
-Research new showcase feature     
Takeaways or Notes:  
New Showcase feature is proposed. Jisu will work on prototyping the showcase feature. Michael will start its implementation. Anita and Thanh will keep checking on the status of showcase feature so they can add more ideas or revise.

Test Cases (45minutes)  
Topic: Endpoints, shell scripts and JSON objects for tests 
Action Items:   
-Create endpoints for available services
-Create shell scripts for available services
-Create JSON objects for available services     
-Provide adequate documentation on the wiki page  
Takeaways or Notes:  
Available services are Coffee Shop Create, Get, Update, Delete services and Review Create, Get, Update, Delete services.  

Next Meeting (5 minutes)  
Topic: Discussing when our next meeting should be  
Action Items: Work more on Showcase feature and bring some ideas of GUI development  
Takeaways or Notes: Our Next Meeting will be on Monday March 6th 2017  

## Project Phase III Meeting  
Date: Monday, March 6th 2017  
Date: Friday, March 10th 2017  
Date: Monday, March 13th 2017  

**Meeting Information**  
Meeting type: Discussion about the project phase III  
Note taker: Jisu Shin  
Attendees: Anita Paudel, Jisu Shin, Michael Wilson and Thanh le

**Agenda Topics**  
 
User Stories (20minutes)  
Topic: Review & Update to capture the final state of the project development   
Action Items:   
-Identify new required features for a web GUI (View)   
-Add new user stories for a web GUI (View)      
-Schedule tasks into phase III (UI development)          
-Mark completed tasks        
Takeaways or Notes:         
Now, has only one phase shown in the pivotal tracker.  
Added more user stories and tasks for GUI  

Assigning development tasks (15minutes)  
Topic: Assign development tasks to individuals or programming pairs    
Action Items:   
-Consider what tasks are best done collectively, and which tasks can be assigned    
-Create the necessary team hierarchy to facilitate the project  
Takeaways or Notes:     
We decided pair programming for development of rudimentary interactive GUI  
Anita - Submit new data (new coffee shops), Lookup existing data, Edit existing data, and Delete data  
Thanh - Submit new data (new review), Lookup existing data, Edit existing data, and Delete data  
Michael - Showcase feature front end GUI  

Development of a GUI (5hours 45minutes)      
Topic: Development of a GUI to provide a web interface (View) for the services from phase I and II     
Action Items:      
-Build a web GUI (View) for Coffee Shop CRUD services      
-Build a web GUI (View) for Review CRUD services      
-Persist (save) data to the PostgreSQL database  
-Include implementation of the common data sharing API   
Vote Score: Unanimous - Passed    
Takeaways or Notes:  
Anita worked on building a web GUI that enables CRUD for data objects.  
Michael also had his own web GUI for our coffee shop application which we still had bugs.  
In the meeting, we revised the web GUIs or added more codes to those.    

Showcase Feature (30minutes)   
Topic: Develop a prototype GUI that enables Showcase feature functionality  
Action Items:     
-Build a web GUI (View) for Showcase feature       
Takeaways or Notes:   
Anita finished evrything for the GUI since Michael's cord did not work at the last minute.    
We need to check if the web GUI works with our application.    

Test Cases (1hour)  
Topic: Endpoints, shell scripts and JSON objects for tests  
Action Items:   
-Revise endpoints for available services  
-Revise shell scripts for available services  
-Revise JSON objects for available services       
-Provide adequate documentation on the wiki page   
Takeaways or Notes:   
Updated all the test cases for phase III.  
Added test cases for Showcase feature.  

Project Demonstration (45minutes)  
Topic: Demonstrate out completed coffee shop applications in class  
Action Items:  
-Create artifacts for the final presentation  
-Discuss who will present  
-Practice for the presentation  
-Include artifacts on our group’s wiki page    
Takeaways or Notes:   
We have combined with a live demonstration the use of power point slides and videos to describe and demonstrate the
functionality of our coffee shop application.    
Jisu created power point slides and videos and brought it to the final meeting.  
so others added more ideas to the artifacts.     
We have rehearsed the presentation.   

Final Check (1hour30minutes)  
Topic: Complete implementation for the majority of the core objects of our system     
Action Items:    
-Wrap up data services and functionality for our entire application  
-Check if we have completed the primary goal of phase III   
Takeaways or Notes:    
The last thing is left for the group project is a final effort.  
Attending class is necessary.  

