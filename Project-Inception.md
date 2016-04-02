_<p align="right">Due Feb 22, 2016</p>_
#Vision Statement
##Executive Summary:
When people see news, they want to understand how voters react. Our product will show current polling data in conjunction with keywords from news headlines. Polling information will be displayed on an electoral map. Users will be able to select different candidates as well as different polling sites. Below the map, the users will be given keywords from the news and links to the articles. Lastly, there will be options to select different dates so they can track each candidate’s progress.
##Problem/Solution:
Currently there is no good way to track how news articles and political candidates’ standings are directly related. Our product will provide a solution to this by directly correlating polling data and news headlines.
Elevator Summary: Understanding current events’ role in the political process is difficult and often time consuming. Our product will provide users a clear view of the correlation between news headlines and each political candidates’ standings. 
##Business Case:
Currently, competitors don’t offer the same functionality as our product will have. Below are our two closest competitors.
- RealClearPolitics (http://www.realclearpolitics.com/epolls/latest_polls/) offers polling information on a map, similar to what we want. However, there is no clear indication to the user how the polls are shaped by current events.
- 270towin (http://www.270towin.com/) also offers an electoral map with polling information as well as several news headlines. This site, however, does not provide clear polling sources and only has information for each party instead of each candidate. The news on this site is not current or very well summarized. 

##Project Stakeholders: 
- Garrett Chang, Steven Fiacco, Darren Lin, Anders Maraviglia (Developers): We are the developers of this product. We are juniors attending Rensselaer Polytechnic Institute all majoring in Computer Science with an interest in the US political system.
- John Sturman (Team Instructor): John Sturman is the instructor for the course which we are making the product for. He is interested in making sure the product satisfies the course requirements and our goals. 

##Major Features:
- Interactive US map showing poll data
- Ability to select different candidates’ polling information
- Ability to select different polling sites
- Ability to select different dates (changes the map and the news to the selected dates)
- Parse news headlines for keywords related to politics
- Provide news links

##Major Risks:
- Potentially not being able to concisely link news headlines to poll data
- Not properly scraping news sites for headlines
- Lack of experience developing UI
- Lack of experience creating interactive visualizations (map)
- Potential NLTK (NLP toolkit) issues with Python

#User Scenarios
###Ted
Ted is a 20 year old man from Hackensack, 6 New Jersey who dropped out of Lehigh University due to monetary issues and a low GPA. Ted is an avid bowler and is currently working in the bowling alley he has been playing in for years. During his time in college he partied hard, got into reddit, and got a lot of exposure to Bernie Sanders through his liberal friends. Despite his friends, however, he has a quiet fascination with Donald Trump.

Ted’s friend links him our site, trying to show him how their state responded to Sanders’ recent comments regarding gun control. He clicks the URL and sees a map of the United States of America showing current poll data on Sanders vs Trump. From the map he concludes that Trump is currently leading nationally (from a bar above the map showing the percentage of voters) and is ahead in his state, which is red and has a number in the middle of it indicating trump leading 10 points. He then just selects Bernie Sanders in a box to the right of the map which unselects the Sanders vs Trump box, and the map changes to show Bernie’s gains and losses in the polls for the past week. He finds New Jersey and sees “- 5%” in it. He looks below the map and sees and series of headlines which lets him get a good idea on how and why his state reacted poorly to Sanders’ comments on gun control.

###Mike
Mike is a 21 year old man from Chugwater, Wyoming who attends school at the University of Maryland studying civil engineering, he  likes video games, energy drinks, and loves grunge music. He is a redditor,  but does not have a facebook because he has privacy concerns with it. He is not very political, but likes to stay informed during presidential elections. 

Mike sees a reddit post about our site and decides to check it out to see whos ahead in the polls. The first thing he sees is a map of the US displaying polls showing Sanders vs Trump.  He then starts clicking the boxes to the right of the map at random to see how it changes the poll numbers. The map now shows that Donald Trump is doing better by several percentage points in several key states. This is indicated by states being bright red with white numbers in them showing how far ahead trump is. To find out why this is, he glances at the headlines underneath the map describing several remarks Trump made in the past week on building a wall between the US and Mexico. After seeing all this he grows concerned with how well Trump is doing, and upvotes the reddit post he found the link on. Before he leaves, Mike bookmarks the site so he can see how the US will respond to the next political event.

#Project Schedule
###Iteration 1 | March 7th, 2016 - March 14th, 2016:
- Garrett/Steven:
- Have a basic map done in d3.
- Anders/Garrett: 
    - Parse some of the news sites.
- Darren
    - Start on control/design of site

###Iteration 2 | March 14th, 2016 - March 21st, 2016:
- Garrett/Steven:
    - Add tooltips to map
- Anders/Garrett:
    - Finish parsing all of the news sites.
    - Start parsing polling site.
- Darren:
    - Start the web UI framework

###Iteration 3 | March 21st,2016 - March 28th, 2016:
- Garrett/Steven:
    - Start displaying data in map
- Anders/Garrett:
    - Finish parsing polling site
- Darren:
    - Continue web UI framework	

###Iteration 4 | March 28th, 2016 - April 4th, 2016:
- Garrett/Steven:
    - Start making data on map change (pressing buttons change the map’s data)
- Anders:
    - Analyze headlines from news sites to get keywords
- Darren:
    - Finish web UI framework

###Iteration 5 | April 4th, 2016 - April 11th, 2016:
- Garrett/Steven:
    - Finish map/any extra functionality of the map
- Anders:
    - Link keywords to headlines
- Darren:
    - Add headlines/keywords to the website
	
###Iteration 6 | April 11th, 2016 - April 18th, 2016:
- Everyone:
    - Finish anything that was not finished
    - Add extra features (TBD)

###Iteration 7 | April 18th, 2016 - April 28th, 2016:
- Everyone:
    - Testing
    - Test cases
    - Bug fixing


#Contribution
###Garrett:
- Project Schedule/Progress Report/Contribution

###Steven:
- Vision Statement

###Darren:
- Vision Statement

###Anders:
- User Scenarios/Personas

###General:
- Everyone had input/some involvement in everything, but each individual focused on his listed items.


#Progress Report
##Accomplishments:                                                  
- Backend language selected (Python)
- Frontend language selected (JavaScript)
- Visualization tool selected (d3)
- Inception finished
- Vision Statement
- User Scenario
- Project Schedule
- Contribution
- Github repository created (https://github.com/sirmarcis/Trump-Stats-Mapper)
- News sites and polling site selected (List in repository)
- Python coding standard selected (https://www.python.org/dev/peps/pep-0008/)
- NLP toolkit selected (NLTK)

##Risks:
- Scraping some news sites may be difficult
- Displaying multiple candidates may be cluttering

##Plans:
- Select JavaScript coding standard
- Elaborations
- Following Project Schedule to finish product on time