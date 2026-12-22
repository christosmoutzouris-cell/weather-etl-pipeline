# Weather ETL Pipeline
Scheduled collection of current weather data into PostgreSQL.

**Flow:** Open-Meteo API → pandas (city lookup via Nominatim) → validation → PostgreSQL → aggregation and plots

**Run:** `pip install requests pandas psycopg2-binary sqlalchemy apscheduler matplotlib`, set `DB_PASSWORD`, then `python weather_data.py`
