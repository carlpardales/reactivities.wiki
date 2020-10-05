1. Create directory to store the solution
```$ mkdir Reactivities```
2. Go to the solution folder and create a solution file
```
$ cd Reactivities
$ dotnet add sln
```
3. Create the projects.
To create class libraries, run `$ dotnet new classlib -n <project>`
* Application - contain all business logic
`$ dotnet new classlib -n Application`
*  Domain - contain domain entities
`$ dotnet new classlib -n Domain`
*  Persistence - responsible for communicating with database
`$ dotnet new classlib -n Persistence`
*  API - web api
`$ dotnet new webapi -n API`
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

### Creating React App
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