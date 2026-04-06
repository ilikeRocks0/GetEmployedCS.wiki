# Meeting Jan 6:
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

# Meeting Jan 18:
### Step 3: User Stories!
Discuss user stories
Create Vision Statement and summary

#### **Finish User stories**
The team spent time creating user stories for the features that were defined last meeting. Some additional modifications where also done to the feature list. The cover letter and resume improvement features were merged under one category, and a new feature Job search category was created. The following is the feature list with the coorisponding user stories:

Application management
- As a job seeker, I want to be able to save the jobs I’m considering applying for so that I can prepare my application another time.
- As a new grad applying to jobs I want to be able to save listings that I like so that I can apply to them later.
- As a job seeker I would like to see the number of openings I have saved/applied for

Resume and Cover Letter Improvement
- As a person who wants to increase there vocabulary I want to use different words to stand out from other cover letters.
- As a person who is bad at writing I want to how to structure my sentence better so that I can get more interviews.
- As an applicant who is struggling to get interviews, I want to learn how to send stronger applications so that I can get a job offer.

Search jobs
- As a Front-end developer I want to be given a list of jobs that are solely front-end so that I don't have to waste time searching for them.
- As a student studying for a degree in technology, I want to find internships so that I can get work experience before I graduate from my program.
- As a developer with lots of experience with React, I want to find jobs that require React experience so that I can speed up my search for jobs with qualifications I can fulfill.
- As a developer who wants a job but cannot afford to move away from my current city, I want to find suitable jobs within my city or that are remote so that I can be employed while still staying where I currently live.
- As a programer applying to jobs I want to be able to find jobs that are applicable to my skills.

Data app job game
- As an unemployed bum I spend a lot of time doomscrolling and I want to use this skill to help me find a job.

Add Job
- As a potential employer i'd like to be able to submit applications to jobs my company is offering
- As an employed developer who checks job boards and similar sites for jobs to potentially pivot to, I want to share the jobs I find with job seekers easily so that they are aware of available opportunities.

Subscribe to new postings
- As a busy person who is looking for a job I want to be able to get notified when a job im qualified for appears so that I can apply

Job Search Community (new!)
- as a job seeker, i'd like to see who has viewed my profile to see who has interest in my skills
- As a competitive student I would like to see who has applied to postings.
- As a job seeker, I want to be able to set up a profile for others to view what my job experience is
- As an employer, I want to be able to view the profiles of potential employees and gauge their skill for my jobs
- As a co-op student I would like to be recommended jobs that match/don't match my skills from past experience
- As a person who cares about company culture, I want to learn about other's experiences with a company so I can decide whether to apply to their postings

#### **Vision statement and summary**
Ty and Luke were assigned to do the summary and vision statement. Their work is listed below.

#### Vision Statement
We aim to elevate emerging junior developers and recent grads to help them find work that works for them.

In a time where doubt and uncertainty are common when it comes to finding jobs, we offer support to young talent trying to break into the technology industry. Our service helps junior developers find positions by providing multiple resources to create one source of help in many important aspects of the industry.
Whether it's improving professional skills like cover letter writing, matching openings to developer qualities or building a community of support, we prioritize the relevant areas that increase success.

By providing the tools to make job finding easier and applications more likely to be accepted, we make finding a job of user interest more likely, and help employers find better candidates.
To us, success would look like wide use of our services with quantifiable improvements in application acceptances, community and employer engagement.

#### Project Summary
Our product aims to provide computer science job seekers with an extensive platform that makes the job hunt easy, and even fun. The CS GetEmployed website lets users search for jobs, manage and organize their applications, get notified about new relevant job postings, showcase their prior work experience to potential employers, and leave comments on job postings or reviews for companies. CS GetEmployed also provides various tools for users to improve their writing skills in order to enhance their resumes and cover letters.

Users of CS GetEmployed are able to search for job postings that match filters that they outline, including things like the type of position, the type of employment, any specific required experience, and job location. In addition to searching for and filtering available job postings, users are able to save postings that they are interested in so that they can complete an application at a later time. Users are also able to sort their saved applications into different user-created folders. The job search is made a little more fun by providing users with a gamified interface that lets them swipe left or right to skip or save job postings they are interested in. Busier users that have less time to search for jobs can subscribe to be notified of job postings that match their experience, allowing them to save and apply for relevant jobs without needing to manually search.

CS GetEmployed is not only geared towards job seekers, but to employers as well. Our application allows the creation of profiles that allows candidates to input their past work experience which employers will be able to view, and both employers and other users have the ability to create job postings on CS GetEmployed, either for their own company or for job postings they have seen from other sources. On CS GetEmployed, job seekers are able to see which employers have viewed their profile to get a feeling for who has an interest in their skillset. In addition to user-employer interaction, we also facilitate user-user interaction by allowing our users to leave comments on job postings detailing their own experiences with the company in the posting, providing the information to users that want to learn more about a company's culture.

Finally, CS GetEmployed has writing tools like an action sentence designer, generic word detection, and a sentence power quiz that helps users better their skill in writing resumes and cover letters.


#### Goals Generated

* Set up docker on computer
* check out the different teams work (data schema, front end, project report) if you havent already.
* eat chicken sandwhich on thursday.

#### Agenda for next meeting:

* Discuss how we want to do our presentation.
* Go over completed project purposal.



# Meeting Jan 25:
### Step 5: Presentation Preperation!
#### **Whos speaking for each slide**

The team took time to choose whos going to present each slide. This is the following order that was created.

Introduction - Christian
stats - Marco

Main features:
Dating app feature - Christian
Application manager feature - Ty
Job search feature - Karin

Cover/Resume Learning:
Action sentence designer - Marco
Generic word detection - Daniel
Sentence Power Quiz - Marco

Community:
Job search Community  - Karin
Add job feature - Luke
Subscribe to new postings - Luke

Tech Stack:
Front End - Christian
Back End - Daniel
Persistence - Ty
Other - Christian

#### **Choosing 1 or 2 repositories**

Karin was really hyped for 1 project repository. Ty brought up git submodules, but Marco said they were annoying to work with. In the end we chose 1 repository.


#### Goals Generated

* Put in your presentation notes in project ideas by monday.
* Move important data to repository.


#### Agenda for next meeting:

* Start adding tickets to the repository.


# Meeting Jan 27:
### Step 6: Creating Issues!
#### Add all user stories
There was a lot of discussion on how to add user stories. Here was the main points discussed,
1. Focus putting tags on issues
2. only user stories can be placed in the sprint
3. there is only one parent relationship (user story, with technical children tasks) 
4. each user story should have front-end, back-end, database task.
5. user stories should represent one feature, user stories that are too similar will be removed


# Meeting Feb 3:
### Step 8: Computer Setup!
Make sure the entire team can run the following,
1. Front-end
2. Backend
3. Database

#### Running front-end
1. go to front-end/src
2. run npm install
3. npm run build, to build the front end.
4. npm start, to host it.
Check the swagger endpoint at localhost:5066/swagger

#### Running back-end
1. go to back-end (not src)
2. dotnet run

### env
Make sure .env file is named correctly and placed in the back-end directory

### Get Database
Database tool [here](https://dev.mysql.com/downloads/workbench/ )


# Meeting Feb 8:
### Step 9: Sprint Planning!
- Make sure everyone has a git graphing tool
- What is our focus for this week
- Create and Pick tasks
- Add time estimates to each

#### Features we need to work on this sprint
Here is the features we have chosen:
job search community
application managemebnt
search jobs
dating job game

# Meeting Feb 15:
### Step 9.5: Health Check!
everyone to write down 1 thing they want to accomplish before Tuesday and how busy they are.

#### Christian
i’ll finally be free from professional practices hell after today so i’ll get to finishing the login page and doing most of the reusable frontend components like the navigation header for pages

#### Karin
I've been swamped last week with comp sec and game dev but looking forward to coding this week and hoping to get a PR done for my current task for job search. Also gonna update the wiki with the sequence diagrams for the features for this sprint at some point

#### Ty
will hopefully get user queries done by then. i got computer security stuff to start as well as my other class project to work on this week

#### Luke
After finishing up my professional practices essay today I will finish up the ci pr with the docker container stuff

# Meeting Feb 24:
### Step 10:
Go through test plan

Marco Went through the test plan document and filled out all the requirments: [test plan]( https://github.com/ilikeRocks0/GetEmployedCS/wiki/Test-Plan)

#### Features that will be tested
* Features that will be tested:
* Finding Jobs using a search bar or filtering them using tags
* Handing state logic of the dating job game (none of the same jobs appearing twice in the game)
* Managing the state of saved jobs (Whether jobs are liked, applied, rejected)
* Looking at other peoples profiles on the site.

#### Tools we will use
NUnit - Testing Frameworok
Coverlet - Code Cover report (https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-code-coverage?tabs=windows)
Stryker.NET - Mutation Testing (https://learn.microsoft.com/en-us/dotnet/core/testing/mutation-testing)

# Meeting Mar 1:
### Step 11:
#### Features still missing:
* Swiping page
* viewable jobs
* comments on jobs

#### Swiping page feature:
* any accept just saves the job.

#### For viewable jobs feature:
we can make a MVP just showing all the jobs saved. Later we can add more complexity with organizing them with folders.

#### For comments on jobs feature:
we will need there to be comments on jobs
and clicking the users of the comments should direct them to a page
url/users/{usedid}
and fetch the corresponding profile data

# Meeting Mar 3:
### Step 12:
#### Go through Technique seminar

The team discussed different techniques they can talk about during the seminar. They needed to be skills related to the project so we decided on design patterns we used for the project. The structure we chose is problem -> pattern solution.

#### Problem 1.
Problem:
* Internally we only use the User class but we can get data from a user from different sources (Database, front-end). Even though we just use the User class internally.
* This gives us different types of intermediate classes that make things complicated
    - newUserData - gotten from front-end to create new user
    - UserDto - gotten from database
* Need validation tests at every endpoint.

Design Pattern: adapter class

Solution:
* allows us to use each object as a User
* all validation is per class and easy to unit test
* all components that use the User object can assume the value is true (no need to test null input for random components)

#### Problem 2.
Problem:
* we have to do repeated queries (match on userid)
* looks ugly
* have to write the same code each time

Design Pattern:
Builder & Facade design pattern

Solution:
* lets us do repeated queries thats repeatable 
* easier to read
* less duplicated code

#### Final notes:
We will construct the slides on sunday. The seminar will be 13 minutes long with 2-3 mintutes of questions.


# Meeting Mar 8:
### Step 12:
#### Review Marco Slides:
Here are some slides for the technical seminar, take a look and tell me what you think.
https://docs.google.com/presentation/d/1t6Qk7a7-BY6Vx5MXoWQokh2UE1Nt-sbmidf3zmKsv_s/edit?usp=sharing

#### New features for the sprint
Resume and Cover Letter Improvement Tools
this requires 3 components

##### Add Job
just a simple page and an endpoint
have to be employer

##### Subscribe to new postings 
sends us an email
needs a page to give

# Meeting Mar 10:
### Step 13:
#### Planning for project:
Karin - wrapping up with job saving stuff.
Christian - Setting up login security.

#### Prepare for technique seminar:
Karin and Marco meeting at 11:30 - 1:30.

# Meeting Mar 22:
### Step 14:
#### Running Project updated:
We have secure connection now with https, so we need to run the project with,
- Front-end: ``` npm run dev ``` 
- Back-end ```dotnet dev-certs https --trust```

### Code Coverage is up:
run with the following commands:
```dotnet test --collect:"XPlat Code Coverage"```
```reportgenerator -reports:"**/coverage.cobertura.xml" -targetdir:"coverage_html" -reporttypes:Html```

# Meeting Mar 24:
### Step 15:
#### Go through Rubric:
#### Make design and architecture documents consistent with code
Daniel is going to go through the architecture diagram to make sure everything is still consistent.

#### Set up Continous Ceployment/Delivery (CD)
Christian said CD is already up and running.

#### Complete unit, integration, aceeptance testing as planned
Christian said he can write acceptence tests.

#### Features that still need to be complete:
- The Quiz Game
- Generic Word Detector
- Add Job
- Employer POV

# Meeting Mar 29:
### Step 16:
#### Check up:
What is everyone doing?
- Christian, working with OpenRouter and SMTP.
- Karin, organizing backend files
- Luke, working on security scanner

# Meeting Mar 31:
### Step 17:
#### Rubric Check:
we need: 
- everything works in prod (Docker) with no bugs since that will decrease our marks - potentially still work in progress as we keep adding functionality
- directory/package restructure - my task
- code quality: comments - my task but others may be quicker at adding comments to some stuff they made, if we're low on time later in the week
- coding style enforced - I think we're good here. maybe we should update the README to clearly say up top where to find important docs like code style, meeting minutes, etc
- CI/CD - works well with no bugs; only get 0.5/1 if only one is buggy and 0 if both are buggy but I'm not overly worried
- load testing - Marco is on it
- security scanner (SonarCloud) in CO pipeline -  I don't recall if anyone was taking this on
