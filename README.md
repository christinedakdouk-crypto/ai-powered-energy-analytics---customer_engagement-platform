# ai-powered-energy-analytics-&-customer_engagement-platform
AI-powered energy analytics platform combining machine learning, real-world data, and full-stack web development.
AI-Powered Energy Analytics & Customer Engagement Platform

An AI-powered analytics and customer engagement platform built for a private electricity provider in Lebanon as part of an industry internship project with NXTTRN.

The platform transforms operational electricity records, including monthly meter readings, billing, and payment data, into analytics dashboards, forecasting tools, energy loss analysis, customer insights, and a natural language assistant for administrators and subscribers.

Overview

Electricity providers in Lebanon often rely on manually recorded monthly meter readings rather than continuous smart meter telemetry.

This project was designed around that reality.

Instead of assuming continuous measurements, the platform works with the latest available provider readings and clearly communicates the measurement period behind every figure.

The system was developed through four main phases:

1. Analysis and Documentation
2. Web Interface Development
3. Backend, Database, and AI Development
4. Real World Data Integration

Key Features

Administrator Application

The administrator dashboard provides:

* Executive performance dashboard
* Consumption analytics
* Revenue and payment analysis
* Energy loss attribution
* Accounts requiring field investigation
* Demand forecasting
* Customer segmentation
* Anomaly detection
* Customer management
* Report generation
* PDF and Excel exports
* Payment receipts

The platform presents measured evidence rather than unsupported conclusions.

Field investigation recommendations display measured evidence together with possible operational explanations such as replaced meters, empty properties, appliance repairs, and generator phase imbalance.

Customer Portal

Customers can access:

* Consumption information
* Bills
* Payment history
* Recommendations
* Alerts
* Account information
* Natural language assistant

The platform separates energy consumption from billing rates, making bill changes easier to understand.

Because the underlying provider data is monthly, the interface does not fabricate daily consumption values from two monthly measurements.

AI and Machine Learning

The platform integrates several analytical and machine learning components.

Demand Forecasting

Model: SARIMA

Used to estimate future electricity demand based on historical consumption patterns.

The model was evaluated using an 8 week rolling back test and compared against baseline approaches.

The measured forecasting accuracy was 34.4%, so the system explicitly communicates this limitation instead of presenting the forecast as highly reliable.

Anomaly Detection

Model: Isolation Forest

Used to identify unusual consumption and operational patterns that may require further investigation.

Customer Segmentation

Model: K Means Clustering

Used to group customers according to observed consumption and account characteristics.

Recommendations and Alerts

A rule based engine generates customer recommendations and operational alerts using measured account information.

Payment Risk Scoring

The system evaluates payment related risk using explainable scoring logic.

During evaluation, the rules based approach was compared with an Isolation Forest model using the same budget and labelled sample.

The rules based approach was selected for deployment because it produced more useful results for the evaluated task.

Natural Language Question Interface

The platform includes a question answering interface that allows administrators and customers to ask questions about available records.

The assistant:

* Supports English and Arabic
* Supports RTL Arabic interfaces
* Retrieves relevant records
* Generates SQL queries when appropriate
* Returns answers in plain language
* Identifies the source of numerical figures
* Refuses questions when the required data is unavailable instead of guessing

The system covers 25 supported question subjects, with some intentionally refused when the available dataset cannot provide a reliable answer.

Real World Data Results

The system was tested using 18 months of the provider’s operational records.

Dataset

Metric	Value
Data files	14
Integrated rows	71,589
Generators	7
Neighbourhoods	12
Hourly telemetry records	48,013
Subscribers	300
Observation period	18 months

Energy Analysis

Metric	Value
Delivered electricity	1,692,359 kWh
Billed electricity	1,528,621 kWh
Difference	163,739 kWh
Attributed loss	9.7%

The measured difference between delivered and billed electricity was 163,739 kWh, representing approximately 9.7% of delivered electricity.

The project attributed the measured loss using the available operational records rather than treating the unexplained portion as a definitive conclusion about individual customers.

Field Investigation Analysis

The platform identified 38 of 300 subscriber accounts for potential field investigation based on predefined thresholds.

The system also identified generator level issues, including phase imbalance, where operational investigation could be more appropriate than immediately focusing on individual subscriber accounts.

The goal is to provide evidence for investigation rather than make accusations or unsupported conclusions.

Technology Stack

Frontend

* React
* TypeScript
* Tailwind CSS
* Chart.js

Backend

* Python
* FastAPI
* SQLAlchemy

Database

* PostgreSQL

Authentication and Security

* JWT
* bcrypt
* Role Based Access Control
* Single use password reset tokens

AI and Machine Learning

* SARIMA
* Isolation Forest
* K Means
* Rule based systems
* Retrieval and SQL based question answering

Testing and Development

* Python testing
* End to end API assertions
* GitHub
* GitHub Project Board

Deployment

* Vercel
* Render

System Architecture

The platform follows a three tier architecture.

Presentation Layer
        │
        ├── React Customer Portal
        └── React Administrator Application
        │
        ▼
Application Layer
        │
        └── FastAPI REST API
             62 REST Endpoints
             Authentication
             Billing
             Analytics
             AI
             Reporting
             Chatbot
        │
        ▼
Data Layer
        │
        └── PostgreSQL
             Billing
             Payments
             Alerts
             Forecasts
             Chat Logs
             Operational Records

The backend exposes 62 REST endpoints covering authentication, billing, analytics, AI functionality, reporting, and related services.

Data Pipeline and Reproducibility

The data pipeline includes documented cleaning and transformation decisions to improve reproducibility.

The system was designed so that:

* Running the loading process twice produces identical row counts.
* Loss calculations remain reproducible.
* Data provenance distinguishes provider records from computed or project seeded records.
* Placeholder data can be removed before handover.
* Automated tests verify the placeholder data purge.

The original provider dataset is not included in this public repository because it contains proprietary business data.

A seeding mechanism is provided so the application can still be demonstrated without exposing the original dataset.

Testing and Quality

The delivered system includes 279 end to end assertions covering the API interfaces used by the applications.

Testing includes:

* API endpoint validation
* Authentication flows
* Data loading
* Placeholder data handling
* AI component evaluation
* Baseline comparisons
* Reporting functionality
* Data consistency checks

Each major model or analytical component is evaluated against an appropriate baseline where applicable.

Design Principles

Every Figure Is a Claim

Numerical outputs are treated as claims that must be traceable to available records.

Say What You Don’t Know

When the available data cannot answer a question reliably, the system communicates the limitation rather than generating a speculative answer.

Verify by Hand

Automated results were manually reviewed during development to identify issues such as incorrect measurement windows, implausible usage alerts, and incorrect balance calculations.

Evidence, Not Verdicts

Operational recommendations are presented as evidence requiring investigation rather than definitive accusations.

Localization and Accessibility

The platform supports:

* 7 languages
* Full Arabic RTL interface
* Saved language preferences
* Responsive layouts
* Mobile, tablet, and desktop interfaces
* Light and dark themes

The system contains 24 screens across the customer and administrator applications.

Security

The platform implements:

* JWT authentication
* bcrypt password hashing
* Role Based Access Control
* Customer ID linked registration
* Single use password reset tokens
* Server side authorization enforcement

Reports

The administrator application provides multiple reporting options, including:

* PDF reports
* Excel reports
* Payment receipts

The reporting system is integrated with the same underlying operational and analytical records used by the platform.

Project Development

The project was developed remotely between 19 July and 9 September 2026 as an industry internship project.

Phase 1: Analysis and Architecture

* Requirements analysis
* Software Requirements Specification
* Software architecture documentation

Phase 2: Frontend Development

* Customer portal
* Administrator application
* Responsive interface
* Localization

Phase 3: Backend and AI

* FastAPI backend
* PostgreSQL database
* Authentication
* REST API
* AI and machine learning components
* Reporting
* Automated testing

Phase 4: Real Data Integration

* Provider data integration
* 14 data files
* 71,589 integrated rows
* Rolling window corrections
* Energy loss attribution
* Field investigation logic
* Forecasting evaluation

The system grew from an initial 45 endpoints and 157 automated tests to 62 endpoints and 279 end to end assertions as real data integration progressed.

Getting Started

Prerequisites

* Python 3.10+
* Node.js 18+
* PostgreSQL

Clone the Repository

git clone https://github.com/christinedakdouk/ai-powered-energy-analytics-&-customer_engagement-platform.git
cd ai-powered-analytics—-customer_engagement-platform

Backend

python -m venv venv

Activate the virtual environment and install the backend dependencies:

pip install -r requirements.txt

Create the environment file:

cp .env.example .env

Seed the development database:

python -m app.seed

Start the API:

uvicorn app.main:app --reload

Frontend

npm install
npm run dev

Run Tests

pytest

The commands above reflect the project’s documented setup and should be verified against the repository’s current dependency files and configuration before deployment.

Data Privacy

The original electricity provider dataset is proprietary and is therefore not included in this public repository.

Any public demonstration should use the provided placeholder or seeding mechanism or appropriately anonymized data.

Authors

Christine Dakdouk
Computer Science, Modern University for Business & Science

Vivian Kanaker
Computer Science, Modern University for Business & Science

Industry Internship: NXTTRN
Course: CSC 400 Industry Internship
Academic Year: 2025–2026

Project Focus

This project demonstrates practical experience in:

* Artificial Intelligence
* Machine Learning
* Data Analytics
* Time Series Forecasting
* Anomaly Detection
* Customer Segmentation
* Natural Language Interfaces
* REST API Development
* Full Stack Development
* Database Design
* Authentication and Authorization
* Data Engineering
* Software Testing
* Real World Data Integration
* Explainable Analytics
* Responsible AI