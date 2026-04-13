### SDKs & Tools
* Install NET SDK Version 10 from the official page [NET SDK](https://dotnet.microsoft.com/en-us/download) 
* Install Git from the official page [Git](https://git-scm.com)


### Clone the repository in your local
* Run the following comand to clone it in your local
* git clone https://github.com/Ayana-Gray/CS690-Project

### Testing
* cd ProgressProject 
* cd GoalProgressTracker
* Run the test command: dotnet test 
* If the tests pass, you are safely in the development environment.

### Running
* Go inside the project directory
* cd ProgressProject to get into solution
* cd GoalProgressTracker to get into the project
* dotnet run



### Development
Please follow the steps In order to contribute to the project, you must follow these steps.
This repository is protected so you cannot commit directly into the main branch.

* Create a branch
* Work on your revision
* Test locally 
* Commit/push your branch
* Create a pull request

### Making A Release
* Inside the solution directory called: FinalProject
* Type "dotnet publish"
* Copy/paste 'Journal.txt', 'progressMetrics.json', 'LanguageLearningReminders.txt', 'HalfMarathonReminders.txt', 'NovelCreationReminders.txt' file to the publish folder noted in the output of the command
* *zip -r GoalProgressTracker.zip * to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes