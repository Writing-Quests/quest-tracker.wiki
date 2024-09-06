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

# Questions
* What type of auth do we want? Some options are username/password, email/password (with a separate display name), or some sort of magic login button (basically single-use passwords sent over email). I normally like the last one since it means we don't have to store passwords, but idk if Dreamhost has reliable email-sending capability.
    - Suggested requirements: give *some* freedom to user on their displayed username; one username per email; unique userid that can be used in API queries; MVP should minimize the development cost. 
    - Dreamhost is roughly reliable (sometimes there have been outages, but while running, it should be okay)
    - I like the magic login button and OAuth with google or Facebook accounts if we can easily do these

* How will this integrate with Quests in the future? I wonder if a Quest object should be part of the MVP with only one configured manually (Novel Quest: 50k words in November) while allowing people to overwrite their own goals
    - I wanted to keep the MVP small; and if we have APIs with the data, we can provide graphs and such outside of the MVP without expanding it.

* How can we send transactional emails (I think Dreamhost might offer an SMTP server?). The only ones in the MVP are password reset and email address verification emails
    - Dreamhost does offer SMTP for sending mails
* Does Dreamhost allow cron jobs?
    - Yes

* Is oauth an option to consider for user login as well? It also offloads password management and I know as a user, I'm more likely to hit an oauth button if I see one. 

* The only other thing that jumps out to me in the MVP is having the start date of a project be the creation date. I know a lot of planners who would want to put a project in in advance of the challenge, and having a project graph/stat section show a start date as creation rather than when they intend to start probably wouldn't land.