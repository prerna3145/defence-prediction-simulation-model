# Nuclear Fallout Simulator

Educational simulation tool for analyzing nuclear weapon effects in the Delhi region.

## Requirements

- Python 3.11+
- Kivy framework
- Internet connection (for map tiles)

## Installation

### Option 1: Automatic Setup
```bash
python setup.py
```

### Option 2: Manual Setup
```bash
pip install kivy requests geopy numpy
```

## Usage

```bash
python main.py
```

## Setup Notes

- Run `setup.py` first to verify all dependencies and files
- The setup script checks Python version, installs packages, and runs basic tests
- Internet connection required for map tile downloads
- First run may take time to download Delhi map tiles

## Features

- Nuclear yield calculations (1-50,000 kt)
- Blast damage radius estimation
- Radioactive fallout modeling
- Population casualty estimates
- Interactive Delhi map with 32+ locations
- Real-time plume visualization

## Input Parameters

- Weapon yield (kilotons)
- Wind speed and direction
- Burst height (ground/airburst)
- Target location
- Population density

## Files

- `main.py` - Main application
- `wseg_core.py` - Nuclear physics calculations
- `plume_model.py` - Casualty modeling
- `map_widget.py` - Delhi map integration
- `delhi_locations.py` - Location database
- `download_tiles.py` - Map tile downloader

## Note

This is educational software for academic research purposes only. 