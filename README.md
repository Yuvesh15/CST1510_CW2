
# My Data Management Application

This application allows users to view, analyse and manage a dataset.
It also provides an AI assistant that answers questions about the data.

**Data:** [Insert your dataset source and link]

## Run it

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

Fetch and load the data:

```bash
python fetch_data.py
python load_data.py
```

Start the application:

```bash
streamlit run main.py
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example`
to `.streamlit/secrets.toml` and add your API key.

Never upload your real secrets.toml file.

## Project structure

| File | Purpose |
|---|---|
| fetch_data.py | Fetches data from the API |
| load_data.py | Loads data into the database |
| main.py | Starts the Streamlit application |
| pages/ | Contains application pages |
| app_model/ | Contains database and AI functionality |
| requirements.txt | Lists required libraries |
| tests/ | Contains automated tests |
