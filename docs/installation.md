# Installation and runtime prerequisites

## Documented reference environment

The README records Python 3.12.10 and Streamlit 1.66.1 as a historical reference environment. The three app entrypoints import both Streamlit and pandas; `requirements.txt` declares Streamlit 1.66.1 and pandas directly. pandas is unpinned, so a lockfile remains outstanding. Port 8501 is the default local app port. The examples use synthetic/local SQLite data; DuckDB/Postgres are optional adaptations.

## Create an isolated environment

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
streamlit --version
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "streamlit==1.66.1"
streamlit --version
```

Use the environment's Streamlit executable. Start only a reviewed local example and bind to loopback:

```bash
streamlit run app.py --server.address 127.0.0.1 --server.port 8501
```

From the repository root, the three application entrypoints are:

```bash
streamlit run examples/01-first-app/app.py --server.address 127.0.0.1 --server.port 8501
streamlit run examples/02-map-app/app.py --server.address 127.0.0.1 --server.port 8501
streamlit run examples/03-data-app/app.py --server.address 127.0.0.1 --server.port 8501
```

Run one app at a time because they share port 8501. Example 04 is deployment documentation, not an app. The map examples may request external CDN tiles; generated app HTML does not imply offline tile availability. Do not run experimental examples as persistent production services or expose the development server publicly.

**Status: documented Python/Streamlit package path; individual example runtime validation remains pending.**
