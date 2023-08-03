# Match Participant

## Matching mechanism

### Basics

Three options are present to match a participant:
* ID
* Phone number
* Iris scan

All three can be configured and set to mandatory or not. At least one option needs to be configured by the admin.
When you skip all identification options, you will get the notification that you need to enter at least one of the identification criteria. After closing the message box, you will go back to the homepage to restart the identification process. 

<img src= "/wiki/uploads/MatchPart-1.png" alt="drawing" width="300"/>

### Matching order

#### ID

If only an ID has been provided and a match has been found, then this match will always be shown at the top of the list. There can always be only one match on ID as this is unique.

#### Phone number

If only a phone number has been provided and one or multiple matches have been found, then all these matches will be shown in random order.
If an iris scan was provided as well, then the results will be sorted based on the iris score (highest on top).
If an ID was provided as well and there is also a match on ID, this will always be shown at the top of the list.

#### Iris scan

If the ID or the phone number have a match, no matching results will be shown that only have an iris match.

If an iris scan has been provided, while no other options have a match, then the results will be sorted based on the iris score (highest on top).

### Matching with other sites

If the admin has configured the application to also search in other sites then yours, the same matching mechanism as above will be used to match participants in other sites. These results will be shown below the matches of your current site and only the ID and site location will be shown. These participants cannot be selected, but are only informational.

### Online / Offline

The matching mechanism will always first be performed on the offline database. When no match is found and you're working online, then the online database is checked as well.

## Selecting participant

If you don't find your participant in the list, choose to create a new participant by clicking on the button “New Participant”.
If you do find your participant you can select him/her. The selection becomes green and a button "Match selected participant" appears. Clicking the button will guide you to the page to register a visit for the selected participant.

[[/uploads/MatchPart-3.png]]