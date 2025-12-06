Welcome to the snowflake-build-2025 wiki!
Insurance Claims Intelligence Agent  
One Agent. Full Claim in Seconds.

A real-time, self-service claims assistant built 100% inside Snowflake using:
- Cortex Analyst (Semantic Model)
- Cortex Search (unstructured .txt reports)
- Snowflake Native Agent

No external RAG. No data movement. No ETL

Problem
- Structured data (claim amount, premium, reserve) → in Snowflake
- Real story (doctor notes, police report, surveyor findings) → trapped in 4 .txt files
- Result: 60–70% automation + 30–40% manual work → IT dependency → frustrated customers

Solution
One chatbot that reads both numbers and actual report text instantly.

Key Features
- Works for 4 claim types: Auto, Health, Property, Life
- Reads 4 real .txt reports: police_report, medical_report, property_assessment, adjuster_notes
- Serves 6 stakeholders: Adjuster, Manager, SIU, Actuary, Claimant, Customer Service

Quick Links
- [End-to-End Flow Diagram](End-to-End-Flow)
- [Data Model (ER Diagram)](Data-Model)
- [Live Demo Prompts](Demo-Prompts)
- [Setup Guide (SQL Scripts)](Setup-Guide)
- [Architecture & Why It Works](Architecture)