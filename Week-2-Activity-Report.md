# Week 2 Activity Report (19/12/2025 - 26/12/2025)

## Summary
[cite_start]This week focused on "Docker Container Creation"[cite: 178]. We successfully set up the PostgreSQL container, created the Dockerfile for the C++ application, and established the build system using CMake.

## Individual Contributions

### Student 1: Erfan Karimi (Project Manager)
* [cite_start]**Repository Management:** Organized `docs`, `src`, and `include` folders[cite: 172].
* **Documentation:** Updated `README.md` with System Architecture and role changes.
* [cite_start]**Code Review:** Reviewed PRs for Docker configuration and CMake setup[cite: 188].
* [cite_start]**Wiki:** Published Week 2 meeting notes and activity report[cite: 73].

### Student 2: Sevin Tayfehaliverdi (DevOps Engineer)
* [cite_start]**Docker Infrastructure:** Created `Dockerfile` for the C++ application[cite: 99].
* [cite_start]**Orchestration:** Developed `docker-compose.yml` to link App and DB containers[cite: 100].
* [cite_start]**Docker Hub:** Pushed images to Docker Hub[cite: 119, 120]:
    * `[Sevin-Username]/sis-project-postgres`
    * `[Sevin-Username]/sis-project-app`

### Student 3: Rasa Darabi Purshiraz (C++ Developer)
* [cite_start]**Build System:** Created `CMakeLists.txt` configured with `libpqxx` dependencies[cite: 135].
* [cite_start]**App Structure:** Initialized `main.cpp` and directory structure for source code[cite: 134].
* [cite_start]**Testing:** Verified local compilation of the C++ application[cite: 155].

## Project Status
* [x] PostgreSQL Container Ready
* [x] C++ App Container Ready
* [x] `docker-compose` working