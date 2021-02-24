
# Networking
This solution is basically separated into two independent solutions, which can be used in the same, or in two projects. It is based on Tom Weiland's network tutorial, but expands on the features and improves some of the handling stuff. Please keep in mind that this is not a closed library, it is more like a frame, a base for the project, so the files are meant to be modified.

## Setup
To setup, download the [LambWorks package from the release section](). Now you have to choose your workflow.
System|Pros|Cons|
|--|--|--|
|Uniproject|One, single executable for the game| Hard to work with, requires constantly building the project to test stuff, hard to debug, possibly inefficient|
|Biproject| Easy to work with provided you have a two monitor setup or some advanced alt-tabbing skills, easy to debug. | Lags your computer like hell, because you need two Unity Editor instances at the same time, two executables for the game (server and client)|

### Uniproject setup
Create a Unity project with the setup you like. Then import the package. Select the packages you want and hit import.

### Biproject setup
Create two Unity projects in separate directories (you can create a 'master' folder, and then have separate client and serverfolders inside). Import the package and select the Networking pack. Then expand the folders and uncheck 'Server' for client import and `Client` for server import. Make sure that the `Both` component is in both client and server projects. Now it's time to adjust the build settings. For the server project, set the Server Build checkbox to true.

## Usage
An example is provided in this repo, which shows you how both of them work. Check out the following pages for more info:
+ [Concepts]()
+ [Adding an Entity]()
+ [Adding a Packet]()
+ [Entity data sending]()
