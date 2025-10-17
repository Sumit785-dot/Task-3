# Screen Recording Script - AARTECH Challenge

## 🎬 Recording Setup

**Duration:** 3-5 minutes  
**Tool:** OBS Studio / Xbox Game Bar / Loom  
**Resolution:** 1920x1080 (Full HD)  
**Audio:** Clear microphone (explain as you go)

---

## 📝 Script Timeline

### **[0:00 - 0:30] Introduction**

**Say:**
> "Hello! I'm [Your Name], and this is my submission for the AARTECH Internship Challenge, Option C - Viewer Intelligence Crawler. I've built a research-grade pipeline that analyzes YouTube video comments to estimate viewer geography at city-level granularity."

**Show:**
- Open File Explorer showing project folder
- Briefly show folder structure
- Open README.md in text editor (scroll quickly)

---

### **[0:30 - 1:30] Setup & Installation**

**Say:**
> "Let me show you how to set up the project. It's fully reproducible with just a few commands."

**Type & Execute:**
```bash
# Open PowerShell/Terminal in project directory
cd viewer_intelligence

# Show requirements
cat requirements.txt

# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm
```

**Say:**
> "All dependencies are now installed. The project uses YouTube Data API, spaCy for NLP, and various visualization libraries."

---

### **[1:30 - 3:30] Running the Pipeline**

**Say:**
> "Now let's run the complete pipeline. It will prompt me for a YouTube video URL."

**Type & Execute:**
```bash
python main.py
```

**When prompted:**
```
Enter YouTube video URL: https://www.youtube.com/watch?v=ggJg6CcKtZE
```

**Say:**
> "The pipeline is now running through five steps:
> 1. Data collection from YouTube
> 2. NLP analysis with language detection and entity recognition
> 3. Intelligence aggregation with confidence scoring
> 4. Visualization generation
> 5. Report creation"

**Show:**
- Terminal output scrolling
- Point out key log messages:
  - "Data collection complete: X comments"
  - "NLP analysis complete"
  - "Top city: [City Name]"
  - "Visualizations created"
  - "Reports generated"

---

### **[3:30 - 4:30] Reviewing Outputs**

**Say:**
> "The pipeline has completed successfully. Let me show you the outputs."

**Open & Show:**

1. **PDF Report** (10 seconds)
   ```bash
   # Open in default PDF viewer
   outputs/viewer_intelligence_report.pdf
   ```
   **Say:** "Here's the 1-page PDF summary with city distribution, confidence levels, and methodology."

2. **PNG Summary** (10 seconds)
   ```bash
   outputs/viewer_intelligence_summary.png
   ```
   **Say:** "This is the visual summary combining multiple charts."

3. **Interactive Map** (15 seconds)
   ```bash
   # Open in browser
   outputs/charts/interactive_map.html
   ```
   **Say:** "This is an interactive Folium map showing detected viewer locations. You can zoom and click on markers."
   - Zoom in/out
   - Click a marker to show popup

4. **Charts Folder** (10 seconds)
   ```bash
   ls outputs/charts/
   ```
   **Say:** "We have 6 different visualizations including bar charts, pie charts, and maps."

5. **Data Files** (10 seconds)
   ```bash
   ls data/processed/
   cat data/processed/distribution_cities.csv | head
   ```
   **Say:** "All data is exported to CSV files with confidence scores for further analysis."

---

### **[4:30 - 5:00] Code Walkthrough**

**Say:**
> "Let me quickly show you the code structure."

**Open in VS Code/Editor:**

1. **main.py** (15 seconds)
   - Scroll to show pipeline structure
   - Point out the 5 steps

**Say:**
> "The main pipeline orchestrates five modules: data collection, NLP analysis, intelligence aggregation, visualization, and reporting."

2. **intelligence_aggregator.py** (10 seconds)
   - Show confidence scoring system
   - Point out the confidence weights

**Say:**
> "Here's the custom confidence scoring algorithm that distinguishes between measured and inferred data."

---

### **[5:00 - 5:30] Conclusion**

**Say:**
> "To summarize, this project delivers:
> - A fully reproducible pipeline
> - Multi-source data collection with fallback
> - Advanced NLP with confidence scoring
> - Professional visualizations and reports
> - Clear distinction between measured and inferred data
> 
> All code, documentation, and outputs are included in the submission. Thank you for watching!"

**Show:**
- Quick scroll through README.md
- Show SUBMISSION_GUIDE.md
- End with project folder view

---

## 🎯 Key Points to Emphasize

### Technical Excellence:
- ✅ Multi-source data (API + yt-dlp fallback)
- ✅ Advanced NLP (spaCy, langdetect, geotext)
- ✅ Confidence scoring system
- ✅ 6 types of visualizations

### Reproducibility:
- ✅ Single command execution
- ✅ Works without API (cached data)
- ✅ All dependencies listed
- ✅ Comprehensive documentation

### Deliverables:
- ✅ 1-page PDF summary
- ✅ 1-page PNG summary
- ✅ Interactive visualizations
- ✅ Measured vs inferred labeling
- ✅ Confidence levels on all estimates

---

## 💡 Recording Tips

### Before Recording:
1. **Close unnecessary applications**
2. **Clear desktop clutter**
3. **Test microphone audio**
4. **Practice the script once**
5. **Have commands ready in a text file**

### During Recording:
1. **Speak clearly and at moderate pace**
2. **Explain what you're doing**
3. **Show, don't just tell**
4. **Keep cursor movements smooth**
5. **Pause briefly between sections**

### After Recording:
1. **Watch the entire recording**
2. **Check audio quality**
3. **Verify all outputs are visible**
4. **Ensure duration is 3-5 minutes**
5. **Export in MP4 format**

---

## 🎥 Alternative: Quick Demo (If Short on Time)

### **2-Minute Version:**

**[0:00-0:20] Intro + Show Folder**
- Quick intro
- Show project structure

**[0:20-1:00] Run Pipeline**
- Execute `python main.py`
- Show terminal output

**[1:00-1:40] Show Outputs**
- PDF report (15 sec)
- Interactive map (15 sec)
- Charts folder (10 sec)

**[1:40-2:00] Conclusion**
- Summarize features
- Thank you

---

## 📋 Pre-Recording Checklist

- [ ] Project folder is clean and organized
- [ ] All outputs are generated
- [ ] Terminal/PowerShell is ready
- [ ] Browser is open for HTML files
- [ ] PDF viewer is ready
- [ ] Microphone is tested
- [ ] Recording software is configured
- [ ] Script is reviewed
- [ ] Commands are prepared
- [ ] Desktop is clean

---

## 🎬 Recording Software Setup

### **Option 1: OBS Studio (Recommended)**
1. Download: https://obsproject.com/
2. Settings:
   - Output: MP4, 1920x1080, 30fps
   - Audio: Desktop + Microphone
3. Scene: Full screen capture

### **Option 2: Xbox Game Bar (Windows)**
1. Press `Win + G`
2. Click record button
3. Press `Win + Alt + R` to stop

### **Option 3: Loom (Online)**
1. Visit: https://www.loom.com/
2. Install extension
3. Record screen + camera + mic

---

## 🚀 You're Ready to Record!

**Remember:**
- Be confident and clear
- Show the working product
- Explain key features
- Keep it concise (3-5 min)
- Have fun with it!

**Good luck! 🎥**
