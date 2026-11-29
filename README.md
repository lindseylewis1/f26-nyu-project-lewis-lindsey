### Week 11 — Nov 29

**Main user story:** As a ___, I want ___ so that ___.
**Live page:** https://lindseylewis1.github.io/f26-nyu-project-lewis-lindsey/

**Punch list results**
- Must-ship items finished: Filter list is now corrected
- Items I cut, and why: I decided not to cut, but rename the action html into an Explore Schools page to allow users to filtr and search schools

**What my user test showed:** What did your tester struggle with, and what did you change because of it? My tester struggles with the navigation menu. I cut the Admissions page since it didn't lead anywhere and rename the schools page to Explore Schools
**What changed since my Week 4 mockup, and why (if anything):** The filters and feature page changed a but because I really enjoy how the filters display the schools rather than just being a full filter page without seeing any results.
**The hardest problem this semester, and how I solved it:** One of the hardest problems for me was actually the css and getting everything into the right place. It took practice to be able to identify where things were, what container they were in, and why the layout wasn't working the way I wanted it to.
**What I'd build next if I had more time:** I would build out a more robust admissions page. The goal of the design was to allow student sto learn more about the admission requirements of each school. But right now, this is very much an information gathering site. Not one to plan for admissions.
**AI use:** I used AI to assist in identofying errors with my CSS, javascript, and HTML to fix my filters page and ourvall layout of my feature page. All design choices were my own.
### Week 11 — In-Class Assignment
PUNCH LIST

MUST SHIP (aim for 3–5 items; note where each came from: story audit or user test)
-connect the index page to the home button
-Fix the Master's filter 
-write descriptions for all school tiles
-Add a "Add to filters" button

NICE TO HAVE
-make the search engine bigger
-

CUT (item, then why)
-not vut, but redo the feature 2 page. I want to connect the SPS Learn More button to the school profile page to make it a seamless experience
-

USER TEST NOTES (filled in by the maker)
Maker: Lindsey
Tester: Yunqi

Who the user is (one sentence): A prospective NYU graduate student 

Task 1 (full main story): A prospective NYU graduate student wants to narrow down the list of available NYU graduate programs 
  Completed?  Yes 
  Where they hesitated or got stuck: Were not sure how the website worked or where to go at first
  What they said they expected: They thought it was an advising website

Task 2: Use the search engine to search for a school
  Completed?  Yes
  Where they hesitated or got stuck: Were unable to find the search bar at first
  What they said they expected: Thought the search would be larger

Task 3 (optional): Click the school tile to learn more about the school
  Completed?  Yes 
  Where they hesitated or got stuck: Did not get stuck, the buttons were the first thing they clicked
  What they said they expected: The buttons and tiles worked as expected

Tester's one-line takeaway (ask them at the end):
"The one thing I'd fix first is...making the search engine bigger and specify that this is for Graduate programs

USER STORY AUDIT

MAIN STORY: A prospective NYU graduate student wants to narrow down the list of available NYU graduate programs 

Criterion 1: Users can free type the program or school into a search engine 
  Status ✅ 
  Notes:

Criterion 2: Users can select one or multiple filters within the search engine 
  Status ✅ 
  Notes: Available on a different page outside of the index

Criterion 3: Users can unselect or edit their search 
  Status ✅
  Notes: Users can do this for all pages



### Week 10 — [November 22]

**Event Plan**
- **User story:** As a student, I want to search NYU schools so that I can find the school I want to see.
- **The event: I will be adding a search bar in the index page to help users find their corrcect program
- **State:** The page will start with a full school display and then as users search, it will only display the school associated with the keywords that are input into the search bar. The schools will reappear as the search bar input is cleared
- **My function:** The function answers what school is associated with specific searchable inputs. 
This allos the user to only see the schools they need to see.
**What changed:**
**Why redraw on every event:** Instead of changing the HTML elements on my index page, the render updated the school display and the render rebuilds the school gallery accordingly. This way the HTML is not having to be rebuilt each time.
**What was hard, and what I tried:** It was hard determining where to put the search bar that would be easier for a user and also in a place where the HTML and javascript are not already busy. When trying to add to the Action page, I was worried it would affect the filter javascript already built. To make it easier and since my school array already has the data built, I wanted to build the render function on the index page for a clean code.
**What happened when I tried to break it:** I tried to break it by removing a word in the schools array and it did indeed break the render function when the keyword I typed was no longer in the schools data array. Breaking my code always makes me nervous so I chose this very low-stakes break to test. 
**What I learned or changed my mind about:** I've started changing my mind about my action.html. Right now, it essentially functions as another homepage because it's diplaying the same schools. However, I thought the search bar belonged on the index page. But now I'm changing my mind on my entire wireframe set up.
**Question for Joey:** How can I make my Feature 2 page better? Right now the layout overall is not the best, but I want tomake it more of a page description. Also, do you have any suggestions for what to turn my action.html page into? I like the functionality behind it, but I'm not sure it makes sense withi the entire wireframe.
**Next week's goal:** To make my Feature 2 html look better
**AI use:**
I used AI as a learning and troubleshooting tool to help implement a search bar within my NYU school gallery Index page using JavaScript. AI helped me understand how to structure the search functionality, develop a reusable render function, and connect the search handler to the existing school data. The overall design and functional decisions were my own.

### Week 9 — November 15

**Render Plan**
- **User story:** As a student, I want to filter my schools so that I can narrow schools with specific features
- **State:  The page remembers the filters selected and display of the school tiles
- **What changes it:** The clicking of each filter changes the state
- **What render() draws:** I am using the schools array from my school javascript file. The render draws from the additional elements I added to the schools array to render the specific schools selected
- **The if inside the loop:** If school contains the specific labels I added EX: Housing, DeliveryMode, and Degree Level, then display the current school card
- **What else render() works out:** The render also displays the count of the total schools that fit the specific function selected.

**What changed:**
**Patching vs. rendering:** In 2–3 sentences, what was different about your interaction before and after this week?
My filters and my entire Action page are differently displayed because I realized I can't have filters without showing the user what is being filtered. I needed to include my school array.
**What was hard, and what I tried:**
I was hard to figure out how to add onto my current javascript files. I kept thinking I needed to add more js files for every html page. Luckily, I found I could add additional variables and labels to my current school arrays and display it on different pages of my html rather than creating a new array for every fucntion or rendering I wanted.
**What happened when I tried to break it:**
It broke and I got nervous that it broke all around. My console messages were helpful
**What I learned or changed my mind about:**
I changed my mind about the displa of my action page, and edited my figma wireframes
**Question for Joey:**
How can I connect all of my pages? Right now, my menu and navigation doesn't fully connect to my other HTML pages, and I'd like to understand how to do that.
**Next week's goal:**
Next week, I'd like to work on the functionality of the menu navigation where I can hover over a menu line and click. Then I'd like it to take me to the correct page.
**AI use:**
I used AI to help troubleshoot my school array javascript and Action page HTML page. I worked on resolving JavaScript file-path errors, displaying school information dynamically, and improving the filtering function. I also troulbeshooted the filter counter so it accurately reflects the number of currently selected filters rather than counting every click. AI provided coding suggestions, explanations, and debugging support, while I implemented and tested the changes in my project. All final decisions and design choices were my own.

## Weekly Update - [November 8]
**Latest mockups:** https://www.figma.com/design/fkIpAgOvPY9w1rEAX0vdWr/Lindsey_Assignment4_Mockups?node-id=0-1&m=dev&t=hF3Vm1bwZubo0orF-1

**Live site:** https://github.com/lindseylewis1/f26-nyu-project-lewis-lindsey

**State Plan**
- **User story:** As a student I want _to see my total filters so that I know how many filters were selected.

- **What does the page remember?**
How many times an item in the filter-list was clicked

- **What does it start at?**
It starts at 0

- **What changes it?**
When auser clicks on an item int he filter list

- **What does the user see?**
They see a total count of filters clicked

- **What does the `if/else` decide?**
I actually need some assistance with this. Since it's a filter count, thre's not a specific number of action items needed. I'd love your assistance on how to incorporate an if/else into the filters. I knwo you mentioned filters are the hardest to do.

**What changed:**
The total count of filters

**What was hard, and what I tried:**
At first I did a count of the actual "Apply Filters" button. When I originally set this up, it worked and the console showed a count of how many times the "Apply Filters" button was clicked. I also had it set to click only 6 times since there were 6 filters. But then I realized that did not help the user because the user would be clicking the actual filter items themselves. I know you mentioned filters are a harder task. I was hoping to get your assistance because I was able to get a count of when items are clicked, but I couldn't figure out how to "un-count" if a user un-clicked a filter.

**What happened when I tried to break it:**
I was able to see the break in the console. However, when I hade it harder on myself and added the level of count per filter item, it was easier to break.

**What I learned or changed my mind about:**
Similar to what is stated above, I changed my ind of having the Apply Filters button being counted and decided to have the filter-list counted instead. I found the overall concepts similar and still used the formatting we practived in class.

I also took your feedback from last week and made a media query for my naviation menu to stack ontop of the main content when brought to a 768px setting. 

**Question for Joey:**
How can I decrease the count when a user un-clicks a filter item? 

**Next week's goal:**
To figure out my filter list and make it dynaic where it keeps count of what is clicked and un-clicked

**AI use:**
I used ChatGPT to assist me in figuring out how to count the filter-list items rather than the "Apply Filters" button. I used it to catch errors that I found in my current code. It also advised use of a separate JS file when I was encountering issues using my script.js file.

## Weeky Update - [November 1]

**Added**
-Media Query for Feature_2 HTML page 
-Corrected grid structure and added a new Javascript display for Feature_2
-Deviated my media query at 769px because that is what ChatGPT said is the best for a mobile vs desktop break. 

**Challenges**
-Had a hard time setting up layout to mobile and then desktop since my original build has been mostly desktop
-Having a hard time adding buttons to the Feature_2 page, and may edit my mockup to remove the buttons

**Figma Mockups**
https://www.figma.com/design/fkIpAgOvPY9w1rEAX0vdWr/Lindsey_Assignment4_Mockups?t=344bZeTMpXwgxmw8-0



## Structure Audit — [October 26]

**Fixed today:**
- Closed Feature, Feature2, and Action pages with appropriate closing html
- Edited fonts and colors according to my style tile

**Still missing (building before the layout assignment):**
- [Yellow buttons in Feature 2 ] 
- [Image in Feature 1 ] 

**One thing I couldn't figure out:**
I'm having trouble figuring out Feature_2 where it displayes another set of schools. I added additional Javascript, however I'm having troulbe displaying it on my Feature_2 HTML


## Assignment 6 Comments:
Data: My data being displayed is NYU school data. I'm choosing to display the school formal name, the description is the actual school the name represents, an image of the school logo, and a link to the school page.

Challenges: One of the major challenges I faced was images. I created an images file and uploaded each school logo and a JPG or PNG. The issue I faced was coding the pathway to the image correctly within javascript. I found that I accidentally created an image file within the image file which meant my pathway to attach each photo required more wording. 

Wireframe Changes: Currently, my wireframes are changing slightly, however I have not made official changes in Figma because I want to wait for class to fully ensure I'm proceeding correctly.  


Week 7 Assignment:
Fixes needing done after class: Image in Feature_1, add yellow buttons to Feature_2, edit Action page on wireframes and add a back button to return to previous page.

