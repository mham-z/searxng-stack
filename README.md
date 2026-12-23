Self-hosted SearXNG stack w/ AI overview

### Prerequisites:
- podman or docker
- a populated `.env` file using the `.env-example` as a reference

### Launching:
Just run `podman compose up -d` while in the project directory.

You can edit `docker-compose.yml` and change the environment variables for ai_answers.py.
This project uses an edited version of [ai-answers-searxng](https://github.com/cra88y/ai-answers-searxng).