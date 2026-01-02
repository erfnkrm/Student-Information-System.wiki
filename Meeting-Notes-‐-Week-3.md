# Weekly Meeting: Week 3

**Date:** 02/01/2026
**Attendees:** Erfan, Sevin, Rasa
**Topic:** Database Integration & Connection Logic

## Agenda
1.  Resolving `CMake` build errors in the Docker container.
2.  Defining the database schema (Student ID, Name, etc.).
3.  Security of database credentials in `docker-compose`.

## Decisions Made
* **Naming Convention:** We confirmed the executable will be named `SIS_Project` to align with the course requirements, while the database instance will be named `ers_db`.
* **Credential Management:** We agreed to use the password `Ers-Root@123` for the development environment.
* **Startup Logic:** The C++ application will check for the existence of the `students` table on startup and create it if it doesn't exist (Migration strategy).

## Action Items
* **Rasa:** Implement the "Insert Student" function (User Input -> Database).
* **Sevin:** Investigate adding a "Health Check" to the `docker-compose` file to ensure the DB is ready before the App starts.
* **Erfan:** Prepare the presentation slides outline for the final week.