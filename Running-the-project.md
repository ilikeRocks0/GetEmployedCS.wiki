# Hosted Site
The easiest way to use the app is by going to https://getemployedcs.ca where we are hosting our app on Render.
Since we are on the Render free tier, the web services will shut down after 15 minutes of inactivity. This means that the first request to the site will take much longer to process, but should speed up afterwards.

# Installing dependecies
```choco install nodejs.install```

```choco install dotnet-runtime```

```choco install dotnet-8.0-sdk```

```choco install mkcert```

```dotnet tool install -g dotnet-reportgenerator-globaltool```

```dotnet tool install -g dotnet-stryker```

# Front End
Go to the front-end/src directory

If you don't already have the dependencies:
run ```npm install ```

To build the project:
run ```npm run build```

To host the project (Need to open terminal in admin mode): 
run ```npm run dev```

# Back End
Go to the back-end directory

To run the project:
run ```dotnet run --launch-profile https```

you may need to run:
run ```dotnet dev-certs https --trust```

# Docker Version
With Docker installed, go to the root directory of the project.
You can run ```docker compose build``` to build the images of your current local branch.
And run ```docker compose up``` once everything is built to spin up containers.
Or you can run ```docker compose up --build``` to do build images of your current branch and start the containers.

Then open a browser tab and go to ```https://localhost/login``` where you may receive a warning but click the option that say proceed anyways.
Run ```docker compose down``` to remove containers.

# Code Coverage
To run code coverage go to the root of the project. Make sure to delete the TestResults folder.

run: ```dotnet test --collect:"XPlat Code Coverage" --settings coverage.runsettings```

run: ```reportgenerator -reports:"**/coverage.cobertura.xml" -targetdir:"coverage_html" -reporttypes:Html```

open: the index file in coverage_html/index.htm

# Mutation Testing
To run mutation tests go to the root of the project

run: ```dotnet stryker```

open: a new folder is created StrykerOutput. there should be a link to the reports\mutation-report.html when you run the above command.

# Load Testing
To run load testing start at the root of the project

run ```docker compose --build```

run ```docker compose up```
create a new terminal and cd to back-end-load-tests

run ```dotnet run```, (it is good practice to clean your reports file before running)