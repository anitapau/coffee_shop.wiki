#  Welcome to the Coffee Finder – Coffee Shop Review System wiki!
Welcome to the wiki for Team 3 Coffee Finder – Coffee Shop development.  
Our team is committed to the development of the Coffee-Finder application and services platform.  
We would like to focus on the goals of the application a customer is interested in building, what motivates these goals, and specifically what application and web services features are most important to support.  

We have changed the Coffee Shop class to use the Review Class. For example, One call to create CoffeeShop object will create a list of Review objects, similar to BONUS EXERCISE for tutorial 4.  
Test Script: Get method will return the combined reviews and shops based on shop id. 

## Group Members
Anita Paudel  
Jisu Shin  
Michael Wilson   
Thanh Le  

## Project Demonstration  
[Demonstration](https://docs.google.com/presentation/d/1WrNnvt0GKyU4hORau10Ya_4aBNIwnHbX7vnyOYMLcRU/edit#slide=id.p)

## Pivotal Tracker Project
[Pivotal Tracker Project URL](https://www.pivotaltracker.com/n/projects/1969647)

## Sample Maven Web Application
[Heroku Deployment Link](https://gentle-coast-59786.herokuapp.com/)

## Available Service Endpoints  

****Coffee Shop Services****    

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
No team discussed about the api for review sharing. However, we have implemeted our review class in a way that if the people want to see the data of our review class then they can make a call to our getReview. That is if they use project/review url for the get, they will retrieve the data they needed. And if they want to retrieve information about particular review, they can put shopid.   
Coffee Shop: [Get Shop](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_shop.sh)  
Review: [Get Review](https://github.com/anitapau/coffee_shop/blob/master/src/scripts/get_review.sh)      

## Showcase Feature Description
We will be implementing the geo-coding to the coffee shop. This feature will allow the user to keep track of coffee shops near them. We will get all the shops by location and return to the users based on the location. Users should be able to see a web page that shows them all of the information about coffee shops near them or their favorite coffee shop.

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

Meet and Greet	  
Topic:	Saying Hello, Gathering all the user stories from all the team members  
Action Items:	N/A  
Takeaways or Notes:   
The meeting will be focused on the requirements of project phase1  
We will also divide the task among the team members.  
 
User Stories	  	       
Topic:	Evaluating all different types of user stories   
Action Items:	Choose the user stories that we want to implement in later phase.  
Takeaways or Notes:	Selected 3 different types of user stories  
Vote Score: Unanimous - Passed  

Design the lo-fi UI 	  
Topic:	How to Design the UI   
Action Items:	 Draw the UI sketches for 3 different features  
Takeaways or Notes:  	
Thanh Le, Jisu Shin, and Anita Paudel Drew the sketches      
And Michael Wilson created different classes which are required to implement for the feature. 
   
Class Design  	
Topic:	Create different classes for the project    
Action Items:	Michael created Review, Coffee-Shop, Person etc. classes and defined methods as suggested by all team members.
Vote Score: Unanimous - Passed  
Takeaways or Notes:  	
Anita and Jisu will implement all the methods required for create, read, and update object status  
where-as Thanh Le and Michael will implement the methods that will be needed for the review.     

Next Meeting  			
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
