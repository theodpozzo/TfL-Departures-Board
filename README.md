# TfL Live Departures Board

A lightweight client-side web app that displays real-time arrival information for London Underground, Overground, DLR, Tram and Elizabeth Line services. It fetches live data directly from the TfL Unified API and presents upcoming departures in an ordered, colour-coded table.

This project is designed to be fast, minimal, and dependency-free. Everything runs in the browser using vanilla JavaScript.

---

## Features

### • Live Arrival Data  
Fetches real-time arrivals for any StopPoint supported by the TfL API.  
If a station has multiple IDs (common for complex interchanges), all IDs are requested and merged seamlessly.

### • Dynamic Station Dropdown  
Stations are loaded from a local `ids.json` file.  
Supports stations with one or more StopPoint IDs, formatted cleanly for the UI.

### • Intelligent Sorting  
All results are automatically sorted by `expectedArrival` to give a clear, chronological departures view.

### • Line Colour Coding  
Each row is marked with an official TfL line colour:  
🟡 Circle 🟢 District 🔴 Central 🔵 Piccadilly ⚫ Northern 🟤 Bakerloo etc.  
This mirrors the visual language used across TfL services.

### • Robust Formatting  
The script handles:  
- Blank or undefined destination names  
- Platform formats (numeric and directional)  
- Missing data fallbacks  
- Localised time formatting  
- Graceful errors

---

## Project Structure

```
cooltown/
    main.go
    cooltown/
        cooltown.go
search/
    main.go
    api_key.txt
    search/
        search.go
tracks/
    main.go
    tracks/
        tracks.go
    repository/
        repository.go
        track.go
    tmp/
        test.db
```



```
chrome/              
    index.html       Main UI and dropdown/table elements
    style.css        Project styling
    tube/            
        selected.js  Core logic for fetching, processing, and displaying data
        populate.js  Populating the dropdown with tube arrival times
        ids.json     List of stations and their TfL StopPoint IDs
```

The entire application runs on static files. No build system, server, or external libraries required.

---

## How It Works

### 1. Load Station Metadata  
`getIDs()` fetches `ids.json` and passes the result to `populateDropdown()`.

### 2. User Selects a Station  
On change:  
- Extract station name  
- Split multiple IDs if present  
- Loop through each ID  
- Request arrivals from:  
  ```
  https://api.tfl.gov.uk/StopPoint/{id}/Arrivals
  ```  
- Merge all results into a single array  
- Sort chronologically  
- Render the table

### 3. Process Each Result  
`populateTable()` normalises:  
- Destination names  
- Platform text  
- Time formatting  
- Row colour coding  

### 4. Colour Coding  
`setColour()` applies the correct TfL colour stripe on each row, making the display visually intuitive at a glance.

---

## Example ids.json Format

```
[
  {
    "name": "Oxford Circus",
    "ids": ["940GZZLUOXC"]
  },
  {
    "name": "Earl's Court",
    "ids": ["940GZZLUECT", "940GZZLUECY"]
  }
]
```

---

## Requirements

- A browser supporting ES6  
- An internet connection for TfL API queries  
- A valid `ids.json` file placed in the project root  

---

## Roadmap Ideas

- Firefox extension development
- Add search-by-typing for stations  
- Support filtering by line  
- Display relative times (e.g. "2 minutes", "Due")  
- Add offline caching of station metadata  
- Progressive Web App mode  

These upgrades would turn the tool into an almost production-grade travel widget.

---

## Licence

This project is open-source under the MIT licence.  
TfL data is provided under the TfL Unified API terms.
