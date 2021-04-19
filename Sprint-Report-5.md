# Sprint Report 1

Prepared by Aaron Bager, Stephen Kiser, Omar Tiba, Nicholas Sheehan 




## Intended Progress

### Aaron Bager



### Stephen Kiser
For this sprint, my main priority was in getting our custom domain up and running, specifically **with** HTTPS and SSL encryption


### Omar Tiba
For this sprint, the goal was to add comments to most of the files from the component folder, or at least as much as I could from how I understood the code worked. 

### Nicholas Sheehan


## Progress Reflection

### Aaron Bager


### Stephen Kiser
In the end, I was able to complete the custom domain, and it is now available at [https://www.civildiscoursemap.com/](https://www.civildiscoursemap.com/), however it wasn't without complications


### Omar Tiba
I was able to add comments to 8 out of the 12 component files. For the ones I didn't comment, it was because I lacked an understanding of how the code fully worked and didn't want to comment incorrect information. 

### Nicholas Sheehan


## Problems Encountered

### Aaron Bager
 

### Stephen Kiser
In implementing the custom domain, I encountered a number of problems. First, the previous team never verified the Heroku account, as well as they never broke out of the free-tier. As such, I needed to get approval for bumping into the cheapest paid tier, as SSL Certificate handling does not work in the free-tier. Second, I ran into much complication in getting the naked domain operational (the domain with**out** "www.") as Heroku does not support Automatic SSL Certificate handling for wildcard domains, and AWS Route 53 does not support CNAME records at the root of a domain (ie - the naked domain). In the end, I was able to create a workaround by having an S3 Bucket operate as a static website who's sole purpose is forwarding to [https://www.civildiscoursemap.com/](https://www.civildiscoursemap.com/), and then have an "A Record" for the root of the domain point to that S3 Bucket.


### Omar Tiba
Some problems encountered involved trying to comment higher level code that I didn't understand. For now I decided to leave it uncommented, however most of the files left uncommented where files we touched very little or not at all as a group. Areas that took me the most to comment required me to look up additional api resources to further understand what was happening in the code. Some were also rather small with only few lines of code.  

### Nicholas Sheehan



## Projected Progress

### Aaron Bager



### Stephen Kiser
Our primary task for the final sprint is to complete presentation materials as well as finalizing our "onboarding" documents for the next group to work on this project.


### Omar Tiba
For my last tasks I will be continuing to comment some of the component files that I was unable to get to in preparation for the next group. 

### Nicholas Sheehan


## Update of Burndown chart





## Teamwork Reflections 



## Conclusion   
