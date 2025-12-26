# Weekly Meeting: Week 2

**Date:** 26/12/2025
**Attendees:** Erfan, Sevin, Rasa
**Topic:** Docker Containerization & Build System

## Agenda
1.  Status of Docker containers (PostgreSQL & App).
2.  Integration of `libpqxx` with CMake.
3.  Docker Compose network configuration.

## Decisions Made
* **Role Adjustment:** Sevin will handle Docker/DevOps tasks due to environment setup (VMware); Rasa will focus on C++ development.
* **Database:** We will use the official `postgres:latest` image.
* **Build System:** We confirmed `CMake` will be used for building the C++ app.
* **Networking:** Containers will communicate via a private Docker network named `sis-network`.

## Action Items
* **Sevin:** Push final Docker images to Docker Hub and finalize `docker-compose.yml`.
* **Rasa:** Finish the `CMakeLists.txt` configuration and basic `main.cpp` structure.
* **Erfan:** Update Wiki, README, and verify repository folder structure.