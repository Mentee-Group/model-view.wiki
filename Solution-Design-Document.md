# Overview

Model-View is a collaborative platform where users can upload datasets paired with real-world challenges, and others can attempt to solve them through predictive models. The project will be built iteratively in multiple phases, gradually expanding functionality as we go. This document outlines the solution design for the various phases.

A Minimum Viable Product (MVP) is Phase 1 and Phase 2.

# Project Phasing

| Phase   | Name                                | Description                                                                 |
|:--------|:------------------------------------|:----------------------------------------------------------------------------|
| 1 | Foundation & Basic Upload System          | Set up core app structure, authentication, dataset upload, and basic UI.    |
| 2 | Model Submission & Evaluation             | Allow users to submit models and evaluate them against uploaded datasets.   |
| 3 | Leaderboards, Profiles, and Feedback      | Implement leaderboards, user profiles, and a feedback system for solutions. |
| 4 | Advanced Analytics & Visualizations       | Add data visualizations, analytics dashboards, and model matchmaking.       |
| 5 | Community Features & API Integrations     | Build in social features (comments, follows) and external API integrations. |


# Phase 1 

Focuses on establishing the foundational application infrastructure, implementing basic user authentication, enabling dataset uploads, and providing a simple UI for interaction.

## Goals

* Establish project structure and tooling.
* Implement user authentication (sign-up, login, logout).
* Allow users to upload datasets (CSV, JSON formats).
* Store uploaded datasets locally.
* Store uploaded dataset metadata in a database.
* Display uploaded datasets and associated problem statements through a basic UI.

## Key Functional Requirements

### User Authentication

* Sign-up and login functionality.
* Password management and session handling.
* Integration with Firebase Authentication (supports email/password login, with future expansion to OAuth options like Google).

### Dataset Upload

* Upload CSV or JSON files.
* Provide metadata: dataset name and problem description.
* Store uploaded files locally (initially) with metadata saved in a lightweight database or JSON store.
* List uploaded datasets on a dashboard.

### User Interface

* Signing up / logging in.
* Uploading datasets.
* Viewing existing datasets and problem statements.

## Implementation

This phase will focus on establishing the foundational components of the platform — setting up the frontend and backend environments, enabling basic authentication, and creating a working upload system for datasets.

![Untitled](https://github.com/user-attachments/assets/5c4c0b65-73f1-4b7e-9563-b87bf2de7890)


### Tech Stack

Frontend: React (with Vite for build tooling), Tailwind CSS for styling

Backend: Python Flask API

Database: SQLite (for initial prototyping — cloud or Postgres planned for later)

File Storage: Local file system (with future move to cloud storage)

### User Authentication

* Use Firebase Authentication for user sign-up, login, and Google OAuth support.
* Frontend will integrate with Firebase SDK.
* Backend will validate authenticated requests via token verification in later phases.

> [!WARNING]
> Do not expose any Authtentication or API Keys in Git. Use an env file.

### Dataset Upload

* UI will provide a file upload form for CSV and JSON files.
* React will handle file selection and submit via an HTTP POST request to the Flask backend.
* Flask will receive uploaded files using Flask-Uploads or standard request.files.
* Files will be stored temporarily in a /datasets directory with metadata saved in SQLite.
* Each uploaded dataset will be accompanied by a problem description via a text field.
* Metadata (filename, uploader, timestamp, problem description) will be stored in the database.

### UI Functionality

* Home screen displaying list of uploaded datasets and their problem statements.
* Simple login/signup form with email/password and Google login options.
* Basic Page-to-Page Navigation.
* Basic dataset upload form with file chooser and problem description field.
* Table View displaying contents of uploaded dataset.



# Phase 2 

# Phase 3 

# Phase 4 

# Phase 5 