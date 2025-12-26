Weekly Overview
For our second week, our team focused primarily on setting up the infrastructure. Our main goal was to get the Docker environment running for both the database and the application, and to ensure our build system was ready for development. We also finalized our role assignments to better fit our technical environments.

Individual Contributions
Student 1: Erfan Karimi (Project Manager)
Repository Cleanup: I reorganized the project files, setting up the proper docs, src, and include directories to keep things clean.

Documentation: Updated the README.md to explain our system architecture and documented the team role changes.

Management: I reviewed the Pull Requests for the Docker and CMake configurations to ensure they merged without conflicts.

Wiki Updates: Published the meeting notes for this week and this activity report.

Student 2: Sevin Tayfehaliverdi (DevOps Engineer)
Containerization: Sevin wrote the Dockerfile needed to run our C++ application.

Orchestration: He set up the docker-compose.yml file so that both the App and Database containers run together on the same network.

Docker Hub: He successfully pushed our initial images to Docker Hub:

Postgres: [Sevin-Username]/sis-project-postgres

App: [Sevin-Username]/sis-project-app

Student 3: Rasa Darabi Purshiraz (C++ Developer)
Build Setup: Rasa created the CMakeLists.txt file and configured it to link with the libpqxx library.

Source Code: He added the initial main.cpp file and set up the internal structure for the source code.

Verification: He tested the build locally to confirm the application compiles before we move to the next stage.

Current Status
[x] PostgreSQL Container is up and running.

[x] C++ Application Container is configured.

[x] docker-compose successfully launches the full system.