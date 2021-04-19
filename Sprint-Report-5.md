# Sprint Report 1

Prepared by Aaron Bager, Stephen Kiser, Omar Tiba, Nicholas Sheehan 




## Intended Progress

### Aaron Bager

I planned on migrating from NewsAPI to NewsCatcher in the AWS Lambda we have for getting news articles. I also was to get some simple documentation for the next team to use to better understand the code. I also created a second heroku app for testing the app in development stages so the main app can stay up and running at all times. Finally, I was to schedule the Lambda we had to update population data to run every day. 

### Stephen Kiser
For this sprint, my main priority was in getting our custom domain up and running, specifically **with** HTTPS and SSL encryption


### Omar Tiba
For this sprint, the goal was to add comments to most of the files from the component folder, or at least as much as I could from how I understood the code worked. 

### Nicholas Sheehan
My goal for this sprint was to find and document any remaining bugs and to try to reach one of our stretch goals of automating the civil discourse rankings.


## Progress Reflection

### Aaron Bager

I was able to get the CloudWatch running the Population Lambda once a day, so now population updates once a day. I was also able to get a small amount of documentation started.

I also worked on  the NewsCatcher migration from NewsAPI however, I detailed the issues below and why we chose to continue on with NewsAPI. 

### Stephen Kiser
In the end, I was able to complete the custom domain, and it is now available at [https://www.civildiscoursemap.com/](https://www.civildiscoursemap.com/), however it wasn't without complications


### Omar Tiba
I was able to add comments to 8 out of the 12 component files. For the ones I didn't comment, it was because I lacked an understanding of how the code fully worked and didn't want to comment incorrect information. 

### Nicholas Sheehan
After testing our code from this sprint the map seems to be running as intended with no bugs that prevent the map from displaying correctly. However, given the abstract rankings of civil discourse we were unable to automate the rankings. This feature will have to be implemented with the next group that works on the map.


## Problems Encountered

### Aaron Bager
 
While I was able to complete the migration to NewsCatcher, I discovered it did not meet our needs like NewsAPI did. I however, left the code in case the next team wishes to use that instead of NewsAPI as it has a wider array of sources. The number of sources is what made NewsAPI undesirable in the end, as we were not able to get enough articles on the specific topic that our sponsor wanted. This prevented us from expanding the articles to other countries; while this can be done easily, the articles will not be related to the topic of civil discourse.

There were some small trivial problems encountered with the cloudwatch, some settings that needed to be changed; the lambda needed a longer time to run so we gave it 4 minutes to update all the countries, which is still trivial in terms of billing. 

### Stephen Kiser
In implementing the custom domain, I encountered a number of problems. First, the previous team never verified the Heroku account, as well as they never broke out of the free-tier. As such, I needed to get approval for bumping into the cheapest paid tier, as SSL Certificate handling does not work in the free-tier. Second, I ran into much complication in getting the naked domain operational (the domain with**out** "www.") as Heroku does not support Automatic SSL Certificate handling for wildcard domains, and AWS Route 53 does not support CNAME records at the root of a domain (ie - the naked domain). In the end, I was able to create a workaround by having an S3 Bucket operate as a static website who's sole purpose is forwarding to [https://www.civildiscoursemap.com/](https://www.civildiscoursemap.com/), and then have an "A Record" for the root of the domain point to that S3 Bucket.


### Omar Tiba
Some problems encountered involved trying to comment higher level code that I didn't understand. For now I decided to leave it uncommented, however most of the files left uncommented where files we touched very little or not at all as a group. Areas that took me the most to comment required me to look up additional api resources to further understand what was happening in the code. Some were also rather small with only few lines of code.  

### Nicholas Sheehan
There was no problems when searching for bugs within the code. However, as stated before, we were unable to make an accurate algorithm to rank each country's level of discourse. This feature will be documented and presented to the next development group.



## Projected Progress

### Aaron Bager

For now, we are going to finish our documentation and then prepare and perform our final presentation. 

### Stephen Kiser
Our primary task for the final sprint is to complete presentation materials as well as finalizing our "onboarding" documents for the next group to work on this project.


### Omar Tiba
For my last tasks I will be continuing to comment some of the component files that I was unable to get to in preparation for the next group. 

### Nicholas Sheehan
Our final tasks will be documentation and preparation for our final presentation.

## Update of Burndown chart


![Sprint 5 - Burndown Chart](https://github.com/AaronHaNasi/team-civil-discourse/blob/master/wiki-assets/burndown5.png)



## Teamwork Reflections 

In this last sprint, there was a lot of more isolated work. However, we were still able to accomplish our respective tasks and come together to write our sprint report. There was some collaboration on some things such as the population CloudWatch. 


## Conclusion   

We are wrapping up development and working on preparing for another team to continue our development. We are hoping to give them the tools to get farther than we did. We spoke with our Sponsor and gave him suggestions on how to proceed next semester if he would like to; we think it is possible to get more country articles, however, there may be some work that has to be done with Machine Learning. 
