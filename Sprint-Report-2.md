Prepared by Aaron Bager, Stephen Kiser, Omar Tiba, Nicholas Sheehan 




## Intended Progress

### Aaron Bager

On this sprint, I planned to automate changing population data on the database side using lambda functions and the API provided by census.gov 

I also was to assist Stephen in performing the database migration from mongodb to AWS DynamoDB. 

I was going to look into getting the gvsu.edu domain name attached to our project. 

As a last minute part of our sprint, I was going to report to the Padnos/Sarosik board on the contributions our team has made to the project at the request of Professor Lowenstein. 

Like the rest of my team, I also contributed to fact checking and ensuring that our data was accurate. 

I was also to perform a WCAG audit. 

### Stephen Kiser

* Fix the security flaws discovered during Sprint 1
* Clean up as much unused code as possible to make the package more lightweight.
* I wanted to finish the creation/integration of API Gateway so that our Lambda functions could be utilized.
* Finish migration of MongoDB to DynamoDB data

### Omar Tiba

For sprint 2 my intended progress was to make some new visuals for how links to articles are displayed, while
I wait for the backend connection to AWS to be finished. and help fact check country data. Specifically I fact 
checked whether a country signed the millennium declaration and the country censorship rating and ranking.

### Nicholas Sheehan

For this sprint I intended to review and fact-check the data being used in our project with the other members of the team. I intended to specifically fact-check the poverty rate and the percent of population with internet access.

## Progress Reflection

### Aaron Bager

While I did get to everything I was required to do in one way or another, it is not all fully functional.

However, that being said, it is partly functional. I do have a method of pulling population data and putting it into the database via python script, it is however, not running on a scheduled basis and has to be run manually. However, this is a relatively easy fix that can be completed next sprint. 

The audit went well, and the only major issues were having some better labeling and the color scheme, which we were already aware of, there were no large issues with the website. These fixes can easily be done next sprint, in a single day at most. 

### Stephen Kiser

* Removed Admin Portal that presented unwanted security flaws
* Met with a member of the previous team to identify and remove unused code/bloat
* Finished implementation of the API Gateway so that our Lambda functions can now operate (this is a big one)
* Migrated all of our data from MongoDB into DynamoDB
* Professor Kelly-Lowenstein delegated some work mid-sprint for us to fact check the data being put into the database, as well as guarantee it was up to date

### Omar Tiba

I was successfully able to create new visuals for the article links on the website using Material-UI, which is 
an api for react components. Currently each country has the same images for their articles as they are hard coded. 
The reason for this is because the transfer to AWS isn't fully complete. MongoDB also doesn't store article image URL's so 
to view how the visuals would look the images were hardcoded. 

### Nicholas Sheehan

I was able to review and fact-check all of my assigned data points for this sprint. All of the data that is displayed in our project is now confirmed true.

## Problems Encountered

### Aaron Bager

As predicted, GVSU would not allow us to use their domain when our project is hosted in the cloud, issues with federal grant money were cited as the reason why. It was also mentioned as this is a student project, that puts things into question of whether policy would allow us to have this attached to the domain name. Finally, technical limitations were mentioned, that the code we were using (most of which came from the previous team that worked on the project), would not be compatible with the GVSU domain name. 

While we struggled on this sprint again getting the database changed on the front end, we were ultimately successsful. This did however, hamper other efforts in automating some data. 


### Stephen Kiser

* Early in the sprint, the unused code proved to be very confusing. Meeting with a member from the previous team helped resolve this.
* When integrating the API Gateway, I flip-flopped if it was the best solution. Ultimately, after attempting to pivot and attempt an alternative method (native AWS SDK integration) I realized that the API Gateway was the optimal solution.

### Omar Tiba

The main problems encountered involved formatting the articles to look nice as well learn the different properties for
different Material-UI components. Other than that there were no major problems.

### Nicholas Sheehan

There were no major problems during my development this sprint as most of my tasks came from fact-checking rather than editing the project.

## Projected Progress

### Aaron Bager

While I have hit slight delays, none of them are major. In fact, while this is a project to be developed throughout the semester, the app itself is being launched the end of March. I do not anticipate any issues with that launch, as the app is mostly functional and we have completed a lot of what we set out to do. 

### Stephen Kiser

* I want to continue the AWS implementation and move to serverless, removing all dependencies upon MongoDB (there is currently still 1 feature that relies upon it)

### Omar Tiba

The next step for the frontend will be to address the color of the map to meet our color blindness standards, as well 
as any other UI/UX requirements. Material-UI has links and recommendations for how to meet these standards.

### Nicholas Sheehan



## Update of Burndown chart

![Sprint 2 - Burndown Chart](https://github.com/AaronHaNasi/team-civil-discourse/blob/master/wiki-assets/burndown2.png)



## Teamwork Reflections 

This sprint, we were more proactive which led to positive results. We also met more, and agreed to meet with our sponsor more. We also met to work on our presentation rather than meeting just to go over our completed presentation and to practice. Overall, our teamwork is far better this sprint than it was the previous sprint, and we think this will be a continued positive impact through the rest of the semester and the project. 


## Conclusion   

While a couple of snags were hit, we are on for the most part on track. The app is set to be unveiled March 25th, and we are certainly on track to get everything the sponsor asked for by that date. There is also plenty of work to be done after the unveiling, as well as ideas for additional features for stretch goals. An area we could improve on in this next sprint is moving things to the done pipeline in Zenhub rather than doing that all at the end. 