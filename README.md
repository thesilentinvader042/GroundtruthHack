# 📊 **H-001 | The Automated Insight Engine**
### **GroundTruth AI Hackathon — Data Engineering & Analytics Track**

## 📘 **Project Overview**
Modern AdTech platforms generate massive volumes of data every day — ad events, clickstreams, footfall logs, and external signals like weather. Account Managers currently handle this load by manually downloading CSVs, stitching dashboards, and preparing weekly performance reports.  
This process is slow, repetitive, and error‑prone.

**The Automated Insight Engine** automates the workflow:

> Data Ingestion → Transformation → KPI Computation → LLM Insights → PPTX & PDF Reporting

The system converts raw multi-source data into executive-ready visual reports, complete with charts and LLM-generated insights — all with zero manual intervention.


## 🧠 Key Features
- Multi-source ingestion (CSV, SQL)  
- Automated KPI calculations  
- Z-score anomaly detection  
- Insight generation using LLMs with JSON schema validation  
- PPTX report creation + automatic PDF export  
- Multi-account batching + merged final PDF  
- Config-driven & Dockerized pipeline  


## 🛠 Tech Stack
- Python 3.10+  
- Pandas, NumPy  
- Matplotlib  
- python-pptx  
- OpenAI API  
- PyPDF2  
- YAML  
- Docker  


## 📂 Project Structure
```
groundtruth-report/
├── README.md
├── config.yaml
├── requirements.txt
├── Dockerfile
├── run.sh
├── data/
│   └── sample_events.csv
├── src/
│   ├── ingest.py
│   ├── transform.py
│   ├── charts.py
│   ├── insights.py
│   ├── report_builder.py
│   ├── run_pipeline.py
│   └── utils.py
└── out/
    ├── report-<acct>.pptx
    ├── report-<acct>.pdf
    └── report_all_accounts.pdf
```

## ▶️ Quick Start
### Install Dependencies
```
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Generate Sample Data
```
python create_sample_data.py --out data/sample_events.csv
```

### Run Pipeline
```
export OPENAI_API_KEY="your_api_key"
python src/run_pipeline.py --data data/sample_events.csv --out out
```

### View Output
- report-<account>.pptx  
- report-<account>.pdf  
- report_all_accounts.pdf  
- Logs, charts, LLM cache  


## 🐳 Docker Usage
### Build Image
```
docker build -t automated-insight-engine .
```

### Run
```
docker run --rm -e OPENAI_API_KEY="your_api_key" -v $(pwd)/out:/app/out automated-insight-engine
```


## 🔧 Configuration (`config.yaml`)
```
llm:
  model: "gpt-4o-mini"
  temperature: 0.1

pipeline:
  batch_by_account: true
  llm_cache_path: "out/llm_cache.json"
  anomaly_z_threshold: 2.5
  output_pdf_merge: true
  log_file: "out/pipeline.log"
```

## 🧪 Testing
```
pytest -q
```

## 🏁 Final Deliverables
- Automated PPTX & PDF reports  
- AI-generated insights  
- Multi-account batching  
- Fully reproducible Docker pipeline 
