# Welcome to the PartyUP Developer Wiki!

PartyUP is a nightlife application that allows you to share short, ephemeral videos demonstrating the atmosphere at the venue you are visiting. If you want to find your next party stop, you can view the videos submitted by other party animals at venues in your area to make an informed choice. Videos submitted to PartyUP are between 5 and 10 seconds long and may include a note from the submitter providing details about the atmosphere at the venue. A video is linked to the venue from which it was submitted, usually a bar or nightlife spot.

You can learn how to use PartyUP by reading the [user manual](http://www.partyuptonight.com/v1/support.html). This wiki provides documentation for developers who wish to contribute to Sandcastle's PartyUP application or fork the project and make a product of their own.  In particular, the backend services used by PartyUP are described so that those who fork and create their own product  can set up backends of their own.

## Requirements

The PartyUP iOS application is universal to iPhone and iPad.  It supports iOS 8 and higher.  PartyUP is implemented in Swift 2.3 and makes use of Cocoapods for dependancy management.  

## Build Setup

The source code provided in the partyup repository has had the secret keys scrubbed out.  You can build and run the PartyUP but it will not be able to connect to the web services useful data. Whether you are collaborating on Sandcastle's distribution of PartyUP or working on your own fork, you will have to make keys available to Xcode.

The Xcode project gets service keys from environment variables. At Sandcastle we set these variables using [launchd](https://developer.apple.com/library/content/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html) on system startup using a launch agent.  A template launch agent plist has been provided at the root of the repository called com.sandcastle.partyup.plist.  The variables in this template are set to empty strings, you will need to populate them with appropriate keys and copy the file to ~/Library/LaunchAgents/.  