## Developer Document

This document outlines the requirements for replicating the development environment.

### SDKs & Tools

* Install .Net SDK Version 10. This can either be done from the [official page](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks), or by packages in your linux distro.
* Install Git, either through the [official page](https://git-scm.com/), or by packages in your linux distro.

### Cloning the repository

* Run the following command to clone it into your local environment:
    * `git clone https://github.com/K01t0N/CS690-Project.git`

### Testing

* CD into the solution folder
    * `cd Project`
* Run the test command
    * `dotnet test`
If the tests pass, the development environment is successful.

### Running

* Go inside the project directory
    * `cd Project/Program cd into program`
    * `dotnet run`

### Making a Release

* Do the following inside the solution directory:
    * `dotnet publish`
    * `zip -r Project.zip *` to create the zip file of the executables
* Create a new release in Github with the appropriate version number and notes
