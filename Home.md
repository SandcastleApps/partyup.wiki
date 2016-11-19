# Welcome to PartyUP Wiki!

PartyUP is a nightlife application that allows you to share short, ephemeral videos demonstrating the atmosphere at the venue you are visiting. If you want to find your next party stop, you can view the videos submitted by other party animals at venues in your area to make an informed choice. Videos submitted to PartyUP are between 5 and 10 seconds long and may include a note from the submitter providing details about the atmosphere at the venue. A video is linked to the venue from which it was submitted, usually a bar or nightlife spot.

You can find the user manual for PartyUP here. This wiki provides documentation for developers who wish to contribute to Sandcastle's PartyUP application or fork the project and make a product of their own.  In particular, the backend services used by PartyUP are described so that those who fork and create their own product  can set up backends of their own.

## Build Setup

The source code provided in the partyup repository has had the secret keys scrubbed out.  As a result, you can build the project but it will not be able to connect to the web services that provide data to PartyUP and make it useful. The project gets these keys from your environment and a template launch agent plist has been provided at the root of the repository called com.sandcastle.partyup.plist.  The variables in this template are set to empty strings, you will need to populate them with appropriate keys and copy the file to ~/Library/LaunchAgents/.  