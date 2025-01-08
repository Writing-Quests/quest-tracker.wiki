## In attendance
* Ashley
* Tim
* Katie
* Gertrude
* Byron

## LATER
* Expand admin functions
    - being able to manage users in the user base
    - currently, we only have the ability to do reports
    - e.g., create admins
    - simple administrative stuff
    - But we should wait to see what is most helpful for us and just edit the DB directly
    - so don't build an admin UI
    - **Quarantine users**
    - **Look at reports**
* Quests
    - users to create a quest (future)
        - there will be a page for Novel Quest 2025, choose your project to attach it
    - collaborative graphs
    - admins might define a quest and give people an option to associate a project with a quest based a quest_id (no UI)
    - users might provide project id's and user ids to the Quest guide; they can manually put them into a list for the others. --> centralized to the Quest Guide who controls who joins their quest
* Groups
    - Group Guides or group owners are able to message members of a group collectively and can DM with group members individually
    - Region = pre-defined
    - can optionally tag a region for search purposes (e.g., people can search for a group in Chicago)
    - Buddy group: 2 yeses, one no
    - Club with multiple admins (public, anyone can join; private, you can request to join and the admin has to approve you)
    - Trackbear has leader boards
    - Beginning groups (region or buddy system)

## POTENTIAL LATER?
* Tags
    - you can tag your projects and collections
    - UIs with both folders and tags can be confusing

## CONSIDER
* Admin simple capabilities
    - **Quarantine users**
    - **Look at reports**
* Supporting multiple goals in one project
    - we will need to change how things are structured or else it will be messy later on
    - a system of 1..n goals per project
    - goals can have a completed / archived state or an active state (the goals I am working on)
    - projects have progress under them
    - goals is a first class thing associated with one or more projects (e.g., an anthology of projects)
    - an anthology (collection) might have a project per short story
    - % completion when grouping goals to avoid having units that are different
* Collections of projects (folder)
    - to support simple hierarchies of projects
    - if we define something that is too narrow, it won't be useful to everyone
    - different drafts of the same novel
    - different novels in the same series
    - novel is the project; goal = 1st draft, goal = 2nd draft
    - tracking the progress in a project against goals
    - project = definition of the thing
    - goal = the needle
    - **collect projects together, have multiple goals on a project**
    - one person might have one project and multiple goals
    - another person might use separate projects to go with their goals
    - goal = active and archival state for the project
        - you can have a completed goal for a project
        - there is a status today (if there is a goal currently in progress)
    - 1st draft goals vs 2nd draft goals for a project
    - current status = the set of goals
    - project can have goals and draft to it
    - collection = (single layer) folder of projects
        - project has a status (draft)
* Leader Board
    - view that you are part of it and you can join it
    - limit to admin creation (through google forms, users can request a leader board)
    - users can see available, active leader boards and join them with N # of active projects
    - simple time bound leader board should be straightforward
    - will reflect progress (not set goals at this point)
    - in the future, it would be reasonable to have a Quest without a definite goal
* Buddies
    - Social components - could be an important differentiator
    - later flesh out groups
    - buddies are people who mutually follow each other (and, at some point, will be able to DM each other)
    - should have a 1:1 connection, so you can see what your friends are doing independent of having a group with them
    - dashboard of all your buddies (people with whom you are mutually connected)
    - how to define people who are buddies?
    - use case: I am friends with 10 people (1:1 relationships)
    - instagram model: anyone who is public, you can follow them (1-way); they don't have to follow you back (e.g., famous authors wouldn't)
    - mutual follows: you have special permissions (DMs for when we have them)
    - templated posts to the feed only for now
    - feed of buddies
    - if we figure out the moderation piece, you can add text and title to an update (if it is connected to your project)
    - would be nice to share good news or bad news; **status on profile**
    - a feed of updates - these are archival (too social media-ey?)
    - **status updates should be visible only to people's logged in buddies**
* Communication - DMs
    - we could implement a really simple version to send a simple message, not real time, not live
    - obsfucation layer between people without directly sharing email addresses
    - small messages routed to their e-mail if they select that option
        - no reply through their e-mail; if they click on a link, they can go to a UI where they can send a reply
    - otherwise, seeing the messages through a simple UI
    - encryption of messages?
    - threads are not necessary
    - like Outlook simple
    - considerations for message limits, data retention
    - make it explicit that messages are not encrypted, this is not a replacement for discord --> clear disclaimers
    - sending limits (can't send messages more than one a minute, maybe 1000 words limit; 365 days data retention)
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

## Division of tasks
* Leader Boards / Collections / Projects / Goals - Byron
* Users / Buddies / DMs / Status updates / Privacy - Ashley

## Next meeting
* Two weeks: Tuesday 5-6 PM CST
* Target: prototypes
