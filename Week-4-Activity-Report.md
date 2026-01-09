# Week 4 Activity Report (02/01/2026 - 09/01/2026)

## Weekly Summary
This was the final week of the System Programming Term Project. Our focus was on **"Testing, Documentation, and Final Submission"**. We performed full integrated system testing to ensure the C++ application correctly communicates with the PostgreSQL database in the Docker environment. We also finalized all documentation, tagged our Docker images for release, and prepared the repository for submission.

## Individual Contributions

### Student 1: Erfan Karimi (Project Manager)
* **Release Management:** Merged `develop` branch into `main` and created the official **v1.0 Release** tag on GitHub.
* **Documentation:** Finalized `README.md` with "How to Run" instructions and added direct links to our Docker Hub repositories. Completed the `MANUAL.md` with usage examples.
* **Presentation Prep:** Created the draft slides for the project presentation and the demo script.
* **Wiki:** Completed the final Wiki documentation and Activity Report.

### Student 2: Sevin Tayfehaliverdi (DevOps Engineer)
* **Final Deployment:** Built the final production images and pushed them to Docker Hub with the `:v1.0` tag.
* **Infrastructure Polish:** Added a `healthcheck` to `docker-compose.yml` to ensure the application waits for the database to be fully ready before connecting.
* **Security:** Verified that no sensitive credentials (other than default dev passwords) were exposed in the final build logs.

### Student 3: Rasa Darabi Purshiraz (C++ Developer)
* **System Testing:** Conducted full CRUD testing (Insert, List, Update, Delete) inside the container environment to verify data persistence.
* **Code Quality:** Refactored `main.cpp` to improve error handling messages and added comments to key functions.
* **Bug Fixes:** Resolved a minor issue where the application would exit immediately after checking the table status.

## Technical Status (Final Check)
* [x] **Docker Containers:** Both `ers-app` and `ers-db` start without errors.
* [x] **Database:** Data persists in the volume after container restart.
* [x] **Documentation:** All required files (`MANUAL.md`, `INSTALL.md`, `README.md`) are present.
* [x] **Submission:** Images are public on Docker Hub, and the Repo URL is ready for email submission.

