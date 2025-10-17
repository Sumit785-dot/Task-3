# Getting Started with YouTube Viewer Intelligence Crawler

Welcome! This guide will get you from zero to your first viewer intelligence report in under 10 minutes.

---

## ⚡ Super Quick Start (3 Commands)

```bash
# 1. Install everything
python setup.py

# 2. Generate sample data (no API needed)
python generate_sample_data.py

# 3. Run the analysis
python main.py
```

**Done!** Check `outputs/viewer_intelligence_report.pdf` for your results.

---

## 📋 Prerequisites

Before you start, make sure you have:

- ✅ **Python 3.8 or higher** installed
- ✅ **pip** (Python package manager)
- ✅ **Internet connection** (for downloading packages)
- ⚪ YouTube API key (optional - can use sample data)

### Check Python Version

```bash
python --version
# Should show: Python 3.8.x or higher
```

If you don't have Python 3.8+, download from [python.org](https://www.python.org/downloads/)

---

## 🚀 Installation (5 minutes)

### Option A: Automated Setup (Recommended)

```bash
# Navigate to project folder
cd viewer_intelligence

# Run setup script
python setup.py
```

This will:
1. ✅ Check Python version
2. ✅ Create directory structure
3. ✅ Install all dependencies
4. ✅ Download spaCy NLP model
5. ✅ Create .env configuration file

### Option B: Manual Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Download spaCy model
python -m spacy download en_core_web_sm

# 3. Create environment file
cp .env.example .env
```

---

## 🔑 API Key Setup (Optional - 2 minutes)

### Do I Need an API Key?

**No!** You can run the pipeline without an API key using:
- Sample generated data
- Cached data from previous runs

**Yes, if you want to:**
- Analyze real YouTube videos
- Collect fresh comments
- Get the most accurate results

### How to Get a YouTube API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select existing)
3. Enable "YouTube Data API v3"
4. Go to Credentials → Create Credentials → API Key
5. Copy the API key

### Add API Key to Project

Edit the `.env` file:

```bash
# Open .env in any text editor
notepad .env  # Windows
nano .env     # Mac/Linux
```

Replace the placeholder:

```
YOUTUBE_API_KEY=AIzaSyC_your_actual_api_key_here
```

Save and close.

---

## 🎮 Running Your First Analysis

### Method 1: With Sample Data (No API Required)

```bash
# Generate sample data
python generate_sample_data.py

# Run pipeline
python main.py
```

This creates 500 sample comments with geographic mentions for testing.

### Method 2: With Real YouTube Data (API Required)

```bash
# Make sure you added your API key to .env
# Then run:
python main.py
```

By default, this analyzes: https://www.youtube.com/watch?v=ggJg6CcKtZE

### Method 3: Custom Video

Edit `main.py` and change the video URL:

```python
# Open main.py
# Find this line:
VIDEO_URL = "https://www.youtube.com/watch?v=ggJg6CcKtZE"

# Change to your video:
VIDEO_URL = "https://www.youtube.com/watch?v=YOUR_VIDEO_ID"

# Save and run:
python main.py
```

---

## 📊 Understanding the Output

### What Gets Generated

After running `python main.py`, you'll get:

```
outputs/
├── viewer_intelligence_report.pdf     ← Main report (open this!)
├── viewer_intelligence_summary.png    ← Visual summary
└── charts/
    ├── top_cities_bar.png            ← Top 10 cities
    ├── top_countries_bar.png         ← Top 15 countries
    ├── language_distribution_pie.png ← Languages
    ├── signal_breakdown.png          ← Data sources
    ├── interactive_map.html          ← City map
    └── choropleth_map.html           ← Country map
```

### The Main Report (PDF)

**`viewer_intelligence_report.pdf`** contains:

1. **Video Information**
   - Title, views, comments analyzed
   - Collection timestamp

2. **Key Findings**
   - Top city and country
   - Total locations identified
   - Data quality metrics

3. **Top 5 Cities Table**
   - City name
   - Estimated viewer percentage
   - Number of mentions
   - Confidence level (High/Medium/Low)

4. **Visualization**
   - Bar chart of top cities

5. **Methodology & Confidence**
   - How data was collected
   - What confidence levels mean
   - Limitations and caveats

### The Visual Summary (PNG)

**`viewer_intelligence_summary.png`** shows:
- Top cities chart
- Language distribution
- Country breakdown

Perfect for presentations or quick sharing!

### Interactive Maps (HTML)

Open in your web browser:

**`interactive_map.html`**
- Interactive world map
- City markers sized by viewer percentage
- Color-coded by confidence level
- Click markers for details

**`choropleth_map.html`**
- Country-level heatmap
- Hover for statistics
- Zoom and pan

---

## 🎯 Interpreting Results

### Confidence Levels Explained

| Level | What It Means | Example |
|-------|---------------|---------|
| **High** | Direct mentions, multiple signals | "Greetings from Tokyo!" (mentioned 10+ times) |
| **Medium** | Country mentions or multiple weak signals | "Love from Japan" (mentioned 5+ times) |
| **Low** | Language-based inference only | Spanish comment → Spain (inferred) |

### Measured vs Inferred

- **Measured**: Direct data from comments
  - "I'm in New York" ← Measured
  - City name detected ← Measured

- **Inferred**: Estimated from indirect signals
  - Spanish language → Spain ← Inferred
  - Posted at 2 AM UTC → Asia ← Inferred

### Reading the Percentages

**Important:** Percentages are **relative estimates**, not absolute viewer counts.

Example:
```
New York: 18.5%
London: 15.2%
Tokyo: 12.3%
```

This means:
- ✅ New York has the most signals
- ✅ London is second
- ✅ Tokyo is third
- ❌ NOT: 18.5% of all viewers are in New York
- ✅ BUT: Among commenters with location signals, New York is most common

---

## 🔧 Common Customizations

### Change Comment Limit

Edit `main.py`:

```python
MAX_COMMENTS = 2000  # Default is 1000
```

**Note:** More comments = better accuracy but uses more API quota

### Use Cached Data

Edit `main.py`:

```python
USE_CACHE = True  # Reuse previously collected data
```

Useful for:
- Testing without using API quota
- Reproducing previous results
- Development and debugging

### Analyze Different Video

```python
VIDEO_URL = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

---

## 🧪 Testing Your Installation

Run the test suite to verify everything works:

```bash
python test_pipeline.py
```

**Expected Output:**
```
================================================================================
YOUTUBE VIEWER INTELLIGENCE CRAWLER - TEST SUITE
================================================================================

TEST 1: Data Collector
✓ Data Collector tests passed

TEST 2: NLP Analyzer
✓ NLP Analyzer tests passed

TEST 3: Intelligence Aggregator
✓ Intelligence Aggregator tests passed

TEST 4: Visualizer
✓ Visualizations created

TEST 5: Report Generator
✓ Report Generator tests passed

TEST 6: Complete Pipeline
✓ Complete Pipeline test passed

================================================================================
TEST SUMMARY
================================================================================
✓ PASS: Data Collector
✓ PASS: NLP Analyzer
✓ PASS: Intelligence Aggregator
✓ PASS: Visualizer
✓ PASS: Report Generator
✓ PASS: Complete Pipeline

Results: 6/6 tests passed

🎉 All tests passed! The pipeline is ready to use.
```

---

## ❓ Troubleshooting

### Issue: "Python not found"

**Solution:** Install Python 3.8+ from [python.org](https://www.python.org/downloads/)

### Issue: "pip not found"

**Solution:**
```bash
python -m ensurepip --upgrade
```

### Issue: "No module named 'googleapiclient'"

**Solution:**
```bash
pip install -r requirements.txt
```

### Issue: "spaCy model 'en_core_web_sm' not found"

**Solution:**
```bash
python -m spacy download en_core_web_sm
```

### Issue: "YouTube API error: quotaExceeded"

**Solution:**
- Wait 24 hours for quota reset, OR
- Use cached data: `USE_CACHE = True` in `main.py`, OR
- Generate sample data: `python generate_sample_data.py`

### Issue: "No cities detected"

**Possible causes:**
- Comments don't mention locations
- Video has few comments
- Comments are in non-English languages without location mentions

**Solution:**
- Try a different video with more comments
- Check that comments were collected: `data/raw/video_data.json`
- Review NLP results: `data/processed/comment_analyses.csv`

---

## 📚 Next Steps

### Learn More

1. **[README.md](README.md)** - Complete documentation
2. **[METHODOLOGY.md](METHODOLOGY.md)** - How it works
3. **[QUICKSTART.md](QUICKSTART.md)** - Quick reference

### Explore the Code

```bash
# View source code
ls src/

# Read module documentation
python
>>> from src import YouTubeDataCollector
>>> help(YouTubeDataCollector)
```

### Customize for Your Needs

- Modify confidence weights in `intelligence_aggregator.py`
- Add new visualization types in `visualizer.py`
- Extend NLP analysis in `nlp_analyzer.py`
- Create custom reports in `report_generator.py`

---

## 💡 Pro Tips

### Tip 1: Start with Sample Data

Before using your API quota, test with sample data:

```bash
python generate_sample_data.py
python main.py
```

### Tip 2: Check Logs for Debugging

```bash
cat pipeline.log  # Mac/Linux
type pipeline.log  # Windows
```

### Tip 3: Analyze Popular Videos

Videos with 1000+ comments give better results:
- More geographic mentions
- More languages
- Higher confidence estimates

### Tip 4: Compare Multiple Videos

Run the pipeline on several videos from the same channel to see geographic trends.

### Tip 5: Export Data for Further Analysis

```python
import pandas as pd

# Load city data
cities = pd.read_csv('data/processed/distribution_cities.csv')

# Filter high confidence only
high_conf = cities[cities['confidence_level'] == 'High']
print(high_conf)
```

---

## 🎓 Understanding the Pipeline

### What Happens When You Run `main.py`

```
Step 1: Data Collection (10-30s)
├── Fetch video metadata from YouTube
├── Collect up to 1000 comments
└── Save to data/raw/video_data.json

Step 2: NLP Analysis (20-40s)
├── Detect language of each comment
├── Extract city and country mentions
├── Geocode locations to coordinates
└── Save to data/processed/comment_analyses.csv

Step 3: Intelligence Aggregation (1-2s)
├── Combine signals with confidence weights
├── Calculate location scores
├── Estimate viewer percentages
└── Save to data/processed/distribution_*.csv

Step 4: Visualization (5-10s)
├── Generate bar charts
├── Create pie charts
├── Build interactive maps
└── Save to outputs/charts/

Step 5: Report Generation (2-5s)
├── Create PDF report
├── Create PNG summary
└── Save to outputs/

Total Time: ~1 minute
```

---

## 🌟 Success Checklist

Before you finish, make sure you can:

- [ ] Run `python setup.py` without errors
- [ ] Run `python test_pipeline.py` with all tests passing
- [ ] Run `python main.py` and get outputs
- [ ] Open `outputs/viewer_intelligence_report.pdf`
- [ ] View `outputs/charts/interactive_map.html` in browser
- [ ] Understand confidence levels (High/Medium/Low)
- [ ] Know the difference between measured and inferred data

---

## 🎉 You're Ready!

Congratulations! You now have a working YouTube viewer intelligence analysis system.

### What You Can Do Now

✅ Analyze any YouTube video's viewer geography  
✅ Generate professional reports  
✅ Create interactive visualizations  
✅ Export data for further analysis  
✅ Understand audience demographics  

### Share Your Results

The PNG summary is perfect for:
- Presentations
- Social media
- Blog posts
- Research papers

---

## 📞 Need Help?

1. Check [README.md](README.md) for detailed documentation
2. Review [METHODOLOGY.md](METHODOLOGY.md) for technical details
3. Run `python test_pipeline.py` to diagnose issues
4. Check `pipeline.log` for error messages

---

**Happy Analyzing! 🚀**

---

**Quick Reference:**

```bash
# Setup
python setup.py

# Generate sample data
python generate_sample_data.py

# Run analysis
python main.py

# Run tests
python test_pipeline.py

# View results
open outputs/viewer_intelligence_report.pdf
```
