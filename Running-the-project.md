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

# Code Coverage
To run code coverage go to the root of the project

run: ```dotnet test --collect:"XPlat Code Coverage"```

run: ```reportgenerator -reports:"**/coverage.cobertura.xml" -targetdir:"coverage_html" -reporttypes:Html```

open: the index file in coverage_html/index.htm

# Mutation Testing
To run code coverage go to the root of the project

run: ```dotnet stryker```

open: a new folder is created StrykerOutput. there should be a link to the reports\mutation-report.html when you run the above command.