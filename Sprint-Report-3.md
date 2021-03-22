Prepared by Aaron Bager, Stephen Kiser, Omar Tiba, Nicholas Sheehan 




## Intended Progress

### Aaron Bager
On this sprint, I wanted to complete the AWS integration, 
and create a lambda function for automatic population updating. 

### Stephen Kiser
On this sprint, my main focus was on helping Aaron complete the AWS integration, specifically having data be pulled in on a per-country basis, rather than altogether.

### Omar Tiba
For this sprint, my focus was to work with Nick to create different color themes for the map and the legend. 

### Nicholas Sheehan
For this sprint I intended to update the information and layout of the about us page and implement the alternative color themes with Omar. I also intended to audit the map data for each country that was not displaying on the map.

## Progress Reflection

### Aaron Bager
I was able to complete the AWS integration with the help of Stephen. I also assisted with developing the color blind friendly modes. The lambda function has been coded, and will update the DynamoDB table by simply passing it the corresponding country code. However, Stephen discovered that some countries share the same country code on the table, so we will have to look into an alternative solution. 

I also added a fourth spot for articles to be displayed, and got the articles to pull from S3 instead of the database, which is far more cost effective. 

### Stephen Kiser
This sprint I ended up floating between team members picking up work where they were overwhelmed (reference Problems Encountered). 

Nick audited the map and found countries that were not rendering Data, or whose names were mismatched with our database, and I implemented a "CountryAliases" feature that allows for accommodating countries who may go by multiple names (ie - USA = United States = United States of America).

I picked up the Color Scheme feature to get the colors rendering on the map itself (reference Problems Encountered), and get the script abstracted out into it's own import/file.

Towards the end of the Sprint, I was finally able to meet with the individual (Aubrey Dull) that will be in charge of the AWS account for Civil Discourse, and we were able to create that account and get the credentials to me.

### Omar Tiba
We were able to get it so the legend would update to different color schemes when a menu item was selected. With the help of Stephen we were also able to get it so that the theme selected would also change the map. In total, three new schemes were added to the legend. One theme for deutran colorblindness, tritan colorblindness, and a grayscale. 

### Nicholas Sheehan
Me and Omar we’re able to update the map legend with different color schemes, we encountered some problems and we were delayed on getting the countries on the map to change as well, Stephen was able to help finish updating the colors to the map.

I was also able to audit and record data that was preventing countries from displaying on the map.

I updated the about us page and added a footer to the map that displays the sources used for the map.



## Problems Encountered

### Aaron Bager

I ran into an issue where I was trying to decide whether to do two seperate requests or one request to get all of a countries information. After discussing it with Stephen, we agreed that although it was more difficult on the javascript end, it would be more clear to future developers of the program what was happening if we did two seperate calls. 

Stephen also pointed out that some countries share the same two character code, and that we will have to switch. After some thought, it was agreed that would be an issue for next sprint as we found this out around Friday-Saturday, which we did not think would give us enough time to pivot and correct this issue by adding three character codes. 


### Stephen Kiser
Rendering the Color Scheme onto the main map turned out to be a bear. Countless hours got dumped into this, but ultimately I figured it out. The problem laid in the fact that GEOJson is more like a technical standard, with numerous different implementations, and the implementation selected by the previous team (React-Leaflets) is one of the implementations with the fewest examples and sparsest API (when compared to just Leaflets, or just React). This implementation renders everything and performs all calculations directly onto the DOM, rather than by maintaining a reference to an object. This made it incredibly hard to alter the map at runtime.

Mid-sprint some code got merged into test that had remnants of either a much earlier form of the project, or simply a broken form of the project, however this broke our testing branch and involved a number of hours spent overnight undoing the merge, as simply abandoning it and restarting would have lost a number of features who weren't put into their own branch or who's branch was deleted after merging.

### Omar Tiba
The main problem encountered this sprint for me was having a new color scheme transfer over onto the GeoJSON map when selected from the legend. At first I thought we could use global variables since changing colors on the map wouldn't pose much security risk, but we learned that wouldn't work due to the way our version of GeoJSON works. Stephen was able to help with this problem and got it to work in the end.

### Nicholas Sheehan
Having the map change color after changing the legend was the biggest problem this sprint, with the help of Stephen we were able to finish before the end of the sprint.

## Projected Progress

### Aaron Bager
Because of how our app is now functioning, we think that the backend component of the javascript code is uneccessary. I have already begun removing a great deal of code that is now dead code due to our integration with AWS. This is however, a stretch goal. 

I want to focus on automating more of the country fields, and then figuring out how these can be scheduled. 

I also will need to look into a replacement for Census.gov as we discovered that their identical two country codes in the database, and will need to move over to the three digit country codes as unique keys. 

### Stephen Kiser
This coming sprint for me will be solely spent on migrating our AWS infrastructure into the proper account (and out of mine). Additionally I would like to instantiate multiple environments, one for Development, QA, and Prod, this way development work can continue without impacting production (as it does currently).

### Omar Tiba
This upcoming sprint, I will likely start doing some documentation work in the component files. 

### Nicholas Sheehan
For this next sprint I intend to add more accessibility options and bug fixes.


## Update of Burndown chart

![Sprint 3 - Burndown Chart](https://github.com/AaronHaNasi/team-civil-discourse/blob/master/wiki-assets/burndown3.png)



## Teamwork Reflections 
This sprint, we were a lot more productive and organized. Due to our new weekly meeting schedule with our sponsor we were able to get a good idea of what tasks we needed to accomplish before the launch date on March 25th. Early calls with the group at the start of the sprint also allowed us to quickly determine what issues we would run into. This allowed us to be more flexible in our timeline, and also allowed people to help where needed on certain tasks. This was a great benefit to us, as we don't feel like we're scrambling right now to quickly finish everything before the launch date. Our teamwork and communication continues to improve, and has been a positive impact on the project thus far. 


## Conclusion   
Overall, this past sprint (albeit some significant difficulties that arose) went better than past sprints, from an agile perspective. Tasks continually transitioned in ZenHub, along with an accurate configuration, provided us with a much more accurate and optimal burndown chart. Additionally, having deadlines mid-sprint forced us to communicate earlier in the sprint to discuss our blockers and what problems we were running into. Speaking in regards of the launch this coming Thursday, we have completed all primary features desired for the launch, allowing us to focus on minor tweaks as requested.