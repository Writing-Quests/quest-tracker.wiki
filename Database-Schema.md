## User
* id: ULID
* username: string (unique, case-insensitive, alphanumeric_-)
* password: string (salted hash)
* email: string (unique, valid email)
* unverified_email: string
* email_verified_at: datetime
* created_at: datetime
* description: blob
* links: json [string]
* timezone: string (must be a tz: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
* public: boolean

## Project
* id: ULID
* user: fk(User)
* created_at: datetime
* edited_at: datetime
* start_date: date (in user's local time)
* end_date: date (in user's local time) **Should start/end time be on Project or ProjectGoal?**
* title: string
* details: json {description, genre}
* public: boolean (default to what the user's privacy setting is)

## ProjectGoal
* id: ULID
* project: fk(Project)
* type: string (support writing or editing in frontend)
* units: string (default options: words, hours, days, pages, chapters)
* current_value: number (decimal, 0.00 precision, ideally a calculated column if mysql supports it, otherwise cache it here)
* goal: number (decimal, 0.00 precision)
* created_at: datetime
* edited_at: datetime

## ProjectGoalProgress
* id: ULID
* goal: fk(ProjectGoal)
* created_at: datetime
* value: number (decimal, 0.00 precision)

## Report
* id: ULID
* path: string (e.g. /user/test)
* from_user: fk(User)
* created_at: datetime