# Sprint Report 1

Prepared by Aaron Bager, Stephen Kiser, Omar Tiba, Nicholas Sheehan 




## Intended Progress

### Aaron Bager

I intended to build a python script, that would then be used in conjunction with AWS Lambda, to pull in articles from NewsAPI, and then upload articles to a S3 storage bucket, which could then be pulled into the app. 

### Stephen Kiser
I intended to get all of the AWS services set up (S3, DynamoDB, Lambda, API Gateway), with associated IAM roles, as well as begin migrating MongoDB data into Dynamo. Also I wanted to have AWS credentials created for all of our developers to have access to the specific services in question.

### Omar Tiba
For sprint 1 I was going to work on the front end of the project. Some tasks include making a JSON parser which would interpret the data received from NEWSapi, displaying NEWSapi data to a single country to start proof of concept, and begin setting up the framework for receiving data from our S3 bucket. 

### Nicholas Sheehan
I intended to help develop the front end of the project. The main task was to develop the JSON parser with Omar. The JSON parser would process the data from NEWSapi and display it onto a country.


## Progress Reflection

### Aaron Bager

I was able to get the Python Script working on AWS Lambda, however, I was not able to get it into the S3 bucket, as I stepped in to help with the front end with Omar and Stephen. This was done in order to make sure we have something working and a proof of concept to give to our client at our next meeting. 

### Stephen Kiser
I was able to get most of my tasks completed, all except for the API Gateway, and then our team ran into a snag with MongoDB, as mentioned by the other developers, that blocked my starting of data migration.

### Omar Tiba
I was able to build the JSON parser, but ran into issues with MongoDB that prevented me from properly storing new data from the JSON file(more info in Problems Encountered). With the help of Aaron and Stephen we eventual were able to display some article data to the website and have it redirect to the article in question when clicked on.   

### Nicholas Sheehan
I was able to help build the JSON parser and the article cards used to display the article data. However, issues with MongoDB delayed further development.

## Problems Encountered

### Aaron Bager
The python script was rather easy, however, Lambda did give me some issues. Requests, one of the libraries I was using, specifically in order to make HTTP requests to the API, was not included in AWS lambda. I then restructured the code so that it used urllib3, which required a little more code, but was just as effective. 

I also struggled with the front end, as my team and I discovered that there were multiple duplicate databases, that we to date have not discerned the reason of. The front end is only pulling from one of those databases.

### Stephen Kiser
Essentially, the previous group left duplicates of their Database present in MongoDB on the front page, with the actual active Database nested beneath a few layers. We spent many hours trying to figure out why our MongoDB calls weren't working, and this consumed much of our allocated worktime, and acted as a blocker for migrating the data, on top of the time consumption.

### Omar Tiba
While Stephen was working on migrating over to DynamoDB, I decided to continue using the current MongoDB to store article data and create a proof of concept for how we would pull from a database and print it to the website. However, it turns out the last group had multiple nonworking databases which were exact copies of the working database. The real database we were supposed to be using and editing to receive data was hidden below in a tab called "map" which we assumed to be sample data, since the 4 fake databases were in a tab called "data". This caused us to waste many hours of our time trying to figure out why our new data was not being stored/printed. 

### Nicholas Sheehan
As stated by the previous developers, duplicate databases left from the previous group prevented article data from getting to the right location, our team had to spend a very large portion of our time fixing this bug and getting the information to display properly.


## Projected Progress

### Aaron Bager
The next crucial steps are to get the audit started, and get the DynamoDB set up. I also still want to automate the pulling of population data, which should be relatively simple now that I have a better understanding of how lambda works. I also wish to meet with the client sometime this week to explain some of the difficulties we ran into and some of the security concerns that Stephen voiced. 


### Stephen Kiser
To fix the setbacks that occurred in the previous sprint, I have already begun documenting the previous teams code, as well as plugging some of the security flaws as I discover them. With the documentation, this was already accounted for in our sprint planning (for a later sprint), so thankfully this is simply a reorganization of our pre-existing schedule. As for the security flaws, we will be having a meeting with our sponsor, as these security flaws are related to a featureset (an admin portal) that we do not believe he was even aware existed, so it may be desirable to him for us to simply block off the affected featureset.

### Omar Tiba
The next step I see for the frontend is waiting for the transition from mongoDB to DynamoDB. Then we can start pulling more article data and move away from proof of concept. In the meantime I can work on getting the visuals for the article component on the website looking a lot nicer and presentable.  

### Nicholas Sheehan
I will continue to help develop the frontend of the project. Working on visual aspects of the project and displaying more article data to the map. I will also be fact checking the data in the project to make sure everything displayed on the project is accurate.


## Update of Burndown chart

Due to the MongoDB setbacks, we are slightly behind schedule, however not drastically. The setbacks produced by the MongoDB blockers did allow some of our members to pull in work originally allocated for future sprints. Becoming more familiar and habitually used to interacting with ZenHub, will also aid in a more finely tuned Burndown chart (as opposed to this current chart whose only jump occured on the final day of the sprint)
![Sprint 1 - Burndown Chart](https://github.com/AaronHaNasi/team-civil-discourse/blob/master/wiki-assets/Burndown%20Chart.PNG)



## Teamwork Reflections 

We think that we need to communicate better. There were some communication issues that led to some delays, i.e., the article display not being as functional as we would have liked it. We believe if we are more active with weekly calls that can help a great deal, as that is when we are our most productive, and we are able to use functionality such as screen sharing to explain and show various concepts rather than try to do it over slack. 


## Conclusion   
Our Scrum/Agile implementation is one area that we have yet to become familiar with, but we hope that in the coming sprints, as we create, work on, and complete more tasks, we will be able to dial this in to provide a more accurate Burndown represenation.