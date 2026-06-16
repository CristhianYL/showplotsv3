# mat-data-visualizer


This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.0.1.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

# MAT Data Visualizer

MAT Data Visualizer is a web-based application designed to process, convert and visualize engineering signals stored in MATLAB (.mat) files.

The application reads structured `.mat` files containing signal values and metadata such as signal type, sampling period, initial timestamp and units. It converts the extracted data into JSON format and provides graphical tools to analyse scalar values, sampled signals and matrix-based data.

A key feature of this project is the integration of Pyodide, allowing Python-based data processing to run directly in the browser without requiring a backend server. In order to keep the application lightweight and efficient, a reduced version of Pyodide is used, loading only the necessary libraries.

---


## Features

- Upload and process MATLAB `.mat` files
- Conversion of `.mat` data into JSON format
- Support for scalar values, time-series signals and matrix-based signals
- Timestamp generation based on signal metadata
- Interactive data visualization using **StockChart-based charts**
- User interface built using **Material Design principles** for clarity and usability
- Client-side data processing using Pyodide
- Background execution using Web Workers
- Modular Angular architecture

---


## Supported MAT File Structure

This application is designed to process `.mat` files that follow a specific internal structure. Each signal must include a set of metadata fields used to interpret and visualize the data.

### Expected fields

- `v`: Signal value. It can represent:
  - a single numeric value
  - a one-dimensional signal
  - a matrix of values

- `tInit_ft`: Initial timestamp reference used as the base for generating time information.

- `Ts_ms`: Sampling period in milliseconds.  
  - For 1D signals → time between samples  
  - For matrices → time between rows  

- `delta`: Time offset value related to signal sampling.

- `Units`: Measurement unit of the signal.

- `Type`: Identifier used to determine how the signal is interpreted.

- `Name`: Signal name or identifier.

---

## Supported Signal Types

The interpretation of each signal depends on the value of the `Type` field.

### Scalar values

- REAL32 → single numeric value  
- UINT32 → unsigned numeric value  

### Signal categories

The application supports signals whose type starts with:

- `REAL32[VTEMP]` → temperature or time-based signals (can be standard signals or matrices)
- `REAL32[VANG]` → angular signals
- `REAL32[VFREQ]` → frequency-related signals

### Supported formats

- Scalar values
- Time-series signals
- Matrix-based signals

Each signal is processed together with its metadata to determine how it should be visualized and analysed.

---

## Data Processing Workflow

1. The user uploads a `.mat` file through the interface.
2. The file is processed directly in the browser using Pyodide.
3. Signal data and metadata are extracted.
4. The data is converted into JSON format.
5. Timestamps are generated using:
   - the initial reference (`tInit_ft`)
   - the sampling period (`Ts_ms`)
6. The processed data is stored and passed to the visualization layer.
7. The user explores the data through charts and UI panels.

---

## Architecture

The application follows a modular Angular architecture.

### Core module (core-m)

Contains the main processing logic:

- JSON data management
- Integration with Pyodide
- Web Worker for background processing

### Features module

Contains UI and interaction logic:

- File upload component
- Signal processing logic
- Left and right panels for navigation and visualization
- Buttons and interaction components

### Frontend

- Angular-based
- Component-oriented architecture
- Clear separation between logic and presentation

---

## Tech Stack

- Angular
- TypeScript
- Pyodide (lightweight configuration)
- Python (executed in browser)
- Web Workers
- JSON
- HTML
- SCSS

---

## Key Highlights

- Processes `.mat` files directly in the browser
- No backend required
- Lightweight Pyodide setup (only required libraries loaded)
- Combines Python and JavaScript environments
- Supports engineering signal analysis
- Uses Web Workers to maintain UI performance
- Modular and scalable frontend structure

---

## Use Cases

- Engineering data analysis
- Signal processing visualization
- MATLAB dataset exploration without external tools
- Rapid prototyping of data-driven web applications

---

## Limitations

The application is designed to work with `.mat` files that follow a specific internal structure.

Files that:
- do not include the required metadata fields
- have unsupported `Type` values
- use a different format

may not be processed correctly.

---

## Future Improvements

- Support for more `.mat` formats
- Additional signal type mappings
- Export to CSV or images
- Enhanced visualization options
- Improved error handling
- UI/UX improvements for large datasets

---
