_<p align="right">Due Mar 10, 2016</p>_
#Domain Model: 
![](http://i.imgur.com/ZB0XNCe.png)

#Supplemental Specifications:
_Priority: 1 to 5, with 1 being most prioritized, to 5 being least._

##1. Functionality
###1.1 Capability
- Menu that allows individual candidates to be selected and have their poll data displayed on the electoral map. _(1)_  
    - Each candidate check box will be a unique color to identify them on the map. _(3)_
    - User cannot input invalid candidate selections _(2)_
- Dynamic electoral map of the US _(1)_
    - Map will display all 50 States. _(1)_
    - Each state displays the poll number for every selected candidate for that week. _(1)_
    - Each state will be a color that corresponds to the leading selected candidate. _(1)_
    - When the mouse hovers over a state, a popup of that state's polling data is displayed. _(3)_
    - User can zoom into the map to get a better resolution on specific parts of the map _(3)_
- Above the Map will be a percentage bar, roughly the width of the map _(2)_
    - The bar will be filled in with each candidate's color depending on how well they’re polling overall. If Trump is at 40%, Cruz is at 30% and Rubio is at 30% then the bar should be colored 40% with Trumps color and so on. _(2)_
    - Selected candidates or candidates are displayed below the percentage bar _(2)_
- Below the map will be articles related to that week _(1)_
    - Links to these articles will be presented as a vertical list of their headlines. _(2)_
    - Limit on number of articles at any one point _(3)_
    - Users can scroll down the list to see more article titles _(4)_ 
    - Click on an article to be redirected to the article. _(3)_
- To the right of the map the user will be given a vertical list of keywords from that week’s news cycle. _(3)_
    - User can select a keyword to modify the article ordering so articles pertaining to the keyword are shown at the top _(5)_
- Calendar that allows the date of the data to change _(2)_
    - The map, headlines, percentage bar and keywords will change to selected week containing the date _(2)_
    - Create error for invalid date _(3)_
- Reset button that returns website to default website (default date and candidate) _(3)_

###1.2 Reusability 
- Should work for any presidential election, not just this election specifically. _(3)_
- Don’t hardcode candidates. _(2)_

###1.3 Security 
- Making changes to the web page requires a password to be entered. _(5)_

##2. Usability
- Candidate colors will be easy to differentiate. _(2)_
- Check boxes will be large so selection is easy. _(2)_
- Scrolling through article titles will be possible without a mouse scroll wheel. _(3)_
- Borders of the states will be clearly defined. _(4)_
- Number of article titles displayed at any one time isn’t too large; no more than 10. _(4)_

##3. Reliability
- Map is always showing the candidates selected, no matter how many previous selections took place. _(2)_
- Map is always displaying the current week when you load the page. _(1)_
- All features are always displaying data for that week. _(1)_

##4. Performance
- Map changes within a second of selecting a new candidate. _(2)_
- Page loads within a second upon arrival. _(2)_

##5. Supportability
- Features work as expected for both chrome (2) and firefox (1). 

#Deployment Diagram:
![](http://i.imgur.com/EFPAFIJ.png)

#Use Cases:
| Use Case | ChangeCandidate |
| --- | --- |
| Identifier | UC1 |
| Description | The ChangeCandidate use case models a User changing from one candidate to another candidate or candidates |
| Actors | User |
| Preconditions | A candidate or pair of candidates, and time frame are selected |
| Flow of Events | <ol><li>The use case starts when a User selects a candidate or multiple candidate <ol><li> If an invalid selection of candidates (multiple candidates of one party and at one  candidate of the other): The system displays a popup error message and User is returned to precondition</li></ol></li> <li>The system changes the map to show the newly selected candidate or candidates</li> <li>The system changes the headlines and links for the candidate/candidates</li> <li>The system changes the percentage bar and display of candidates above the map</li></ol> |
| Postconditions | The map, the headlines and the percentage bar adjusts their data to show the newly selected candidate/candidates |

| Use Case | ChangeTime |
| --- | --- |
| Identifier | UC2 |
| Description | The ChangeTime use case models a User changing the week of displayed data |
| Actors | User |
| Preconditions | A candidate or pair of candidates, and time frame are selected |
| Flow of Events | <ol><li>The use case starts when a User selects the date below the map</li> <li>The system shows a calendar</li> </li>The User selects a date on the calendar</li> <li>The system updates the map, headlines, and percentage bar for the newly selected date</li></ol> |
| Postconditions | The map and headlines change their data for the newly selected date (week that date is on) |


| Use Case | StatePopOut |
| --- | --- |
| Identifier | UC3 |
| Description | The StatePopOut use case models a User hovering over a state to get more information about a candidate or candidates in that state |
| Actors | User |
| Preconditions | A candidate or pair of candidates, and time frame are selected |
| Flow of Events | <ol><li>The use case starts when a User hovers over a state on map</li> <li>The system shows a pop out</li> <li>The User clicks outside the pop out</li> </li>The system removes the pop out</li></ol> |
| Postconditions | The system goes back to the precondition |

| Use Case | FilterHeadLines |
| --- | --- |
| Identifier | UC4 |
| Description | The FilterHeadLines use case models a User filtering through the headlines using the keywords |
| Actors | User |
| Preconditions | A candidate or pair of candidates, and time frame are selected |
| Flow of Events | <ol><li>The use case starts when a User selects a keyword</li> <li>The system updates the list of headlines</li> <li>The User selects a headline</li> <li>The system redirects to the original article</li></ol> |
| Postconditions | The user gets redirected to the article on the news site of the selected headline |



#Work Breakdown Structure:
- Elaboration deliverables (see this document)
- Stakeholder product review #1
    - Release first demo
    - Display sequence diagrams
    - Display static class diagrams
    - Provide CRC cards
    - Propose Design Approach
    - Produce the contribution summary and status report
- Stakeholder product review #2
    - Demonstrate a working beta release
    - Submit source code
    - Provide testing documents
    - Perform a code review
    - Produce updated contribution summaries and status report
- Transition
    - Have the final release ready
    - Display the final testing results
    - Produce updated contribution summaries and status report
- UI Interface
    - Create check box group for candidates (changing candidates changes who is displayed on the map)
        - Displayed data changes to show newly selected candidate/candidates
        - Output an error for an invalid selection of candidates
        - Set default candidate to Trump
    - Create date selector (changing dates changes the period of time the data come from)
        - Implement date selector functionality to affect headlines and polling data
        - Make interface into a calendar
        - Set default date to current date
        - Create case for invalid date
            - Display “Invalid date range!” or similar error message when selecting out-of-bound dates
- Link interface code with map & headlines (see below for details on map and headlines)
- Filter news source
    - Create textbox to allow filtering for headlines and keywords
    - Implement filtering to headline data by text in textbox
- Create reset button
    - Implement functionality to return date to current date and candidate to Trump (see above)
- Domain
    - Buy a domain
    - Set up and configure domain
- Database
    - Set up and configure database
    - Update database through usage of website (first time parsing through websites will automatically add data to database)
- Map
    - Layout of states
        - Define size of map (including Alaska & Hawaii)
        - Use outline of US map as base
    - Display polling data
        - Define lettering format for displaying poll data
    - Create tooltips when hover over states
        - Display candidates’ names and pictures
        - Display poll data for state in tooltips
    - Animate states’ color changing functionality (when selecting different candidates and/or dates)
    - Add map zooming functionality
- Headlines
    - Retrieve headlines if data does not exist in database
    - Store headlines to database for new data (no need to retrieve headlines every time)
    - Create link to article (and show source)
        - Link headline directly to article source
    - Parse out headlines based on filter textbox (see above)
-Polls
    - Parse poll data
    - Store poll data to database for new data (no need to parse polls every time)
    - Retrieve data from database if data exists
-Keywords
    - Parse headline data to create keywords if data does not exist in database
    - Store keywords to database for new data (no need to parse keywords every time)
    - Display keywords in its section (see layout sample)
    - Remove small and unimportant words like “a,” “the,” and “and”


#Updated Schedule:
###Iteration 1 | March 7th, 2016 - March 14th, 2016:
- Garrett/Steven:
    - Define size of map (including Alaska & Hawaii)
    - Start creation of map
- Anders/Garrett: 
    - Parse poll data from (http://www.realclearpolitics.com/epolls/latest_polls/)
    - Parse some of the news sites (http://www.bbc.com/  |  http://www.foxnews.com/ | http://www.cnn.com/ )
- Darren:
    - Create a HTML page with CSS for us to build on. With a place for all the components.
    - Get code for a generic python backend

###Iteration 2 | March 14th, 2016 - March 21st, 2016:
- Garrett/Steven:
    - Finish blank map
    - Create tooltips when hover over states
- Anders/Garrett:
    - Finish parsing all of the news sites. ( http://www.nbcnews.com/ | http://www.reuters.com/news | http://www.rt.com/news | http://www.bloomberg.com/bw/authors/3344-bloomberg-news )
- Darren:
    - Create UI elements for articles/keywords/candidate selection box with place values
    - Create database

###Iteration 3 | March 21st,2016 - March 28th, 2016:
- Garrett/Steven:
    - Display polling data on map
    - Create animate for states changing color
- Anders/Garrett:
    - Analyze headlines from news sites to get keywords
    - Store news headlines and keywords in database
    - Store polling data on database
- Darren:
    - Buy, setup, and configure a domain
    - Add functional calendar for time selection

###Iteration 4 | March 28th, 2016 - April 4th, 2016:
- Garrett/Steven:
    - Start making data on map change (pressing buttons change the map’s data)
    - Create button group for candidates
- Darren/Anders:
    - Add headlines/keywords to the website (including original links to articles)

###Stakeholder Review #1 | April 7th, 2016:
- Steven/Garrett: 
    - Display sequence diagrams
    - Display static class diagrams	
    - Contribution summary and status report
- Anders:
    - CRC cards
- Darren:
    - Design Approach

###Iteration 5 | April 4th, 2016 - April 11th, 2016:
- Garrett/Steven:
    - Finish map/any extra functionality of the map
    - Add zoom functionality
    - Add overall percentage bar
- Anders:
    - Link keywords to headlines
- Darren:
    - Set default values (Trump and current date)
    - Create reset button
###Iteration 6 | April 11th, 2016 - April 18th, 2016:
- Everyone:
    - Refine keywords
    - Create filter for news sources
    - Add all error checking (time, candidates, etc.)

###Stakeholder Review #2 | April 28th, 2016:
- Everyone:
    - Perform a code review
- Steven/Garrett: 
    - Provide testing documents
- Anders/Darren:
    - Contribution summaries and status report

###Iteration 7 | April 18th, 2016 - April 28th, 2016:
- Everyone:
    - Testing
    - Test cases
    - Bug fixing


#Contribution Summary:
###Garrett Chang:
- Use Cases
- Contribution Summary
- Status Report

###Darren Lin:
- Work Breakdown Structure

###Steven Fiacco:
- Supplemental Specifications
- Prototype of web page
- Updated Schedule
- Domain Diagram 

###Anders Maraviglia:
- Supplemental Specifications
- Updated Schedule
- Deployment Diagram

###Everyone:
- Helped work/had input on everything

#Status Report:
##Accomplishments:
- Finished the Elaboration
- Started scraping some of the news/polling sites

##Risks:
- Not everyone is comfortable with NLP

##Plans:
- Follow the Updated Schedule to complete a working outline for Stakeholder Review #1
- Basic demo

---
![](http://i.imgur.com/4k7ClnF.png)
_Prototype of the web page that Steven created_