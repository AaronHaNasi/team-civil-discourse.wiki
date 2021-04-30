# Aaron Bager Journal 

## 01/16/21 (1.5 Hours) Started development journal.  Watched videos, read
syllabus, schedule, and course info document.

## 01/18/21 (1 Hours) Researched into web scraping for article script. 

## 01/20/21 (0.5 Hours) Met with client and team for the first time. 

## 01/22/21 (1.25 Hours) Filled out Photo Release Form Zoom meeting with team 

## 01/27/21 ( 1 Hours )

Reached out to client and previous team for additional info.  Started work on
prospectus

## 01/31/21 ( 0.25 Hours)

More work on prospectus 

## 02/01/21 ( 0.75 Hours )
 
Finalizing prospectus Organizing wiki 

## 02/03/21 ( 0.5 Hours ) Prospectus Meeting

## 02/04/21 ( 4 Hours ) Looking into APIs for news article gathering; bing news
search, newsapi, usearch, media stack, possibly using a single source for
articles. 

looking into WCAG 2.0, and Grand Valley State University Policies on website
accessibility

looking into population APIs; settled on census.gov, got API key 

browsing code 

Researching prices of heroku vs amazon AWS

Writing up itinerary for meeting with client 

## 02/05/21 ( 3.25 Hours )

Meeting with client.

Emailed previous team to check on access of resources.

Looking into news article back ends 

Experimented with census.gov api, managed to write small script for proof of
concept 

## 02/06/21 (3.5 Hours) 

Researched into pulling requests from New York Times, discovered New York Times
Article Search API

Worked with Josh to get into Heroku app 

Talked with group over article scraping: going to try to use newsapi and try to
cache articles instead of making constant calls 

## 02/07/21 (4 Hours)

Feasibility Study

Fixing issues with zenhub and github 

## 02/08/21 (6 Hours)

Completing Feasibility Study

Feasibility Presentation 

## 02/09/21 (1.5 Hours)

Team meeting to go over presentation

## 02/10/21 (1 Hours)

Class, presentation

## 02/11/21 (1 Hours)

Got initial python script for newsAPI call

## 02/12/21 (0.5 Hours)

Added more to Python script

## 02/13/21 (2 Hours)

Messing with Queries on newsAPI: It doesn't seem to like domains being
specified. Going to try and see if specifying them in a different field will
give better results. 

## 02/16/21 (2 Hours)

Worked on gettting lambda function for caching articles set up 

## 02/17/21 (4.5 Hours)

Met with client. Collaborated with Stephen on lambda functions

Worked on spinning up website locally 

Assisted Omar and Nick with spinning app up

## 02/21/21 (7 Hours) 

Worked on front end - got initial article display through a workaround to be
fixed on migration to DynamoDB, mongodb was causing us a lot of issues. 

Got backend script working in AWS lambda

Met with group 

## 02/22/21 (2.5 Hours)

Pushed everything to master branch to close out sprint 1

Deployed changes to Heroku app; debugged some issues there

Helped fill out the Sprint Report 1

Team Evals

Met shortly with professor about security issues we ran into

Populated zenhub with tasks for current sprint and future sprint  

## 02/24/21/ (0.5 Hours)

Met with client 

## 02/25/21 (2.25 Hours)

Fact checking information provided by client 

Checking if various information can be pulled in by regex

Reaching out to IT and other people working at GVSu about domain name

Population API pull with python script 

## 02/28/21 (3.5 Hours)

Worked with Stephen on AWS integration into the front end 

Finished Fact Checking 

## 03/01/21 (2 Hours)

Met with Stephen about AWS

Worked on accessibility audit

Worked on resolving accessibility issues

## 03/02/21 (5.75 Hours)

Worked on population automation; temporarily putting them into mongodb 

Completed inputting population into mongodb

Prepared presentation for Padnos Board Meeting

## 03/06/21 (9 Hours) 

Worked on AWS lambda function to return individual country responses

Worked on Integrating Lambda functions with Stephen on discord call

Reviewed Omars article card changes

## 03/07/21 (6 Hours) 

Continued work on Integrating AWS into app in place of mongodb 

Team meeting

Finished sprint:
	* Sprint report
	* Sprint presentation
	* Prepared for 3rd sprint by filling zenhub, and assigning tasks

## 03/16/21 (6 Hours)

Finished AWS integration. Helped Omar and Nick with their changes

Met with Stephen to work on lambda functions. 

## 03/17/21 (0.5 Hours) 

Sponsor meeting 

## 03/18/2021 (5 Hours) 

Meeting with Stephen, worked on Color map and AWS integration

## 03/20/2021 (4 Hours)

Completed AWS integration

## 03/21/2021 (3 Hours)

Got population API pull into AWS lambda 

Updated database entries

Worked on sources/footer area

Corrected millennium typos on country about pages and about us page

added spot for 4th article 

## 03/22/2021 (1.25 Hours)

Sprint Report

Met with Sponsor 

## 03/23/2021 (5 Hours)

Made some last minute changes at request of sponsor

Loaded tasks for next sprint after realizing we forgot 

Played with article scraping, looked into alternative solution

# 03/24/2021 (1 Hours)

Made changes to article scraping. Stitched together nice array of articles for unveiling tomorrow 

Met with sponsor

Made small fixes to site for unveiling. 

# 03/29/2021 (1.5 Hours)

Worked on code clean up

# 03/30/2021 (1.50 Hours)

More work on code cleanup; getting it actually merged into the test branch. 

Looking into scheduling lambda functions 

Updating code so it pulls from now AWS account, added PROD and DEV comments 

## 03/02/2021 (2 Hours)

Worked on automating population data: going to use one lambda function and just update all countries in there

## 03/03/2021 (2 Hours)

Finished populationa utomation; also fixed country codes in database where applicable 

## 03/05/2021 (1.5 Hours)

Prepared for presentation, closed out sprint. Dealt with Heroku deployment issues 

## 03/06/2021 (3 Hours)

Trying to fix deployment issue to Heroku

## 03/07/2021 (1 Hours)

Sprint 4 presentation

## 03/07/2021 (1.5 Hours)

Fixing article display; migration broke it. 

Met with sponsor

## 03/15/2021 (2.5 Hours)

Set up cloud watch for population; should be automated and runnign daily

Began newscatcher migration for in the development enviornment

Set up seperate heroku app for development; people can push their tests there instead of to the main app. 

## 03/17/2021 (3 Hours) 

Writing documentation for next team; possible tasks, how our app works

Figuring out why population wasn't updating; prod lambda function wasn't updated. Configured settings to prevent time out 

Exploring world bank API 

## 03/18/2021 (3 Hours)

Working with newscatcher: stayed with news api because of lack of needed parameters: images and publishing source. 

## 03/19/2021 (2 Hours) 

Working on final checklist, sprint report and evals. 

## 03/21/2021 (3 Hours)

Poster slide work

## 03/27/2021 (2 Hours)

Final Report

## 03/28/2021 (2 Hours)

Final report, poster session

## Total 140.25 Hours 
