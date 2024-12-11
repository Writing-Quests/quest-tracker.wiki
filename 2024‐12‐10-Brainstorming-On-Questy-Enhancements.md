## Gertrude's Tracker enhancements
* Spelling error fixes, new Easter eggs

## Questy improvements 
* Expand admin functions
* Projects
    - **Multiple goals in one project.**
    - Can be used outside of a Quest (individual Project)
    - should empower Writers to use Questy to track their projects
    - e.g., My Write Club (you could see your friends and what they were working on; you can set your own goals) - https://www.mywriteclub.com (still in beta since 2013)
    - Personal anthology = a project
    - Group anthology = a collaborative project --> but Group anthologies have to be tracked outside of Questy, so it may not make sense to use Questy for this purpose
    - Can one project be associated with multiple Quests? Yes. E.g., write 50K words in November + write 10K in the first week in November
        - E.g., use Questy to track challenges (e.g., the 18K challenge for the last week in November)
* Quest vs. Goal
    - Use Questy to track any writing projecGt
    - Associates your progress data with a Quest --> collaborative graphs
    - track progress on a project level, not the goal level
        - Quests provide motivation
        - a Quest might be to complete 10K words (outside of project)
        - you can associate specific projects with a Quest (pulls stats from multiple selected projects)
        - **using multiple projects for a given Quest** (a different use case)
    - e.g., my project goal is to complete 75k word novel
        - I participate in Fancy Quest to complete a 50k word novel
        - Quests provide context to personal project goal progressq
* Questy = personal writing tracker where you can track projects with different metrics for a project
    - Associating goals and Quests with the projects
    - Quest = piece of the project (projects aren't in service of the Quests)
* Roles
    - Administrative role
    - User roles
        - individual users (we have this now) = user = a person who has an account
        - we have the technology to implement roles 
        - administrator capabilities to be defined
        - role: user, quarantined-user (penalty box, prohibited from interacting with the social components of the site; they can look at and update their own stuff, their stuff can't be public; they can't see anything private regardless of friendship status but if public, they can logout and see it anyway; so a shadow-ban), verified-user, admin, (superadmin - people who edit the db's)
        - users might be admins of a group (a permission associated with the user)
        - to create a group, you must have a current, valid e-mail
        - school groups would require a special user creating a school group; group creators must click through a special rule set/agreement before they can create a group
        - you can have buddies (friends); buddy group = an invite group (group of friends)
        - buddy group = like Facebook friends (you can track each other progress, two yeses, one no)
    - Who owns groups, manages lists.
* Buddies
    - buddies are people who mutually follow each other (and, at some point, will be able to DM each other)
    - should have a 1:1 connection, so you can see what your friends are doing independent of having a group with them
    - dashboard of all your buddies (people with whom you are mutually connected)
    - how to define people who are buddies?
    - use case: I am friends with 10 people (1:1 relationships)
    - instagram model: anyone who is public, you can follow them (1-way); they don't have to follow you back (e.g., famous authors wouldn't)
    - mutual follows: you have special permissions (DMs for when we have them)
* Groups
    - **Group Guides or group owners are able to message members of a group collectively and can DM with group members individually**
    - Region = pre-defined 
        - can optionally tag a region for search purposes (e.g., people can search for a group in Chicago)
    - Buddy group: 2 yeses, one no
    - Club with multiple admins (public, anyone can join; private, you can request to join and the admin has to approve you)
    - Trackbear has leader boards
    - Beginning groups (region or buddy system)
* Social component
    - Think about user safety
    - Need the sweet spot of social without having users bother each other
    - Instgram-like: see what your buddies are doing (word count, % completion)
    - This is what is missing in the ecosystem of trackers now.
    - Strava is a social network; you can’t post anything unless you do an activity (e.g., updating your wordcount creates an update)
    - Everyone’s profile is public or private (you can follow anyone; if private, you have to accept; you don’t have ot follow them back)
    - Comments can be a nightmare to moderate. Reactions are good (pre-defined). Messy for people to look at comments from other humans. Emoji reactions
    - Private comments? Puts burden on the individual receiving the comment.
    - Mutual buddies can comment on each other (a way to moderate). Mutual consent (two yesses, one no)
    - Non-comments, templated social media (I wrote X words, I edited Y hours)
* Group Events (Quest)
    - Group admins can create / define events (for their group?)
    - Novel Quest is a once-a-year event (across groups)
    - Associate Projects with Events (like Novel Quest or custom Events)
    - ACTION: definitions of Events, Groups (including Buddies), Roles, Projects
        - entity diagram to show the relationships
    - Events have an Owner, Managers, Duration, Dates, Definition, Goal constraints
        - e.g., Trackbear has a Leader board (going after X # of words)
        - Event participants will always try to achieve at least 100% of their defined goals
* Project goals measured by
    - % completion of goal(s)
    - hours edited
    - words written
    - combination of the above
* Communications / Messaging
    - group communications (from privileged group owners) - cork board/notice board
        - posting a list of links to external resources like google groups, discord, etc
        - calendars of events will just be pointed to as an external resource (e.g., google calendar, discord)
        - telling group members about upcoming events
        - linking substack posts
        - (LATER) NOTE: google calendar uses iCal - we could format it nicely on the page (read from the API endpoint)
        - notifications? e-mailing? (opt-in)
    - DMs
        - so users can ask group owners questions and get answers
        - so friends can message each other
        - notifications? e-mailing? (opt-in)
        - you could connect Questy to Discord for DMs
    - (LATER) - privileged group members can also post in special threads in group communications
    - (LATER) integration between Questy and discord (could have a bot that connects Questy group to a discord)
* Opus - Binder - Super project - like epics on github = a container or folder around a bunch of related projects
    - **collection = collection of super projects or projects**
    - first draft = one project
    - second draft = another project
    - final draft = another project
    - or like a personal anthology with a number of short stories, each of which is its own project
    - trilogy contains three books (each book = project)
    - overload the project term, allow projects to be defined in terms of other projects?
    - no graph of completed collections only of completed projects
* Trilogy - Book - Draft 
* Hierarchical project (of projects)
    - recursive term? But tough to explain it to other people
    - UI - drag and drop folders and subfolders and sub-folders (bottom things are projects)
    - portfolio (My briefcase a la Windows 95 ;-)
    - personal bookshelf of projects (algorithmically generated cover designs or upload your own)
    - like doctor magazine racks
* Privacy
    - completely personal/private
    - visible to mutually 1:1 buddies
    - public only within a group (only group members can see this)
        - project level (you can specify visibility for each project)
        - project inherits privacy from a user but it could be changed (e.g., public profile creates a project that is public; but it can be overridden)
        - when you join a quest, your stats should be public within the quest (but genre and title don't have to be) - stats are important to quests
        - communications are important for groups
    - public
    - don't want to be too complex with this

## Phase 2:
* Target: June? (including beta test in July?)
    - leaders would need lead time before the beta test
* Need things to work by November
* Project enhancements
    - Multiple goals on one project (editing + writing or multiple writing goals on the same project)
* Regional group
    - Who is the Guide (group owner)
    - Who are the admins, mods/manager
    - Anyone can make a group a region (but not an official WQ region?)
    - A way to find groups by their searchable geographical locations (you might have multiple groups within a geographical region)
    - Some kind of coordinates or a city selector to make it easier to find
    - Create a group, provide a unique-ish name, attach a city to the group (optionally). A person can choose to tag their created group geographically to make it easier for others to find it.
    - A school wanting to have their own group that is private could be good (not discoverable)
    - A community college or regular college may want to have a public group that is discoverable but open to their students.
    - List group in a public directory
    - Can anyone join the group or do I have to approve people who apply
    - Like Facebook group questionnaire with answers to help moderators accept applicants. → may be a next phase thing.
* Place to land (profile with ten most recent updates)
    - Maybe not: User directory for pubic profiles (list, sorted by who updated most recently); 
    - Better: public discovery of writing groups (and members) - some way to discover groups

## Phase 3:
* wall with commenting.

## Graphing solution

