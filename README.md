# Back-End-Development-Songs

Flask microservice that stores songs in MongoDB.

## Environment Setup

1. The repository was created from the course template repository.
2. `bin/setup.sh` was run successfully in a Debian bullseye container. It installed Python 3.9 and the dependencies and ended with "Capstone Environment Setup Complete". Its `make db` step is skipped by make because this service has no Makefile.
3. Python version: 3.9.2 (3.9.x).
4. Virtual environment `backend-songs-venv`:

```bash
python3.9 -m venv ~/backend-songs-venv
source ~/backend-songs-venv/bin/activate
pip install -r requirements.txt pytest
```

## Run

```bash
MONGODB_SERVICE=localhost flask run -p 5000
pytest
```
