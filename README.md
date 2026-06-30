# AutoBiz.AI
Autonomous Business Decision Intelligence System using Machine Learning, Explainable AI, Forecasting, and Multi-Agent Decision Support.
AutoBiz AI – Autonomous Business Decision Intelligence System
Overview

AutoBiz AI is an end-to-end AI-powered business decision intelligence platform developed as the capstone project for Samsung Innovation Campus (SIC) Pakistan 2026.

The system combines Machine Learning, Explainable AI (XAI), Demand Forecasting, and Autonomous AI Agents to transform supply chain data into actionable business insights and recommendations.

Using 180,519 real-world supply chain records, AutoBiz AI predicts delivery risks, forecasts product demand, identifies inventory issues, and generates business alerts with recommended actions.

Key Features
Delivery Risk Prediction using Random Forest
Demand Forecasting using Prophet
Inventory Risk Classification using XGBoost
Explainable AI recommendations for decision support
Autonomous AI agents for fraud, delivery, inventory, and demand monitoring
Interactive Streamlit dashboard
Cloud-backed storage using Turso (libSQL)
Dataset
180,519 supply chain records
118 products analyzed
Historical order, delivery, inventory, and demand information
Machine Learning Models
Random Forest

Predicts late delivery risk.

Accuracy: 69.7%
Precision: 85%
Prophet

Forecasts future demand for individual products.

118 product-level forecasting models
8-week forecasting horizon
XGBoost

Classifies inventory status into:

Safe
Low Risk
Critical
Autonomous AI Agents
Fraud Agent

Detects suspicious business activity.

Delivery Agent

Identifies high-risk deliveries and delays.

Demand Agent

Monitors future product demand trends.

Inventory Agent

Detects inventory shortages and critical stock levels.

Conflict Resolver

Handles overlapping recommendations and prioritizes actions.

Results
Generated 799 business alerts per execution
Identified 215 critical alerts
Discovered operational insights automatically

Example:

First Class shipping showed a 95.3% late delivery rate compared to 38.1% for Standard Class shipping.

System Architecture
Supply Chain Data
        ↓
Data Processing Pipeline
        ↓
Machine Learning Models
(Random Forest, Prophet, XGBoost)
        ↓
Autonomous AI Agents
        ↓
Alert Generation Engine
        ↓
Streamlit Dashboard
        ↓
Business Decision Support
Technology Stack
Languages
Python
Machine Learning
Scikit-learn
XGBoost
Prophet
Data Processing
Pandas
NumPy
Visualization
Streamlit
Plotly
Infrastructure
Turso (libSQL)
Git
GitHub
Project Structure
AutoBiz-AI/

├── agents/
├── modules/
├── tests/
├── models/
├── data/
├── docs/
├── screenshots/
├── app.py
├── init_db.py
├── requirements.txt
└── README.md
Screenshots

Add screenshots of:

Dashboard Overview
Delivery Risk Analysis
Demand Forecasting
Inventory Monitoring
Alert Management
Demo

YouTube Demo:
https://youtu.be/8W3L7aS5qNg

Documentation

Project Report:
Attached

Presentation:
Attached

Team

Developed as a capstone project by a 4-member team under Samsung Innovation Campus (SIC) Pakistan 2026.

Future Improvements
Real-time data streaming
Advanced anomaly detection
API integration
Multi-user support
Cloud deployment automation 
