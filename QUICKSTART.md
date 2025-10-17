# Quick Start Guide

Get up and running with the YouTube Viewer Intelligence Crawler in 5 minutes.

---

## 🚀 Installation (2 minutes)

### Option 1: Automated Setup (Recommended)

```bash
# Run the setup script
python setup.py
```

This will:
- ✓ Check Python version
- ✓ Create directory structure
- ✓ Install all dependencies
- ✓ Download spaCy model
- ✓ Create .env file

### Option 2: Manual Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm

# Create .env file
cp .env.example .env
```

---

## 🔑 API Key Setup (1 minute)

### Get YouTube API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Create a new project (or select existing)
3. Enable "YouTube Data API v3"
4. Create credentials → API Key
5. Copy the API key

### Add to .env File

Edit `.env` and replace the placeholder:

```bash
YOUTUBE_API_KEY=AIzaSyC_your_actual_api_key_here
```

**Note:** You can skip this step and use cached sample data or yt-dlp fallback.

---

## ▶️ Run the Pipeline (2 minutes)

### Basic Usage

```bash
python main.py
```

This will:
1. Collect video data and comments (1000 max)
2. Analyze language and extract locations
3. Calculate confidence scores
4. Generate visualizations
5. Create PDF and PNG reports

### Expected Output

```
================================================================================
YOUTUBE VIEWER INTELLIGENCE PIPELINE
================================================================================
Video URL: https://www.youtube.com/watch?v=ggJg6CcKtZE
Start time: 2024-01-15 10:30:00

STEP 1: DATA COLLECTION
✓ Data collection complete: 847 comments

STEP 2: NLP ANALYSIS
✓ NLP analysis complete
  - Languages detected: 12
  - Cities mentioned: 45
  - Countries mentioned: 28

STEP 3: INTELLIGENCE AGGREGATION
✓ Intelligence aggregation complete
  - Top city: New York
  - Top country: United States
  - Total signals: 1,234

STEP 4: VISUALIZATION
✓ Visualizations created: 6 charts

STEP 5: REPORT GENERATION
✓ Reports generated:
  - PDF: outputs/viewer_intelligence_report.pdf
  - PNG: outputs/viewer_intelligence_summary.png

PIPELINE COMPLETE
Duration: 45.23 seconds
================================================================================
```

---

## 📊 View Results

### 1. PDF Report

Open `outputs/viewer_intelligence_report.pdf`

Contains:
- Video metadata
- Top 5 cities table
- Key findings
- Methodology notes

### 2. PNG Summary

Open `outputs/viewer_intelligence_summary.png`

Visual summary with:
- Top cities bar chart
- Language distribution
- Country breakdown

### 3. Interactive Maps

Open in browser:
- `outputs/charts/interactive_map.html` - City markers
- `outputs/charts/choropleth_map.html` - Country heatmap

### 4. Data Files

CSV files in `data/processed/`:
- `comment_analyses.csv` - Detailed NLP results
- `distribution_cities.csv` - City estimates
- `distribution_countries.csv` - Country estimates

---

## 🔧 Common Issues

### "No API key found"

**Solution:** Either:
1. Add API key to `.env` file, OR
2. Use cached data: Set `USE_CACHE=True` in `main.py`

### "spaCy model not found"

```bash
python -m spacy download en_core_web_sm
```

### "No comments collected"

**Possible causes:**
- API quota exceeded
- Video has comments disabled
- API key invalid

**Solution:** Use cached sample data or try a different video

---

## ⚙️ Configuration

Edit `main.py` to customize:

```python
# Change target video
VIDEO_URL = "https://www.youtube.com/watch?v=YOUR_VIDEO_ID"

# Adjust comment limit (API quota: 1 comment = 1 unit)
MAX_COMMENTS = 500  # Default: 1000

# Use cached data (avoid API calls)
USE_CACHE = True  # Default: True
```

---

## 📁 Output Structure

```
outputs/
├── viewer_intelligence_report.pdf    ← Main PDF report
├── viewer_intelligence_summary.png   ← Visual summary
└── charts/
    ├── top_cities_bar.png           ← Top 10 cities
    ├── top_countries_bar.png        ← Top 15 countries
    ├── language_distribution_pie.png
    ├── signal_breakdown.png
    ├── interactive_map.html         ← Interactive city map
    └── choropleth_map.html          ← Interactive country map
```

---

## 🎯 Next Steps

### Analyze Different Videos

Change `VIDEO_URL` in `main.py` and run again:

```python
VIDEO_URL = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

### Increase Comment Sample

```python
MAX_COMMENTS = 5000  # Warning: Uses more API quota
```

### Force Fresh Data Collection

```python
USE_CACHE = False  # Will re-fetch from YouTube
```

### Explore Raw Data

```python
import pandas as pd

# Load comment analyses
df = pd.read_csv('data/processed/comment_analyses.csv')

# View language distribution
print(df['language'].value_counts())

# View city mentions
print(df['cities_mentioned'].value_counts())
```

---

## 📚 Learn More

- **Full Documentation:** See `README.md`
- **Methodology:** See README.md → Methodology section
- **Troubleshooting:** See README.md → Troubleshooting section
- **API Limits:** [YouTube API Quota](https://developers.google.com/youtube/v3/getting-started#quota)

---

## 💡 Tips

1. **Save API Quota:** Use `USE_CACHE=True` during development
2. **Better Results:** Analyze videos with 500+ comments
3. **Geographic Videos:** Videos about specific locations work best
4. **Multiple Languages:** Multilingual comments improve country detection
5. **Check Logs:** Review `pipeline.log` for detailed information

---

## ✅ Checklist

- [ ] Python 3.8+ installed
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] spaCy model downloaded (`python -m spacy download en_core_web_sm`)
- [ ] `.env` file created (optional)
- [ ] YouTube API key added (optional)
- [ ] Run `python main.py`
- [ ] Check `outputs/` folder for results

---

**Ready to analyze viewer intelligence! 🎉**

For detailed information, see the full [README.md](README.md).
