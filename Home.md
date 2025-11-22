# Welcome to the Hubersity Wiki 👋

Hubersity is a modern, community-driven platform designed to help university students share knowledge, ask academic questions, track study progress, and connect across campuses.
This wiki serves as the central place for documenting the project’s design, architecture, features, and development workflow.

***

## What is Hubersity?

### Hubersity is a web-based student platform that brings together:
- Academic Q&A
- Course discussions
- Study resources
- User profiles & social interactions
- Multi-language UI
- Modern, responsive design
Our goal is to solve the problem of scattered information by providing a clean, unified student hub.

### Core Features
- User Authentication (Register, Login, JWT)
- Board System (Posts, Comments, Likes)
- Report Post UI
- Follow / Unfollow System
- Tag & Analytics Dashboard
- Study Support Tools Ex. Study time
- Modern Settings Page with Multi-Language Support
- Responsive UI built with React + Tailwind

Tech Stack
	•	Frontend: React.js, Tailwind CSS, Lucide Icons, i18next
	•	Backend: FastAPI (Python), SQLAlchemy, Pydantic
	•	Database: PostgreSQL
	•	DevOps: Docker, Docker Compose, GitHub

System Architecture Overview

Hubersity follows a 3-layer structure:
	1.	Frontend (React SPA) – handles UI, routing, interaction
	2.	Backend API (FastAPI) – user logic, posts, tags, follows
	3.	Database (PostgreSQL) – persistent storage for all entities

All communication uses secure RESTful JSON APIs.

Development Workflow
	1.	Create a feature branch
	2.	Implement changes
	3.	Commit with meaningful messages
	4.	Open a Pull Request
	5.	Review → Merge into main

This ensures clean, maintainable development for the entire team.

Purpose of This Wiki

This wiki will document:
	•	System overview
	•	Architecture & diagrams
	•	API structure
	•	Frontend/Backend logic
	•	Deployment steps
	•	Sprint details & future roadmap

More pages will be added as the project evolves.