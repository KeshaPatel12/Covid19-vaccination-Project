# Covid19-vaccination-Project
A Python-based project for planning and scheduling a COVID-19 vaccination drive using PERT and CPM techniques, including critical path analysis, activity scheduling, cost optimization and vaccination time estimation.
# COVID-19 Vaccination Drive – Project Planning and Optimization

## 📌 Project Overview

This project focuses on planning and scheduling a COVID-19 vaccination drive using project management techniques such as **Program Evaluation and Review Technique (PERT)** and **Critical Path Method (CPM)**.

The objective is to organise vaccination activities, estimate project completion time, identify critical activities and understand how resources and costs can be managed efficiently.

## 🎯 Project Objectives

- Estimate the expected duration of different vaccination activities.
- Calculate activity variance using PERT.
- Identify the critical path of the vaccination project.
- Calculate Early Start (ES), Early Finish (EF), Late Start (LS) and Late Finish (LF).
- Calculate total float for each activity.
- Analyse project crashing and crash costs.
- Estimate the time required to vaccinate a given number of people based on available vaccination centres and stations.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NetworkX
- Matplotlib

## 📊 Methodology

### 1. PERT Analysis

PERT is used to estimate activity durations based on three time estimates:

- Optimistic Time
- Most Likely Time
- Pessimistic Time

Expected duration is calculated using:

Expected Time = (Optimistic + 4 × Most Likely + Pessimistic) / 6

Activity variance is also calculated to understand uncertainty in project duration.

### 2. CPM Analysis

The Critical Path Method is used to identify the sequence of activities that determines the overall project completion time.

The project calculates:

- Early Start (ES)
- Early Finish (EF)
- Late Start (LS)
- Late Finish (LF)
- Total Float

### 3. Network Diagram

NetworkX and Matplotlib are used to create a project network diagram showing activity dependencies and the critical path.

### 4. Project Crashing

Crash slope is calculated to understand the additional cost associated with reducing the duration of project activities.

Crash Slope = (Crash Cost - Normal Cost) / (Normal Time - Crash Time)

### 5. Vaccination Time Calculator

A Python function estimates the time required to vaccinate people based on:

- Number of people
- Number of health centres
- Vaccination time per person
- Number of vaccination stations per centre

## 📁 Project Structure

```text
covid-19-vaccination-project-management/
│
├── covid_project.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook.
3. Install the required Python libraries.
4. Run the notebook cells in sequence.
5. Explore the calculations, network diagram and vaccination time estimation.

## 📦 Installation

```bash
pip install numpy networkx matplotlib
```

## 🔮 Future Improvements

- Add an interactive dashboard for project monitoring.
- Include real-time vaccination progress tracking.
- Improve resource allocation and scheduling.
- Add visual comparisons of normal and crashed project schedules.

## 👩‍💻 Author

**Kesha Patel**

Data Science | Python | Project Planning & Optimization

---

*An academic project exploring project scheduling, critical path analysis and resource planning through Python.*
