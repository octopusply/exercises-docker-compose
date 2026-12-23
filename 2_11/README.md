# 2.11 Containerized development environment

Project: https://github.com/octopusply/danish-anki-deck

This is my own Python project that builds a Danish vocabulary deck for Anki.

**Before:** the project needed Python and two packages (genanki and edge-tts)
installed on the computer. I used a Windows .bat file that searched for a Python
installation and installed the packages, so it only worked on Windows.

**What I did:** I added a requirements.txt with fixed versions, a Dockerfile
based on python:3.13-slim, and a docker-compose.yaml. The project folder is bind
mounted to /app, so I can edit the word lists or the code and run it again
without rebuilding the image. The finished deck is written to dist/ on my computer.

**How to run:**

    git clone https://github.com/octopusply/danish-anki-deck
    cd danish-anki-deck
    docker compose run --rm deck

Only Git and Docker are needed.
