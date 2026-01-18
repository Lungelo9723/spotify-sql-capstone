# Spotify SQL Capstone Project

## Overview

This is my Level 2 Capstone Project for HyperionDev, focused on SQL data analysis.
I analyzed Spotify streaming data to uncover insights that could improve user experience and guide recommendation algorithms.

## Dataset

* Spotify Streaming History (CSV)
* Sample playback data includes track names, artists, playback time, skips, and session info.

## Tasks Completed

1. **Skipped Songs Analysis**

   * Identified songs skipped within 10 seconds of playback.
   * Analyzed tracks with high skip counts relative to total plays.

2. **Understanding User Selections**n   - Found most manually-selected tracks vs autoplay.

   * Highlighted auto-played songs with highest skip rates.

3. **Balancing Playlists**

   * Identified overplayed artists.
   * Found longest-played tracks with shuffle disabled.

4. **Rage Skip Detection**

   * Detected sessions where users skipped 5+ songs in under a minute.
   * Analyzed patterns by artist, album, and platform.

5. **Single Standout Hit Analysis**

   * Found artists where 90%+ of plays came from one track.
   * Identified trends in listener behavior.

## Tech Stack

* **SQL (MariaDB/MySQL)**
* CSV data for input
* Optional: Python or Excel for visualizations (if used)

## How to Use

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/spotify-sql-capstone.git
```

2. Run the SQL scripts in order:

```bash
# 1. Create the database
setup_database.sql

# 2. Create the playback data table
create_tables.sql

# 3. Import CSV data into the table
import_data.sql

# 4. Run analysis queries
queries.sql
```

3. Review `capstone_report.pdf` for insights and visualizations.

## Author

Lungelo Brian Mhlongo – Aspiring Full Stack Developer
[GitHub](https://github.com/Lungelo9723) | [LinkedIn](https://www.linkedin.com/in/lungelo-mhlongo-4a78b1187/)
