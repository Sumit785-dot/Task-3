# Methodology Documentation

Detailed technical methodology for the YouTube Viewer Intelligence Crawler.

---

## Table of Contents

1. [Data Collection](#data-collection)
2. [Natural Language Processing](#natural-language-processing)
3. [Geographic Intelligence Extraction](#geographic-intelligence-extraction)
4. [Confidence Scoring System](#confidence-scoring-system)
5. [Aggregation Algorithm](#aggregation-algorithm)
6. [Validation & Quality Control](#validation--quality-control)
7. [Limitations & Biases](#limitations--biases)

---

## Data Collection

### Primary Source: YouTube Data API v3

**Endpoints Used:**
- `videos().list()` - Video metadata
- `commentThreads().list()` - Top-level comments and replies

**Data Points Collected:**

| Field | Type | Purpose |
|-------|------|---------|
| video_id | String | Unique identifier |
| title | String | Context for analysis |
| description | Text | Additional geographic hints |
| view_count | Integer | Audience size metric |
| comment_count | Integer | Engagement metric |
| default_language | String | Primary audience language |
| comment_text | Text | Primary analysis target |
| comment_timestamp | DateTime | Timezone inference |
| author_display_name | String | Username pattern analysis |

**API Quota Considerations:**
- Video metadata: 1 unit per request
- Comments: 1 unit per comment
- Daily quota: 10,000 units (default)
- Strategy: Cache results, use pagination efficiently

### Fallback Source: yt-dlp

Used when API is unavailable or quota exceeded.

**Advantages:**
- No API key required
- No quota limits
- Metadata extraction

**Limitations:**
- Cannot fetch comments reliably
- Slower than API
- May break with YouTube changes

### Data Quality Checks

```python
def validate_comment(comment):
    """Validate comment data quality"""
    checks = [
        len(comment['text']) >= 3,  # Minimum length
        comment['text'].strip() != '',  # Not empty
        'published_at' in comment,  # Has timestamp
        comment['author'] is not None  # Has author
    ]
    return all(checks)
```

---

## Natural Language Processing

### 1. Language Detection

**Library:** `langdetect` (Google's language detection library)

**Algorithm:**
- N-gram based language identification
- Supports 55+ languages
- Probabilistic model

**Implementation:**
```python
def detect_language(text):
    if len(text) < 3:
        return ('unknown', 0.0)
    
    lang = detect(text)  # ISO 639-1 code
    confidence = 0.7 if len(text) > 50 else 0.5
    return (lang, confidence)
```

**Confidence Heuristics:**
- Long text (>50 chars): 0.7
- Short text (3-50 chars): 0.5
- Very short (<3 chars): 0.0

### 2. Named Entity Recognition (NER)

**Library:** spaCy `en_core_web_sm`

**Entity Types Extracted:**
- **GPE** (Geopolitical Entity): Countries, cities, states
- **LOC** (Location): Non-GPE locations, mountain ranges, bodies of water
- **FAC** (Facility): Buildings, airports, highways, bridges

**Model Details:**
- Training data: OntoNotes 5
- Accuracy: ~85% on standard benchmarks
- Speed: ~10,000 words/second

**Example:**
```
Input: "Greetings from New York! I'm in Times Square."
Output: [
    {'text': 'New York', 'label': 'GPE'},
    {'text': 'Times Square', 'label': 'FAC'}
]
```

### 3. Geographic Entity Extraction

**Library:** `geotext`

**Method:** Pattern-based extraction using pre-built databases

**Databases:**
- 5,000+ cities (population > 100,000)
- 250+ countries
- Common variations and abbreviations

**Advantages:**
- Fast (regex-based)
- No ML model required
- High precision for explicit mentions

**Limitations:**
- Misses implicit references
- No disambiguation (e.g., "Paris, Texas" vs "Paris, France")
- Limited to database entries

### 4. Geocoding

**Service:** OpenStreetMap Nominatim (via geopy)

**Process:**
1. Extract location name from comment
2. Query Nominatim API
3. Receive structured address + coordinates
4. Cache result to avoid duplicate queries

**Rate Limiting:**
- 1 request per second (Nominatim policy)
- Implemented with `time.sleep(1)`
- Cache hits avoid API calls

**Example:**
```python
Input: "New York"
Output: {
    'latitude': 40.7128,
    'longitude': -74.0060,
    'formatted_address': 'New York, NY, United States',
    'city': 'New York',
    'country': 'United States'
}
```

---

## Geographic Intelligence Extraction

### Signal Types

#### 1. Direct City Mention (Confidence: 0.9)

**Detection:**
- Geotext pattern match
- spaCy GPE entity with city classification
- Manual patterns: "from [CITY]", "in [CITY]", "[CITY] viewer"

**Example:**
```
"Greetings from Tokyo!" → Tokyo (0.9)
```

#### 2. Geocoded Location (Confidence: 0.85)

**Detection:**
- Successful Nominatim geocoding
- Structured address returned
- Coordinates validated

**Example:**
```
"NYC" → geocode → New York City, NY, USA (0.85)
```

#### 3. Country Mention (Confidence: 0.7)

**Detection:**
- Geotext country match
- spaCy GPE entity with country classification
- ISO country code patterns

**Example:**
```
"Love from India!" → India (0.7)
```

#### 4. Channel Metadata (Confidence: 0.5)

**Detection:**
- Video's `default_language` field
- Video's `default_audio_language` field
- Channel description parsing

**Example:**
```
default_language: 'en-US' → United States (0.5)
```

#### 5. Language Inference (Confidence: 0.3)

**Detection:**
- Comment language detection
- Mapping to most likely country

**Mapping Logic:**
```python
LANGUAGE_TO_COUNTRY = {
    'en': 'United States',  # Most English speakers
    'es': 'Spain',          # European Spanish
    'pt': 'Brazil',         # Brazilian Portuguese
    'zh-cn': 'China',
    'zh-tw': 'Taiwan',
    'ja': 'Japan',
    'ko': 'South Korea',
    # ... etc
}
```

**Limitations:**
- English could be from anywhere
- Spanish from 20+ countries
- Only provides country-level

#### 6. Timezone Hint (Confidence: 0.2)

**Detection:**
- Comment timestamp hour
- Correlation with typical posting times

**Heuristic:**
```python
hour = comment_time.hour (UTC)

# If posted at 2 AM UTC:
# - Could be evening in US West Coast (6 PM PST)
# - Could be morning in Europe (3 AM CET) - unlikely
# - Could be afternoon in Asia (10 AM JST)

# Weak signal, only used in aggregate
```

---

## Confidence Scoring System

### Scoring Formula

For each location, the total score is:

```
total_score = Σ(signal_confidence × signal_count)
```

**Example:**
```
Location: "New York"
- Direct mentions: 15 × 0.9 = 13.5
- Geocoded: 12 × 0.85 = 10.2
- Country mentions (USA): 8 × 0.7 = 5.6
Total Score: 29.3
```

### Confidence Level Classification

```python
def calculate_confidence_level(total_score, mention_count):
    avg_confidence = total_score / mention_count
    
    if avg_confidence >= 0.7 and mention_count >= 3:
        return 'High'
    elif avg_confidence >= 0.5 or mention_count >= 5:
        return 'Medium'
    else:
        return 'Low'
```

**Rationale:**
- **High:** Multiple high-quality signals (direct mentions, geocoding)
- **Medium:** Mix of signals or many low-quality signals
- **Low:** Single weak signal or very few mentions

### Percentage Estimation

```python
# Normalize scores to percentages
total_all_scores = sum(all_location_scores)

for location in locations:
    estimated_percentage = (location.score / total_all_scores) × 100
```

**Important:** These are **relative estimates**, not absolute viewer percentages.

---

## Aggregation Algorithm

### Step-by-Step Process

```
1. FOR each comment:
   a. Detect language → add language_to_country signal
   b. Extract cities → add city_mentioned signals
   c. Extract countries → add country_mentioned signals
   d. Geocode locations → add geocoded_location signals
   e. Analyze timestamp → add timezone_hint signals

2. FOR each location:
   a. Sum all signal scores
   b. Count total mentions
   c. Calculate average confidence
   d. Classify confidence level

3. Normalize scores:
   a. Calculate total score across all locations
   b. Convert each location's score to percentage
   c. Rank by percentage

4. Output top N locations with metadata
```

### Deduplication

**City Name Normalization:**
```python
"NYC" → "New York"
"LA" → "Los Angeles"
"SF" → "San Francisco"
```

**Method:**
- Geocoding provides canonical names
- Cache ensures consistency
- Manual mapping for common abbreviations

### Disambiguation

**Problem:** "Paris" could be Paris, France or Paris, Texas

**Solution:**
1. Geocode with full context if available
2. Use country mentions in same comment
3. Default to most populous location
4. Flag ambiguous cases in metadata

---

## Validation & Quality Control

### Data Quality Metrics

```python
quality_metrics = {
    'total_comments': len(comments),
    'comments_with_locations': count_with_locations,
    'unique_cities': len(unique_cities),
    'unique_countries': len(unique_countries),
    'avg_signals_per_location': avg_signals,
    'high_confidence_locations': count_high_confidence,
    'geocoding_success_rate': geocoded / attempted
}
```

### Validation Checks

1. **Sanity Checks:**
   - Total percentage ≈ 100%
   - No negative scores
   - All locations have at least 1 signal

2. **Consistency Checks:**
   - City-country alignment (NYC → USA)
   - Language-country alignment (Japanese → Japan likely)

3. **Outlier Detection:**
   - Flag locations with single mention but high score
   - Flag unusual language-location combinations

### Error Handling

```python
try:
    geocoded = geocode_location(city)
except GeocoderTimedOut:
    # Retry with exponential backoff
    retry_with_backoff()
except GeocoderServiceError:
    # Skip this location, log error
    log_error(city)
```

---

## Limitations & Biases

### Sampling Bias

**Issue:** Only commenters are analyzed, not all viewers

**Impact:**
- Commenters ≈ 1-5% of viewers
- More engaged users
- May skew toward certain demographics

**Mitigation:**
- Acknowledge in all reports
- Use large sample sizes (500+ comments)
- Compare with other data sources when available

### Geographic Mention Bias

**Issue:** Mentioning a location ≠ being in that location

**Examples:**
- "I wish I was in Hawaii" (not in Hawaii)
- "Reminds me of Paris" (not in Paris)
- "Going to Tokyo next week" (not in Tokyo yet)

**Mitigation:**
- Use context patterns ("from", "in", "here in")
- Lower confidence for ambiguous mentions
- Aggregate multiple signals

### Language Ambiguity

**Issue:** Language doesn't uniquely identify location

**Examples:**
- English: USA, UK, Canada, Australia, India, etc.
- Spanish: Spain, Mexico, Argentina, Colombia, etc.
- Arabic: 20+ countries

**Mitigation:**
- Use language as low-confidence signal only
- Combine with other signals
- Report uncertainty

### Temporal Bias

**Issue:** Comments from different time periods

**Impact:**
- Audience may have changed over time
- Viral moments may skew geography
- Recent comments may differ from old comments

**Mitigation:**
- Report collection date range
- Option to filter by date
- Note temporal limitations

### Platform Bias

**Issue:** YouTube user demographics

**Impact:**
- Skews toward younger users
- Varies by country (YouTube blocked in some regions)
- Mobile vs desktop usage patterns

**Mitigation:**
- Acknowledge platform-specific limitations
- Compare with known YouTube demographics
- Use for relative comparisons, not absolute measures

### Technical Limitations

1. **API Quota:** Limited to 10,000 units/day
2. **Geocoding Rate Limits:** 1 request/second
3. **NER Accuracy:** ~85% on standard benchmarks
4. **Language Detection:** Less accurate on short text
5. **Cache Staleness:** Cached data may be outdated

---

## Statistical Significance

### Minimum Sample Size

**Recommendation:** 500+ comments for reliable estimates

**Rationale:**
- Central Limit Theorem applies
- Reduces impact of outliers
- Allows for stratification

### Confidence Intervals

Not currently implemented, but could be added:

```python
# Bootstrap confidence interval
def bootstrap_ci(data, n_iterations=1000, ci=0.95):
    estimates = []
    for _ in range(n_iterations):
        sample = resample(data)
        estimate = calculate_distribution(sample)
        estimates.append(estimate)
    
    lower = np.percentile(estimates, (1-ci)/2 * 100)
    upper = np.percentile(estimates, (1+ci)/2 * 100)
    return (lower, upper)
```

---

## Future Improvements

1. **Machine Learning:**
   - Train custom NER model on YouTube comments
   - Learn location patterns specific to video content
   - Predict viewer location from username patterns

2. **Multi-Language Support:**
   - NER models for Spanish, French, German, etc.
   - Language-specific geocoding
   - Cross-lingual entity linking

3. **Temporal Analysis:**
   - Track geographic shifts over time
   - Identify viral spread patterns
   - Correlate with external events

4. **Validation:**
   - Compare with YouTube Analytics (when available)
   - Cross-validate with other OSINT tools
   - A/B testing on videos with known demographics

5. **Advanced Signals:**
   - Profile picture EXIF data
   - Username linguistic patterns
   - Channel subscription overlap analysis
   - Related video audience analysis

---

## References

- **YouTube Data API v3:** https://developers.google.com/youtube/v3
- **spaCy NER:** https://spacy.io/usage/linguistic-features#named-entities
- **langdetect:** https://github.com/Mimino666/langdetect
- **geotext:** https://github.com/elyase/geotext
- **Nominatim:** https://nominatim.org/release-docs/latest/
- **OntoNotes 5:** https://catalog.ldc.upenn.edu/LDC2013T19

---

**Last Updated:** 2024-01-15
**Version:** 1.0.0
