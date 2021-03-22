Prepared by Aaron Bager, Stephen Kiser, Omar Tiba, Nicholas Sheehan 




## Intended Progress

### Aaron Bager
On this sprint, I wanted to complete the AWS integration, 
and create a lambda function for automatic population updating. 

### Stephen Kiser
On this sprint, my main focus was on helping Aaron complete the AWS integration, specifically having data be pulled in on a per-country basis, rather than altogether.

### Omar Tiba


### Nicholas Sheehan


## Progress Reflection

### Aaron Bager
I was able to complete the AWS integration with the help of Stephen. I also assisted with developing the color blind friendly modes. The lambda function has been coded, and will update the DynamoDB table by simply passing it the corresponding country code. However, Stephen discovered that some countries share the same country code on the table, so we will have to look into an alternative solution. 

I also added a fourth spot for articles to be displayed, and got the articles to pull from S3 instead of the database, which is far more cost effective. 

### Stephen Kiser
This sprint I ended up floating between team members picking up work where they were overwhelmed (reference Problems Encountered). 

Nick audited the map and found countries that were not rendering Data, or whose names were mismatched with our database, and I implemented a "CountryAliases" feature that allows for accommodating countries who may go by multiple names (ie - USA = United States = United States of America).

I picked up the Color Scheme feature to get the colors rendering on the map itself (reference Problems Encountered), and get the script abstracted out into it's own import/file.

### Omar Tiba


### Nicholas Sheehan


## Problems Encountered

### Aaron Bager



### Stephen Kiser


### Omar Tiba


### Nicholas Sheehan

## Projected Progress

### Aaron Bager
Because of how our app is now functioning, we think that the backend component of the javascript code is uneccessary. I have already begun removing a great deal of code that is now dead code due to our integration with AWS. This is however, a stretch goal. 

I want to focus on automating more of the country fields, and then figuring out how these can be scheduled. 

I also will need to look into a replacement for Census.gov as we discovered that their identical two country codes in the database, and will need to move over to the three digit country codes as unique keys. 

### Stephen Kiser


### Omar Tiba


### Nicholas Sheehan



## Update of Burndown chart

![Sprint 3 - Burndown Chart](https://github.com/AaronHaNasi/team-civil-discourse/blob/master/wiki-assets/burndown3.png)



## Teamwork Reflections 



## Conclusion   

