# 🔍 ReviewVision: Multi-Modal E-Commerce Sentiment Analysis

**A production-ready sentiment analysis system combining Amazon reviews, YouTube comments, and AWS image quality analysis with Neo4j graph database.**

![Project Overview](data/processed/01_project_overview_FINAL.png)

---

## 🎯 Key Findings

- **Amazon reviews are +27pp more positive than YouTube** across all categories
- **Fashion shows highest platform divergence** (+39pp gap)  
- **Image quality shows weak but significant correlation** (r=0.214, p<0.001)
- **Analyzed 42K+ reviews, 1,703 images, 36 products**

---

## 📊 Project Architecture
```
Data Collection → Balancing → VADER NLP → AWS Rekognition → Neo4j Graph
   (Kaggle +        (21K per    (42K texts    (1,703 images   (1,245 nodes
   YouTube API)     platform)    analyzed)      quality scored) 3,936 edges)
```

---

## 🛠️ Tech Stack

- **Cloud:** AWS S3, Rekognition
- **NLP:** VADER Sentiment Analysis  
- **Graph DB:** Neo4j
- **Processing:** Python, Pandas, NumPy, SciPy, Boto3
- **Visualization:** Matplotlib, Seaborn
- **APIs:** YouTube Data API v3
- **Web Scraping:** Selenium (Amazon product images)

---

## 📁 Project Structure
```
reviewvision/
├── data/
│   ├── processed/          # Visualizations & cleaned data
│   └── README.md          # Data documentation
├── scripts/
│   ├── scraping/          # YouTube comments & Amazon image scrapers
│   ├── sentiment/         # VADER analysis
│   ├── aws/              # Rekognition scripts  
│   ├── neo4j/            # Graph database scripts
│   └── visualization/    # Chart generation
├── results/
│   └── FINAL_VISUALS/    # 6-page analysis
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🔬 Research Questions

### Q1: Platform Comparison
**Do Amazon reviews match YouTube sentiment?**
- ❌ No - Amazon consistently +27pp more positive
- Fashion shows biggest gap (+39pp)
- Electronics smallest gap (+1.6pp)

### Q2: VADER Consistency  
**Is sentiment analysis consistent across platforms?**
- ✅ Yes - VADER reliable (Amazon 80.4% pos, YouTube 55.4% pos)
- Significant platform bias detected

### Q3: Image Quality Impact
**Does image quality influence sentiment?**
- ⚠️ Weak positive correlation (r=0.214, p<0.001)
- Fashion has highest quality (21.7) AND positive rate (90.9%)
- Food has most images (613) with strong sentiment

---

## 📈 Visualizations

### Platform Comparison
![Platform Comparison](data/processed/02_platform_comparison_FINAL.png)

### VADER Consistency
![VADER Analysis](data/processed/03_vader_consistency_FINAL.png)

### Image Quality Analysis
![Image Quality](data/processed/04_image_quality_FINAL.png)

### Neo4j Graph Database
![Neo4j Graph](data/processed/06_neo4j_graphs_FINAL.png)

---

## 🚀 Quick Start
```bash
# Clone repo
git clone https://github.com/YOUR_USERNAME/reviewvision.git
cd reviewvision

# Install dependencies
pip install -r requirements.txt

# Configure AWS credentials
aws configure

# Run full analysis pipeline
python scripts/run_analysis.py
```

---

## 💼 Business Applications

1. **📸 Invest in product photography**  
   Higher quality → better sentiment (esp. Food & Beauty)

2. **🎯 Platform-specific strategy**  
   Amazon buyers more positive - YouTube needs educational content

3. **👗 Fashion YouTube strategy**  
   Biggest gap (+39pp) - bridging needs influencer content

4. **📱 Electronics: focus on specs**  
   Smallest gap (+1.6pp) - performance beats visuals

---

## 📊 Dataset Details

- **Amazon Reviews:** 21,026 (Kaggle datasets - balanced by category)
- **YouTube Comments:** 21,026 (YouTube API v3 - scraped from product review videos)  
- **Product Images:** 1,703 (Scraped from Amazon + AWS Rekognition analyzed)
- **Categories:** Beauty, Electronics, Fashion, Food (balanced)
- **Products:** 36 real products tracked across platforms

**Data Collection Methods:**
- Amazon reviews: Kaggle public datasets
- YouTube comments: YouTube Data API v3 (25K comments scraped)
- Product images: Selenium web scraping from Amazon listings
- Image storage: AWS S3 (us-east-1)
- Image analysis: AWS Rekognition

---

## 🏆 Technical Achievements

✅ Multi-modal data integration (text + image + video)  
✅ AWS cloud infrastructure (S3, Rekognition)  
✅ Graph database with 1,245 nodes, 3,936 relationships  
✅ Perfectly balanced cross-platform dataset (21K each)  
✅ Statistical significance testing (p<0.001)  
✅ Production-ready visualizations (6 comprehensive pages)  
✅ Web scraping pipeline (YouTube comments + Amazon images)

---

## 🔧 Installation

### Prerequisites
- Python 3.9+
- Neo4j 4.0+
- AWS Account (for S3 & Rekognition)
- YouTube API Key
- Chrome/ChromeDriver (for Selenium)

### Setup
```bash
# Install Python dependencies
pip install pandas numpy scipy matplotlib seaborn
pip install vaderSentiment boto3 neo4j selenium
pip install google-api-python-client youtube-transcript-api

# Configure AWS
aws configure

# Start Neo4j
neo4j start
```

---

## 📝 License

MIT License

---

## 👤 Author

**Safae Ouâllal**  
Data Scientist | Multi-Modal Analytics Specialist  

💼 [LinkedIn](https://www.linkedin.com/in/safae-ouâllal-795431298)  
⭐ [GitHub](https://github.com/YOUR_USERNAME)

---

## 🙏 Acknowledgments

- **Kaggle** for Amazon review datasets (142K reviews)
- **YouTube Data API** for comment extraction (25K comments)
- **AWS** for S3 storage and Rekognition image analysis (1,703 images)
- **Neo4j** for graph database capabilities
- **VADER** sentiment analysis library

---

**⭐ Star this repo if you found it helpful!**
