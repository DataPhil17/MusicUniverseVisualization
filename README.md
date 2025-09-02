# Music Universe Visualization 🎵

A Python-based project for analyzing and visualizing music libraries using Spotify playlist data.

## Prerequisites 📋

### Python Version
- Python 3.8 or higher is required

### Required Libraries
```bash
pip install pandas numpy scikit-learn
```

Core dependencies:
- os
- pickle
- io
- zipfile
- unicodedata
- time
- pathlib
- pandas
- numpy
- scikit-learn

## Setup Instructions 🚀

1. Clone this repository:
```bash
git clone https://github.com/DataPhil17/MusicUniverseVisualization.git
cd MusicUniverseVisualization
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Prepare your data:
   - Visit [Exportify](https://exportify.net/)
   - Download a ZIP of your Spotify playlists (including "Liked Songs")
   - Place the exported data in one of these locations:
     - `data/df_combined.parquet`
     - `data/df_combined.pkl`
     - `data/df_combined.csv`
   - Alternatively, set a custom `DATA_PATH` in the code

## Project Structure 📁

```
MusicUniverseVisualization/
│
├── data/                    # Directory for dataset storage
│   └── df_combined.*       # Combined dataset (parquet/pkl/csv)
│
└── artifacts/              # Auto-generated directory for outputs
```

## Running the Code 🏃‍♂️

1. Ensure your data is properly placed in the `data/` directory

2. If using Google Colab:
   - Upload your Spotify playlist ZIP file using `files.upload()`
   - The script will automatically process the uploaded files

3. The script will:
   - Load and process your playlist data
   - Create necessary directories
   - Generate visualizations and analysis

## Data Format 📊

The script expects a combined dataframe with the following structure:
- Playlist information from Spotify
- Track metadata
- Additional features for analysis

## Features 🌟

- Playlist data processing
- Machine learning integration using scikit-learn:
  - Standardization using StandardScaler
  - Similarity calculations using cosine_similarity
  - Classification with LinearSVC and CalibratedClassifierCV
  - Clustering with KMeans
  - Nearest neighbor analysis

## Troubleshooting 🔧

If you encounter issues:
1. Verify Python version (3.8+)
2. Check if all required libraries are installed
3. Ensure data files are in the correct location
4. Verify the data format matches requirements

## Output 📤

The script will create an `artifacts/` directory to store:
- Processed data
- Analysis results
- Visualizations

## Contact 📮

- GitHub: [@DataPhil17](https://github.com/DataPhil17)
