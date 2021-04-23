# Stephen Kiser Journal 

## 01/17/21 (1 Hours) 
Completed course introductory tasks (videos, profile pictures, Zenhub, etc)

## 01/20/21 (0.5 hours)
Met with client and team for the first time. 

## 01/22/21 (1.5 hours)
Zoom meeting with team 

## Week 1 Total - 3 Hours 

***
***
***

## 01/27/21 (3 Hours) 
Spun up DynamoDB Table and interacting Lambda to check feasibility for a database system that both stores the data scraped as well as acts as a caching stage so everything can be event-driven and serverless (updated on request, not by a persistent server)

## 01/28/21 (1 hours)
Tooled around with Dynamo's options for limiting throughput and setting price caps to protect the client from overspending

## 01/31/21 (0.5 hours)
Filled out my section on the Prospectus

## Week 2 Total - 4.5 Hours 


***
***
***


## 02/03/21 (0.5 Hours) 
Met with Professor Engelsma to go over Prospectus

## 02/05/21 (2 Hours) 
Met with Sponsor for bi-weekly touch base, got action items for each party defined.
Got pricing estimates in AWS for DynamoDB Table (less than $3 month even at expected peak usage)

## 02/06/21 (2 Hours) 
Went over News Scraping APIs and methodology with team

## Week 3 Total - 4.5 Hours 


***
***
***


## 02/08/21 (4.5 Hours) 
Worked on Feasibility Report

## 02/09/21 (2.5 Hours) 
Went over Feasibility Report & Presentation with Team
Spun up example DynamoDB Table

## 02/10/21 (1.5 Hours) 
Presented Feasibility Report to class

## Week 4 Total - 8.5 Hours 


***
***
***


## 02/16/21 (5 Hours) 
Set up Team Members AWS IAM Roles and configured account credentials
Set up S3 Bucket for cached articles & associated IAM Roles
Set up Lambda Functions & associated IAM Roles
Set up DynamoDB Table for Country Attributes

## 02/17/21 (3.5 Hours) 
Call with sponsor
Team meeting discussing app structure
Worked on Lambdas with Aaron

## 02/18/21 (2.5 Hours) 
Showed Omar & Nick through previous teams app structure
Talked Omar through re-configuring header (removed Login button, moved "about us" page, added back button)

## 02/22/21 (8 Hours) 
Fixed Lambda code bug with HTTP Requests.
On call with team working on NewsAPI. Ended up running circles with MongoDB. 
Previous team left **A LOT** of bloat, all over the project.
* Discovered previous team had faux-security. Frontend locked down, backend entirely exposed.
* Multiple duplicates of the same database, slightly varying data. Only 1 in use. That 1 was hidden.
* Previous team had no documentation or comments for their code/project
* Previous team had multiple files and functions that were dead code and unused (red herrings)

Cleaned up dead code from previous team.
Created documentation for all the previous teams code. 

## Week 5 Total - 18 Hours 


***
***
***


## 02/26/21 (4 Hours) 
Worked on migrating data from MongoDB to DynamoDB

## 02/28/21 (4 Hours)
Finished Migrating data from MongoDB to DynamoDB
Worked on integrating AWS SDK into Map App

## Week 6 Total - 8 Hours 


***
***
***


## 03/01/21 (6 Hours) 
Worked on setting up API Gateway, updating NPM
Added IAM Permissions to teams access to the API Gateway service
Finished migrating all Country Data from MongoDB into DynamoDB (TODO - Convert app to read from Dynamo using API Gateway)
Worked on the app's ability to utilize the API Gateway


## 03/02/21 (2.5 Hours) 
On call with Josh from previous team. Shaved down unused and dead code. Project is 75% lighter.

## 03/03/21 (2 Hours) 
Call with sponsor. Worked on Footer.

## 03/06/21 (6.5 Hours) 
Linking new AWS backend with Web app frontend

## 03/07/21 (2 Hours) 
Worked on sprint report presentation, created tasks for coming sprint

## Week 7 Total - 19 Hours  


***
***
***


## 03/08/21 (3 Hours) 
Worked on sprint report presentation. Gave sprint presentation.

## 03/10/21 (2.5 Hours)
Had meeting with sponsor, went over desired changes, looked into accommodating aliases (different names) for countries

## 03/12/21 (1 Hour)
Had meeting with Nick going over needs for data discrepancy checking (figuring out which countries should we have data for, but aren't displaying)

## Week 8 Total - 6.5 Hours  


***
***
***


## 03/15/21 (3 Hours) 
Updated Dynamo table and app to work in tandem and support Country Aliases (like old or alternative names. ie - Swaziland has renamed themselves to Eswatini)

## 03/16/21 (11 Hours) 
On call with team, hopped between everyone to help with a variety of issues. Ended up working through the night myself trying to fix errors that arose from different merges conflicting and breaking NPM. Additionally trying to get the ColorScheme updates to show on the base map itself.

## 03/18/21 (6 Hours) 
Got ColorScheme working (also added Tritan colors and Greyscale colors), finished AWS integration (still need to do News Articles). Merged all the latest changes into test.

## 03/19/21 (1 Hour)
Call with Aubrey to create AWS account so that we can transfer all resources into a GVSU owned AWS Account

## 03/21/21 (3 Hours) 
Updated Dynamo with latest data provided by Professor Kelly-Lowenstein. Added Sources to AboutUs page. Fixed formatting on AboutUs page.

## Week 9 Total - 24 Hours 


***
***
***


## 03/22/21 (1 Hours) 
Filled out Sprint report for previous sprint

## 03/24/21 (2 Hours) 
Met with sponsor to go over last minute tweaks and thoughts about site before presentation the next day

## 03/25/21 (2.5 Hours) 
Launch of Civil Discourse map event (Civil Discourse Symposium). Had to push live update for map to fix bug preventing ColorScheme from displaying.

## 03/27/21 (2.5 Hours) 
Worked on replicating all resources related to Civil Discourse Map (currently in my account) in the GVSU owned AWS Account.

## Week 10 Total - 8 Hours 


***
***
***


## 03/29/21 (6 Hours) 
Finished migrating all resources into GVSU account. Started creating resources for Development environment.

## 03/31/21 (3 Hours)
Finished creating Development AWS Environment. Need to add environment variables into app still. Migrated main Dynamo table to use 3 Character ISO Codes as key, kept 2 Char codes as attribute

## Week 11 Total - 9 Hours 


***
***
***


## 04/05/21 (2 Hours) 
Worked on presentation slides. Purchased and validated (w/ Aubrey's help) the new domain for map with Route53. Rolled back last map deployment as errors were occurring.

## 04/06/21 (1 Hours) 
Imported Development Dynamo data into Prod

## 04/07/21 (2 Hours) 
Got custom domain working with Heroku. Worked with Aubrey to verify Heroku account with billing info. Still need to configure SSL for map.

## 04/09/21 (4 Hours) 
Started working with SSL certification only to run into blockers. Ultimately, I need to touch base with Professor Lowenstein and get his opinion, but the previous team kept us operating in the free tier of Heroku, and Heroku blocks SSL for Custom Domains unless you are not in the Free-Tier...
Had call with Sponsor, got approval for Upgrading Heroku and then reached out to Professor Perhamus and Aubrey Dull for approval.

## Week 12 Total - 9 Hours 


***
***
***


## 04/14/21 (3 Hours) 
Got approval for upgrade, worked on upgrading custom domain to have SSL Certification

## 04/16/21 (4 Hours) 
Beat my head against a wall getting SSL certification for the naked domain (civildiscoursemap.com). Finally got it working. Heroku provides SSL certification, and in AWS I have a static site redirecting all requests at naked domain into the root domain (www.civildiscoursemap.com) which then reverts to Heroku's SSL.

## 04/18/21 (1.5 Hours) 
Filled out Abstract Template for final presentation and also verified Aaron's implementation of the Cloudwatch Trigger.

## Week 13 Total - 8.5 Hours 


***
***
***


## 04/19/21 (1 Hours) 
Filled out Sprint Report

## 04/23/21 (4 Hours)
Refined Poster Slides, Recorded Lightning Talk

## Week 14 Total - 5 Hours 


## Overall Total - 133.5 Hours