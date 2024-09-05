# User Login use cases
* A user creates a login
    - user specifies and verifies their email address for account recovery
* User logs in with their password
* (stretch) User logs in with their Google account
* User recovers their password (through their verified e-mail)
* (stretch) User deletes their account

# User profile
* User can populate their description field
* User can opt-in into making their profile publicly viewable

# Projects
* User can create a project (writing, editing, writing & editing)
* Start date = date of creation
* User can set the target end date
* User can set optional separate writing and editing goals
* Writing measured in # words
* Editing measured in one of hours, days, pages, chapters
* Project title (optional)
* Project description (optional)
* Project genre(s) (optional)

# Progress
* User can enter their progress (# words written, # hours spent, # days spent, # pages edited, # chapters edited) for today or a specified date for an existing project. This isn't the cumulative progress, just what they've accomplished for the date specified.
* Behind the scenes, we will calculate their cumulative progress (combining like units) and also will combine entries for a common day/unit.
* There will be a simple table presented to the user on the web interface showing their progress
* (stretch) they can edit/delete any progress entries
* (stretch) there may be an individual graph

# APIs
* User can opt-into enabling world visibility of their project via APIs
* for a specified userid, API can retrieve 
    - username, user profile description, list of *visible* projects (project key and project title, project start date, goals)
* for a specified userid and project key, API can retrieve
    - all the progress data: date vs #words, # hours, # days spent, # pages edited, # chapters edited, % complete vs. goals
    - (stretch) provide this with smoothed data up until the latest day

# Community graphs
* These will be implemented via cron jobs and gnuplot in the MVP; later, we can build this onto the solution, along with Quests and Communities, buddies, etc.