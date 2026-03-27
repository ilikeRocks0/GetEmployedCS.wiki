### ChangeLog
|Version| Change Date| By| Description|
|---|---|---|---|
|v1| 2026-02-24 | Marco Gerra | Creating Page|
|v1.1| 2026-03-03 | Marco Gerra | Added Tests for GameService |
|v1.2| 2026-03-04 | Marco Gerra | Added Job and User validation |
|v1.3| 2026-03-05 | Marco Gerra | Added some more Job Test to pass sprint evaluation|
|v1.4| 2026-03-06 | Luke Steski | Slight adjustment to test history, spelling corrections |
|v1.5| 2026-03-08 | Marco Gerra | Added More descriptive test names |
|v2.0| 2026-03-21 | Marco Gerra | Added Tests for Quiz Game|
|v2.1| 2026-03-26 | Karin Plavin| Updated layout, added testing levels table, added section for mutation testing|

### Roles and Responsibilities
|Name| NetID| GitHub username| Role|
|---|---|---|---|
|Marco Gerra| gerram| ilikeRocks0| Front-end developer, Meeting Taker|
|Christian Tadena| tadenac| chtadena| Front-end developer |
|Luke Steski| steskil| lukesteski| Back-end developer, Report writer|
|Karin Plavin| plavink| KarinP03| Back-end developer |
|Ty Paragas| paragast| typrgs| Database Manager, Report writer|
|Daniel Gorban | gorband| DanielGorban |Back-end developer|

# Scope
Features that will be tested:
* Accessing Jobs from the database 
    - Experiences must have a non-empty string for company name, position title, job description
    - Jobs must have a non-empty string for Job Title, Application Link, Position Type, Employement Type, Job description
    - Jobs must have a valid Application Link that follows this format (\*.\*) or (\*.\*/\*) and does not contain any invalid characters for urls
* Handling state logic of the dating job game (none of the same jobs appearing twice in the game)
    - Cannot Reject or Accept a job before initialization
    - Test Regular Accepting or Rejecting jobs
    - Spamming Accept or Reject only changes game stats for valid interaction
    - Cannot Call GameStats for uninitialized games
* Testing Users from the database
    - User ID must be greater than 0
    - Email, Username, Password, About must all be non empty strings
    - Email must follow the format (\*@\*.\*)

* Testing Quiz Game Validation
    - Make sure weak sentence is not empty
    - Make sure strong sentence is not empty

* Testing Quiz Game Logic
    - Cannot call Answer before we call GetNextItem
    - Stats should be empty at the start of the game
    - When you run out of Quiz Items the Quiz Game returns null
    - When calling GetNextItem before answering it is registered as a skip
    - Answering with the strong string results in a increase in correct
    - Answering with the weak string results in a increase in incorrect
    - Answering with any other string results in a InvalidException
    - Answering after strong string twice/weak string twice results in an InvalidException 

* Testing QuizGameConnector
    - Make sure user has an active session
    - When reinitializing session it should reset stats

* Testing QuizGameService
   - Make sure current user is not negative
   - Make sure answer is not empty

# Test Methodology

### Testing Tools
* NUnit - Testing Framework
* Coverlet - Code Cover report
* Stryker.NET - Mutation Testing

### Test Levels
|Test Level|Scope & Requirement|Methodology|
|---|---|---|
|Unit Testing|At least 10 tests per core feature, for a total of at least 60 tests.|NUnit used to mock the dependencies and create tests for every public function to verify logic works as possible in isolation.|
|Integration Testing|10 tests total covering interactions between core features.|NUnit used to test API flow for common calls as they flow through features.|
|Acceptance Testing|End-user testing for every user story (13 stories)|Team members will manually walk through the application to test each user story's criteria.|
|Regression Testing|Running unit and integration tests on every pull request and every push to the ```dev``` and ```main``` branches.|Using our GitHub Actions CI pipeline, all unit and integration tests are run automatically.|

### CI/CD Workflow
On pull requests or merges the CI will restore dependencies, build both the backend and frontend and then run tests.
Then for CD, when the code is merged, it builds/tests for front and back end. Then it creates images of each and pushes them to Docker Hub.


### Mutation Testing
Stryker.NET was used to conduct mutation testing on our application. 