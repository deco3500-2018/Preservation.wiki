Put our achievement here.
## Introduction ##
Our app aims to promote awareness about local history and culture to both tourists and locals. The main function of the app is to allow users to look up information of structures related to the history and culture of the country they have selected. The application features a map that shows markers of the location of the structures we have on our list. It also features the ability to direct users from their current location to any of the markers they have chosen. The most unique feature that you will find when using the app is the AR function, which shows an overlay of what the structure/location looked like back in the day over what your camera is pointing at. We hope that this will enhance the users’ experience when they travel to these locations in a way they’ve never felt before.

## Problem Space ##
Often times when people go on tours, they would be brought to historical places by their travel agent/tour guide. However, people who go on vacation without tours do not have a chance to visit these interesting places as they would have no prior knowledge about them and these locations normally do not appear in travel recommendations. 

In addition to that, people who have visited these unique places tend to easily forget about them once they have finished their trip. As there aren’t many websites or travel companies that recommend these locations, sooner or later, these places will be forgotten or not be paid any attention that they might get demolished or vandalised. Therefore, we are trying to preserve the history and culture of these locations/structures by creating an app that recommend users to visit these locations while providing a unique experience found nowhere else.

According to the Australian Bureau of Statistics, it was reported that the number of visitors in June 2018 has seen an increased growth of 3.1% compared to June 2017. Based on interviews we’ve conducted with travellers from all over the world, only a few interviewees remember information/stories related to the history and culture of the places they’ve visited. This makes the preservation of history and culture ever more important as more and more people are travelling around the world but the history and culture of most countries are being forgotten.

## Solution ##
The solution that we are proposing is an app that acts as an archive that stores information about structures and events related to the history and culture of each country. This way, travellers will have an app that would recommend places that they normally wouldn’t visit that are culturally rich. However, what we are building is not just another wiki clone, we will be enhancing the user experience adding functions to plan out the best journey for them to visit all the places they have selected on the map. On top of that, we are offering a unique AR experience that lets the users feel like they have travelled back into the past by showing them an image or video of the location/structure from the past overlaying the scenery of the current location. With this app, we hope to spread awareness about the importance of preservation of history and culture of each country and make these travellers’ experience even more memorable. 


## Interview ##
* How frequently do you travel to new places?
* How do you normally get information? (eg. Information Centres, Tours, Previous research before  arriving, just    exploring the city)
* Do you plan your trip with places that you want to go prior to arriving?Do you wish you could find out more about the history of places you visit? What stops you?
* Other than history what do you want to know more about from the places you visit? (eg. accommodation, food, transport)
* How do you solve language barrier problems? (Not familiar with the language they use, speaking, reading, writing) 
* When you go on vacation on another country, what kind of activities do you prefer?(Discovering, learning about local    culture etc / have fun, adventure, theme parks / mix of both)
* When you are in another country, how do you travel from one place to another? ( Walking, cycling, bus, taxi, organized by tour, etc)
* What functions they want for an app to help them during their trip? (except translation)
* Can you recall any memory of (those) countries’ historical culture or any stories from said country?
* Most memorable location of another country?

**Interview result**
* Part A 
https://docs.google.com/document/d/17i5rJKkXN-_57KGSl5Ga2aISEgCgUTZJa4340MX9xwU/edit?usp=sharing
* Part B 
https://docs.google.com/document/d/1Jr0OQKJTzRmTzTvPQ-yHsGogws2F19SZuveXVN4vsok/edit?usp=sharing

**What did we learn**

About 70- 80% of respondents got their information online or from friends who had visited the area. 
Most people planned ahead, but allowed some flexibility in travel options. 
Many people used public transport, buses, trains etc to get around while travelling.
About a third were interested in history culture, but most  others were mainly interested in information about food, shopping, accommodation, places to visit, and tips from local people.

Some Quotes:
Interviewees expressed an interest in new features such as social sharing  of travel  information on a device :
* “The information will just pop up and you can kinda share the information with your friends.  Not like Tripadvisor where you have to write a whole review, just short social  posts like “I found this cheap restaurant.”.  Social sharing and a map component.”
* “Reviews from real people. Also list of actions “not-to-do”. For example, don’t drink unfiltered water in India. “

Few respondents used formal guided tours but they were interested in a more authentic experience or information about from real locals 
* “How the locals live normally, what they do everyday, what they value.  What they eat,   how they live”   - Ofi
* “I always try to get tour packages that involves going to iconic/historical locations or aboriginal villages to learn more about the history and culture that you normally wouldn’t even know of” - Chua
They wanted information from real people without commercial interests.
* “Tips about the place from real people.” - Emma   


## User experience requirement ##
* “I want the ability to quickly share photos and short posts about a place easily with others in my social network”
* “I want tips from real people like locals and other similar users that tell me about interesting places, good deals, and the culture and history of the location”
* “I want a map that tells me where I am and how to get to interesting locations that have been recommended by other real users or locals

## Story board ##
![](https://github.com/deco3500-2018/Preservation/blob/master/Storybord%402x.png)

## Task Flow ##
* Step 1. User opens the app
*  Step 2  User can selects one of locations to continue.
*  Step 3  The descriptions of selected location will be displayed on screen. If AR is available for this location, user can see a small camera icon.
*  Step 4 (option 1) go to comment section by tapping the “comment” button.
     (option 2) Tapping camera icon to start the AR narrative. User also can comment on screen.
* Step 5 User can share this location to friends.

**Task flow of map**
*  Step 1 User can tap the menu icon which can be found at the top-right of screen.
*  Step 2 User taps the “Map” button (we have stored popular locations AR files in the system. The marked places support AR narrative.). User’s location will be synchronized on screen.
*  Step 3 User select which location they want to visit to plan the route 
* Alternative step 4 User can tap the “Camera” button to start the AR experience



