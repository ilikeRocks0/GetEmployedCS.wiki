### ChangeLog
|Version| Change Date| By| Description|
|---|---|---|---|
|v1| 2026-02-24 | Marco Gerra | Creating Page|
|v1.1| 2026-03-03 | Marco Gerra | Added Tests for GameService |
|v1.2| 2026-03-04 | Marco Gerra | Added Job and User validation |
|v1.2| 2026-03-05 | Marco Gerra | Added some more Job Test to pass sprint evaluation|
|v1.2.1| 2026-03-06 | Luke Steski | Slight adjustment to test history, spelling corrections |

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
* Finding Jobs using a search bar or filtering them using tags
* Handling state logic of the dating job game (none of the same jobs appearing twice in the game)
    - 17 tests to handle logic of the game service class
* Managing the state of saved jobs (Whether jobs are liked, applied, rejected)
* Made sufficient unit tests for current implemented features being run with NUnit using stub data.

# Testing Tools
* NUnit - Testing Framework
* Coverlet - Code Cover report
* Stryker.NET - Mutation Testing

### CI/CD Workflow
On pull requests or merges the CI will restore dependencies, build both the backend and frontend and then run tests.
Then for CD, when the code is merged, it builds/tests for front and back end. Then it creates images of each and pushes them to Docker Hub.
