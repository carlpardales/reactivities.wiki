## Creating ASP.Net Core Back End Structure
1. Create directory to store the solution

    `$ mkdir Reactivities`

2. Go to the solution folder and create a solution file

    ```
    $ cd Reactivities
    $ dotnet add sln
    ```

3. Create the projects.
 
    To create class libraries, use `$ dotnet new classlib -n <projectName>` command.

    * Application - contain all business logic
    * Domain - contain domain entities
    * Persistence - responsible for communicating with database

    To create Web API, use `$ dotnet new webapi -n <projName>`

    * API - web api

4. Add projects to solution file.

    ```powershell
    $ dotnet sln add .\Application\
    $ dotnet sln add .\Domain\
    $ dotnet sln add .\Persistence\
    $ dotnet sln add .\API\
    ```
5. Setup project dependencies. 
    * Domain is the center of the application and has no dependencies
    * Application depends on Domain and Persistence
      ```
      $ cd Application
      $ dotnet add reference ..\Domain\
      $ dotnet add reference ..\Persistence\
      ```
    * API depends on Application which will then have transitive dependency on the Domain
      ```
      $ cd ..\API
      $ dotnet add reference ..\Reference\
      ```
    * Persistence needs to work on entities so it depends on Domain
      ```
      $ cd ..\Persistence
      $ dotnet add reference ..\Domain\
      ```
6. Go to solution folder and open VS Code.
    ```
    $ cd ..
    $ Reactivities> code .
    ```
    Press yes on the notification to add missing required assets to debug.

7. Create Domain entity, DBContext and service.

## Setting Up Data Persistence
1. Install Entity Framework Tool.

    `$ dotnet tool install --global dotnet-ef`

2. Setup migration. In your solution folder:

    `$ dotnet ef migrations add InitialCreate -p .\Persistence\ -s .\API\`

3. Our code ensures database is created. However, you can do this manually using below command.

    `$ dotnet ef database update`

4. Seed your database.

    `$ dotnet ef migrations add SeedValues -p .\Persistence\ -s .\API\`


### Dropping database.
**WARNING!** This will reset db to the seed data

   `Reactivities$ dotnet ef database drop -p .\Persistence\ -s .\API\`


## Creating React App Front End
1. In your solution folder, issue below command to create react app and switch to use npm and typescript

    `$ npx create-react-app client-app --use-npm --typescript`

2. Run you React application
    ```
    $ cd client-app
    $ npm start
    ```
3. Install Axios to fetch data fom API.

    `$ npm install axios`

4. Add [Semantic UI](https://react.semantic-ui.com/usage) as CSS framework.