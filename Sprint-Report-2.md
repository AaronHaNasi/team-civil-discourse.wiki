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

### Omar Tiba

For sprint 2 my intended progress was to make some new visuals for how links to articles are displayed, while
I wait for the backend connection to AWS to be finished. and help fact check country data. Specifically I fact 
checked whether a country signed the millennium declaration and the country censorship rating and ranking.

### Nicholas Sheehan


## Progress Reflection

### Aaron Bager

While I did get to everything I was required to do in one way or another, it is not all fully functional.

However, that being said, it is partly functional. I do have a method of pulling population data and putting it into the database via python script, it is however, not running on a scheduled basis and has to be run manually. However, this is a relatively easy fix that can be completed next sprint. 

The audit went well, and the only major issues were having some better labeling and the color scheme, which we were already aware of, there were no large issues with the website. These fixes can easily be done next sprint, in a single day at most. 

### Stephen Kiser

### Omar Tiba

I was successfully able to create new visuals for the article links on the website using Material-UI, which is 
an api for react components. Currently each country has the same images for their articles as they are hard coded. 
The reason for this is because the transfer to AWS isn't fully complete. MongoDB also doesn't store article image URL's so 
to view how the visuals would look the images were hardcoded. 

### Nicholas Sheehan

## Problems Encountered

### Aaron Bager

As predicted, GVSU would not allow us to use their domain when our project is hosted in the cloud, issues with federal grant money were cited as the reason why. It was also mentioned as this is a student project, that puts things into question of whether policy would allow us to have this attached to the domain name. Finally, technical limitations were mentioned, that the code we were using (most of which came from the previous team that worked on the project), would not be compatible with the GVSU domain name. 

While we struggled on this sprint again getting the database changed on the front end, we were ultimately successsful. This did however, hamper other efforts in automating some data. 


### Stephen Kiser

### Omar Tiba

The main problems encountered envolved formatting the articles to look nice as well learn the different properties for
different Material-UI components.

### Nicholas Sheehan


## Projected Progress

### Aaron Bager

While I have hit slight delays, none of them are major. In fact, while this is a project to be developed throughout the semester, the app itself is being launched the end of March. I do not anticipate any issues with that launch, as the app is mostly functional and we have completed a lot of what we set out to do. 

### Stephen Kiser

### Omar Tiba

The next step for the frontend will be to address the color of the map to meet our color blindness standards, as well 
as any other UI/UX requirements. Material-UI has links and recommendations for how to meet these standards.

### Nicholas Sheehan

## Update of Burndown chart

![Sprint 2 - Burndown Chart]()



## Teamwork Reflections 



## Conclusion   
