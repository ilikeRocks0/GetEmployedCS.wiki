# Meeting Jan 16:
### Step 0: (introduction)

Assign roles and responsibilities:
- Meeting minutes taker
- database manager
- Logic layer
- Front end head
- Report writer

Prefences:
- set codings standards
- set programming languages for each layer

Meeting 2026-01-07
4pm-5pm

<br>

#### **Assign roles and responsibilities**
**Based on each persons experience and interest the following was chosen for there positions:**
- Meeting minutes taker (Marco)
- database manager (Ty)
- Logic layer (Karin, Luke, Daniel)
- Front end head (Christian, Marco)
- Report writer (Luke, Ty)

There was no resistence.

<br>

#### **Prefences (Programming rules)**
**The following programming rules were accepted by the team:**
- Capital function names
- brackets are on there own lines
- variable names are camelCase

Christian brought up the idea of Linter:
- cannot commit badly formated PRs

Christian and Karin brought up idea for Prettier
- can save on trigger to our desired format
- Christain: there may be indentation rules that may causeissues
- Marco: Prettier messes up git diffs

Christian brought up seperation of front and backend:
- keep items seperate so you dont need to rebuild everything
- Karin: Requirements does not specify
- Marco: Github has subRepos prebuilt that needs to be looked into

Karin brought up timing of sprint
- Focus on planning for sprint 1
- Focus on coding for sprint 2,3
- Focus on refactoring sprint 4

<br>

#### **Prefences (Programming Languages)**
**Marco and Christian choose React for front end:**

**The team struggles picking a language for the Logic Layer:**
- Karin: JS or Python
- Daniel: JS or Python
- Christian: C#
- Luke: C# or Python
- Karin: leans towards C#

**Back end was not chosen:**

Karin brought up layer testing req:
- backend is required 
- front end is optional

Karin brought up unit test req:
- 10 unit tests per feature
- 10 added gradually

Christian brought up Redux:
- front end state management
- Marco does not know redux

<br>

#### Goals Generated:
1. Should use Linter and Prettier?
3. Decide Logic layer language and Back end logic
2. Ask permission to seperate back end and front end?
    * Look into git subrepos

<br>

#### Agenda for next meeting:
1. think about project idea.
1. place schedule for meet time in lettuce meat.
1. think of project name.


# Meeting Jan 11:
### Step 1: Project Ideas!
Figure out project Idea
Figure out Team name
Finialize Language

#### **Finalize a Project Ideas**
There was many projects to choose from:
1. Food Finder/Review app
2. Inventory Tracker
3. Mini Market place
4. Tinder
5. CS Employment site
6. Gambling 
Team settled on CS Employment site. For voting we are able to pick any amount of options.

#### **Finalize a Project Name**
Initially we started with
1. WIP
2. Natural Intelligence
But since we just finialized our project idea the team wanted a stronger name. We held a break for 10 mins and came back with these names.
3. English majors 
4. Make Aurora Great Again 
5. Job Seekers
6. CS jobos
7. Empluzz 
8. Marco & Friends
9. Mar & Co.
10. TBE 
11. To Be Employed is good🇱 
Mar & Co. Ended up winning the Naming competition. Even though it had nothing to do with our project it was really funny.

#### **Finalize Languages for Backend and Database**
Initially, team was hesistent to pick a language for the backend, but after listing c#, python and javascript, C# was the clear winner. Ty also chose to use MySql for the database

#### Goals Generated:
1. IMPORTANT: place feature ideas in project ideas
1. front-end team should plan out the design layout
2. Database team should think about how to organize the data 
3. back-end team should think about how to  scrape data from the websites
4. Start looking into github actions
5. complete git branch tutorial if not done already

#### Agenda for next meeting:
1. Rank Feature ideas that are in project ideas

# Meeting Jan 13:
### Step 2: Feature Ideas!
Figure out some features
Pick out user stories

#### **Figure out some features**
Before the meeting started we only had two of features: A Searchable list of jobs and reviews for the company. Even after the meeting started the team struggled to find a direction for the project that will give us easy feature ideas. Karin wanted to go in a more data focused way that showed job analytics, Christain wanted to focus on the "tinder" functionality of finding jobs, and Marco wanted to go in a more career development direction based on research. There was also some discussion by implementing a chat functionality by Luke where recruiters can find developers.

In the end this is the list of features we came up with:
1. Application management (Easy) -- 
Saving posts, marking them applied, add personal notes
Required: Fake data, and struct that stores extra info

2. Generic word detection: (Easy) --
detects weak words in a sentence
Required: data full of generic words, just scans a list with a list

3. Company reviews: (Easy)
keep company reviews (need to find data online)
Required: can start with stub data but this is pretty detached from all other functionality

4. Search jobs: (Medium) --
find jobs based on filters, job title, location
intern and searching
Required: need to know what data we are working with, need to already start scraping

5. Sentence power quiz: (Medium) --
given two sentences: "I created a RPG game over the summer" vs "I developed an RPG game in Unreal engine that has 25 concurrent players"
and you have to choose the stronger sentence
Required: need a lot of data, we can prob get chatgpt to create it

6. Action Sentence designer: (Medium) --
Input (skill, context, outcome) Template:{action word} {context} using {skill} {action word} {outcome}
Example: “Developed a new web application in React-based, improving page load time by 30% through component optimization.”
Action word list in the harvard link I sent earlier
Required: compile a list of advanced words shouldnt be too difficult

7. Data app job game: (Hard) --
Instead of scrolling normally through jobs, swipe them instead!
makes the job search more exciting
Required: Takes a lot of front end work to make a cute little game, but its just a list under the hood (some statemanagement too)

8. Subscribe to new postings: (Hard)
can subscribe if postings you want appear (specific job)
get emailed them
Required: much more consideration involved with design 

#### **Figure out some user stories**
We never got time to do this in the meeting. This was assigned for the next meeting.

#### Goals Generated:
1. IMPORTANT: Think about more features and user stories.
1. front-end team should plan out the design layout
2. Database team should think about how to organize the data 
3. back-end team should think about how to scrape data from the websites
4. Start looking into github actions
5. complete git branch tutorial if not done already

#### Agenda for next meeting:
1. Figure out some user stories so we can start coding.