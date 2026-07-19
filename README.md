# 💻 AI Laptop Recommendation System

An AI-powered laptop recommendation system built using **CrewAI, FastAPI, Python, and a web-based frontend**. The system analyzes a user's academic major, budget, RAM requirements, preferred brand, operating system, and additional preferences to recommend the most suitable laptops from a dataset.

## 🚀 Project Overview

Choosing the right laptop can be difficult because different users have different requirements.

This project uses **AI agents and a laptop dataset** to provide personalized laptop recommendations based on user requirements.

The system:

* Collects user requirements
* Filters laptops from the available dataset
* Uses CrewAI agents to analyze suitable laptops
* Recommends the top 3 laptops
* Explains why each laptop is suitable
* Provides Pros and Cons
* Considers the user's academic or professional workload
* Displays the final recommendations through a web interface

---

## ✨ Features

### 🤖 AI-Powered Recommendations

Uses CrewAI agents to analyze laptop specifications and generate personalized recommendations.

### 🎓 Academic & Professional Recommendations

Recommendations are based on the user's major or workload.

For example:

* **Computer Science** → CPU performance, RAM, SSD, development workloads
* **Graphic Design** → Display quality, processor performance, graphics capability
* **Business Students** → Portability, battery life, and productivity
* **Engineering Students** → Performance, RAM, processor, and software compatibility

### 💰 Budget-Based Filtering

Users can enter their maximum budget and receive laptops within their price range.

### 💾 Hardware Requirements

Users can specify:

* Minimum RAM
* Preferred Brand
* Preferred Operating System
* Additional requirements

### 📊 Dataset Management

The backend provides APIs to:

* Clean the dataset
* View dataset statistics
* Retrieve laptop information

### 🌐 Web Dashboard

A frontend interface allows users to enter their requirements and receive AI-generated laptop recommendations.

---

## 🏗️ Project Architecture

```text
AI Laptop Recommendation System
│
├── Datasets
│   ├── Clean Dataset.csv
│   └── amazon_laptops.csv
│
├── backend
│   ├── main.py
│   ├── crew.py
│   ├── tools.py
│   ├── data_manager.py
│   ├── requirements.txt
│   └── Notebook
│       └── Scraping_Data_From_Amazon.ipynb
│
├── frontend
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── .gitignore
└── README.md
```

---

## 🛠️ Technologies Used

* **Python**
* **CrewAI**
* **FastAPI**
* **Uvicorn**
* **Pandas**
* **Pydantic**
* **Python-dotenv**
* **HTML**
* **CSS**
* **JavaScript**
* **CSV Dataset**
* **Google Gemini API / OpenAI API / NVIDIA API**

---

## 🤖 CrewAI Agents

The project uses two AI agents.

### 1. Laptop Database Specialist

Responsible for:

* Searching the laptop dataset
* Applying user filters
* Finding matching laptops
* Checking laptop specifications
* Returning accurate product information

### 2. Academic & Professional Hardware Advisor

Responsible for:

* Analyzing matching laptops
* Selecting the top 3 recommendations
* Understanding the user's academic or professional requirements
* Explaining hardware suitability
* Providing Pros and Cons
* Creating a final comparison

---

## 🔄 Application Workflow

```text
User
  │
  ▼
Frontend Web Interface
  │
  ▼
FastAPI Backend
  │
  ▼
User Requirements
  │
  ├── Major
  ├── Budget
  ├── RAM
  ├── Brand
  ├── Operating System
  └── Additional Preferences
  │
  ▼
CrewAI Agents
  │
  ├── Database Specialist
  │
  └── Hardware Advisor
  │
  ▼
Laptop Dataset
  │
  ▼
Top 3 Recommendations
  │
  ▼
Personalized AI Recommendation Report
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/lavanya622/Crew_AI_Project_Laptops_Recommend.git
```

Navigate to the project:

```bash
cd Crew_AI_Project_Laptops_Recommend
```

---

### 2. Create and Activate Conda Environment

Create a new environment:

```bash
conda create -n crewai python=3.12
```

Activate it:

```bash
conda activate crewai
```
or
```using this method also create environment```
python -m venv your_create_environment
``` create the new environment```
your_create_environment\Scripts\activate
``` activate```
### 3. Install Backend Dependencies

Navigate to the backend folder:

```bash
cd backend
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## 🔐 Environment Variables

Create a `.env` file in the project root directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key
NVIDIA_API_KEY=your_nvidia_api_key
```
---

## ▶️ Running the Backend

From the `backend` directory, run:

```bash
uvicorn main:app --reload
```

The backend will start at:

```text
http://127.0.0.1:8000
```

You can also access the FastAPI documentation at:

```text
http://127.0.0.1:8000/docs
```

---

## 🌐 Running the Frontend

The frontend files are located inside:

```text
frontend/
```

The FastAPI backend is configured to serve the frontend when the frontend directory is available.

After starting the backend, open:

```text
http://127.0.0.1:8000
```

---

## 🔌 API Endpoints

### Clean Dataset

```http
POST /api/clean
```

Triggers the dataset cleaning process.

### Dataset Statistics

```http
GET /api/stats
```

Returns statistics about the cleaned laptop dataset.

### Get Laptops

```http
GET /api/laptops
```

Returns laptop data from the dataset.

### Get AI Recommendations

```http
POST /api/recommend
```

Generates personalized laptop recommendations based on user requirements.

Example request:

```json
{
  "provider": "gemini",
  "major": "Computer Science",
  "budget": 80000,
  "ram": 16,
  "brand": "Any",
  "os_name": "Windows",
  "details": "Need a laptop for programming, Docker and development"
}
```

---

## 📌 Example Recommendation Scenario

A Computer Science student enters:

* Major: Computer Science
* Budget: ₹80,000
* RAM: 16 GB
* Brand: Any
* OS: Windows
* Additional Requirement: Programming and development

The system searches the dataset and recommends the top 3 suitable laptops based on:

* Processor
* RAM
* Storage
* Operating System
* Price
* Rating
* User requirements

The AI then explains the advantages and disadvantages of each recommendation.

---

## 📁 Dataset

The project uses laptop data collected and processed for recommendation purposes.

The dataset contains information such as:

* Laptop Brand
* Model
* Price
* RAM
* Storage
* Processor
* Operating System
* Rating
* Other laptop specifications

---

## 🔒 Security

API keys are stored in environment variables using a `.env` file.

The `.env` file is excluded from Git using:

```text
.env
```

Never commit API keys or other sensitive credentials to a public GitHub repository.

---

## 🔮 Future Improvements

Possible future enhancements include:

* Real-time laptop price tracking
* Integration with e-commerce APIs
* More AI model providers
* Advanced recommendation ranking
* Laptop comparison feature
* User authentication
* Recommendation history
* Mobile responsive improvements
* Cloud deployment
* Product image integration

---
## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (git checkout -b feature/amazing-feature)
3. Commit your changes (git commit -m 'Add amazing feature')
4. Push to the branch (git push origin feature/amazing-feature)
5. Open a Pull Request

## 👩‍💻 Author

**Lavanya Guntupalli**

 **Github** : [@lavanya622](https://github.com/lavanya622)

AI Laptop Recommendation System built using **CrewAI + FastAPI + Python**.

---

## ⭐ Support

- If you find this project useful, consider giving the repository a ⭐ on GitHub.
