Developing ORCA is straightforward.

### Prerequisites
- a Postgres database
- Python3.8+
- pipenv

### Environment Variables
Create a `.env` file in the root of the ORCA folder with the following:
```
POSTGRES_DSN=host=XXX port=XXXX dbname=XXXX user=XXXX password=XXXXXXXX
SIS_RIN=XXXXXXXXX
SIS_PIN=XXXXXXXXX
API_KEY=XXXXXXXXX
```

### Virtual Environment
After cloing, create a pipenv virtual environment and install dependencies:
```bash
$ pipenv shell --python 3.8
$ pipenv install
```

### Run
```bash
$ uvicorn api.server:app  --reload
```