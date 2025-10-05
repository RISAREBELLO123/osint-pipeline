# OSINT Social Media Aggregation Pipeline

An automated Python pipeline for collecting, processing, and analyzing social media data from multiple platforms for Open Source Intelligence (OSINT) purposes.

---

### **Overview**

This project implements a modular OSINT collection system that aggregates data from Twitter, Reddit, GitHub, Instagram, and Quora. The pipeline performs automated text cleaning, language detection, sentiment analysis, and data visualization.

---

### **Features**

- **Multi-platform data collection**: Gathers data from Twitter, Reddit, GitHub, Instagram, and Quora.
- **Automated text preprocessing**: Includes language filtering and text cleaning.
- **Sentiment analysis**: Utilizes the `TextBlob` library.
- **SQLite database storage**: Data is stored in a structured schema for easy access.
- **Automated visualization generation**: Creates charts for analysis.
- **Configurable task scheduling**: Allows for continuous data collection.
- **Modular architecture**: Designed for easy extensibility and adding new data sources.

---

### **Requirements**

- Python 3.9+
- API credentials for all target platforms.
- Required Python packages as listed in `requirements.txt`.

---

### **Installation**

Follow these steps to set up the project locally:

```bash
# Clone the repository
git clone [https://github.com/yourusername/osint-pipeline.git](https://github.com/yourusername/osint-pipeline.git)
cd osint-pipeline

# Create a virtual environment
python -m venv osint_env
source osint_env/bin/activate  # On Windows: osint_env\Scripts\activate

# Install dependencies
pip install -r requirements.txt