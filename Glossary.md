## Introduction
This is the glossary for LAGanizer. It contains definitions of context sensitive vocabulary.
The Glossary is a work in progress and may grow and change over time.

## Development glossary
Contains vocabulary for development purposes, to define a standart for naming classes, variables and methods.

### How to read
* Vocab-as-spoken [definedClassName] - Definition with references to other _Class_es and/or _Vocabs_. 

### Vocabulary
* User [user] - Every person, registered to the LAGanizer Software, is a _User_, independent from functions in the team. A _User_ must be part of a _Clan_, can get _Role_s inheriting _Permission_s, and may be connected to exacly one _Seat_. A _Seat_, that is part of a _Block_ can only be occupied by a _User_, that belongs to the _Clan_, to whom the connected _Block_ belongs to.
* Player - Synonym of _User_.
* Clan [clan] - A group of one or many _Users_, that may intentionally sit together and play in gaming teams. A _Clan_ may have a reference to a _Block_ of _Seats_. By Default, a _Clan_ will be created, when a _User_ is registered and will have it's name. This name can be changed later (not null, unique) and other _Users_ may choin this _Clan_ instead of creating their own.
* Seat [seat] - A single spot to sit. Can be connected to exaxtly one _User_/Player and referenced by exactly one _Clan_.
* Team [team] - A group of _Users_, that may participate in a _Tournament_. The size of a _Team_ (i.e.) the number of _User_s in it depends on the size, given by the _Tournament_.  
* Block [block] - Is a group of one or more ''Seat''s, that must belongs to exactly one _Clan_. 
* Staff - _User_ with special _Permission_s (_Role_s) they gain, when working in the LAN team, e.g. at the InfoPoint for user administration.
* Role [role] - Combination of _Permission_s, a user may inherit. 
* Right - Synonym for _Permission_.
* Permission [permission] - Combined in _Role_s, _User_ may gain individual _Permission_s to control single aspects of LAGanizer.
* Tounament [tournament] - A competion in a single game, where two or more _Teams_ or single Players (_User_) can play against each other. A _Tounrnament_ defines the size, a _Team_ may have to be created for it.

* Game [game] - TBD
* Timetable
* Timeslot
* ...

## External glossary
Contains vocabulary for use in the frontend.
 
### How to read
Name - Definition

### Vocabulary
User - A person, who creates an account, to interact with LANager and participate in the LAN program.
Group - A Clan of players. The word 'clan' shall bbe prevented, to not motivate professionals in joining the event.
Team - Two defintions: Staff member; Group of players in a (team) tournament.
...