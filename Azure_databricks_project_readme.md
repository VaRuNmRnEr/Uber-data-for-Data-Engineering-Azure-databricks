# 🚖 Uber Real-Time Data Engineering Project

## 📌 Project Overview

This project demonstrates a complete **real-time data engineering pipeline** for Uber ride data using modern cloud technologies such as **Microsoft Azure**, **Azure Databricks**, **Azure Data Lake Storage (ADLS)**, and **PySpark**.

The pipeline is designed to ingest streaming and batch ride data, process it through multiple data layers (Bronze, Silver, and Gold), and prepare analytics-ready datasets for reporting and visualization.

The project follows a scalable **Medallion Architecture** approach and showcases how real-world ride-sharing data can be processed efficiently in a cloud-based environment.

---

# 🏗️ Architecture

The project workflow includes the following stages:

1. **Data Ingestion**
   - Uber ride data is collected in JSON format.
   - Streaming and batch ingestion pipelines are implemented.

2. **Bronze Layer (Raw Data)**
   - Raw data is stored directly into Azure Data Lake Storage.
   - No major transformations are applied.

3. **Silver Layer (Cleaned Data)**
   - Data cleaning and preprocessing are performed.
   - Null handling, schema enforcement, and standardization are applied.

4. **Gold Layer (Analytics Data)**
   - Aggregated and transformed datasets are created.
   - Data becomes ready for dashboards and analytics.

5. **Analytics & Reporting**
   - Processed data can be connected to visualization tools such as Power BI.

---

# ⚙️ Technologies Used

## ☁️ Cloud & Data Engineering
- Microsoft Azure
- Azure Data Lake Storage (ADLS Gen2)
- Azure Databricks
- Apache Spark
- PySpark

## 🛠️ Programming & Frameworks
- Python
- SQL
- Flask (for API and web interface)

## 📊 Data Processing
- Structured Streaming
- Medallion Architecture
- ETL Pipelines

---

# 📂 Project Structure

```bash
Uber_Data_Engineer_Project-main/
│
├── Code_Files/
│   ├── bronze_adls.ipynb
│   ├── ingest.py
│   ├── model.py
│   ├── silver.py
│   └── readme.md
│
├── Data/
│   ├── bulk_rides.json
│   ├── map_cancellation_reasons.json
│   ├── map_cities.json
│   ├── map_payment_methods.json
│   ├── map_ride_statuses.json
│   └── map_vehicle_types.json
│
├── templates/
│   ├── confirmation.html
│   └── home.html
│
├── api.py
├── README.md
├── Uber_Project.svg
└── requirements.txt
```

---

# 🚀 How to Run the Project

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Uber_Data_Engineer_Project.git
cd Uber_Data_Engineer_Project
```

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

## 3️⃣ Configure Azure Services

Set up:
- Azure Storage Account
- ADLS Gen2
- Azure Databricks Workspace

## 4️⃣ Run Data Ingestion

```bash
python Code_Files/ingest.py
```

## 5️⃣ Start API Server

```bash
python api.py
```

---

# 📈 Features

✅ Real-time streaming pipeline

✅ Azure cloud integration

✅ Medallion architecture implementation

✅ Scalable data processing using Spark

✅ Structured ETL workflow

✅ Analytics-ready datasets

---

# 🔐 Future Enhancements

- Kafka integration
- Delta Lake implementation
- Power BI dashboards
- ML-based demand prediction
- Azure Data Factory orchestration

---

# 👨‍💻 Author

**Varun MRN**

M.Tech Student | Data Engineering & AI Enthusiast

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.
