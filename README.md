# Course Registry — Frontend

> React single-page application for the AWS Cloud-Native Course Management system. Provides a terminal-inspired UI to browse, search, and create courses via the backend REST API, deployed on **Amazon S3** through **AWS Amplify**.

---

## Table of Contents

- [Overview](#overview)
- [Live Demo](#live-demo)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Features](#features)
- [Local Development](#local-development)
- [Environment Variables](#environment-variables)
- [Build & Deploy](#build--deploy)
- [AWS Amplify CI/CD](#aws-amplify-cicd)
- [Connecting to the Backend](#connecting-to-the-backend)
- [Author](#author)

---

## Overview

This is the frontend for the **Course Registry** — a cloud-native academic project. It is a React (Vite) SPA that communicates directly with the Flask-based Course Management API running on Amazon EKS.

Key design goals:
- Monochrome, terminal-inspired dark UI using IBM Plex Mono / Sans
- Real-time health status display of the backend service
- Fully serverless hosting on **Amazon S3** via AWS Amplify
- Automated CI/CD build triggered on every `git push`

---

## Live Demo

```
http://nandhana-course-public.s3-website.ap-south-2.amazonaws.com
```

> The frontend communicates with the backend ALB endpoint at:
> `http://k8s-studentsapp-e8d3f1e011-963880098.ap-south-2.elb.amazonaws.com/nandhana-student`

---

## Architecture

```
  User Browser
      │
      │  HTTPS
      ▼
┌─────────────────────────────────┐
│     AWS Amplify Hosting          │
│  (S3 Static + CDN)               │
│                                  │
│  React SPA (Vite build / dist/)  │
└──────────────┬──────────────────┘
               │  REST API calls (fetch)
               ▼
┌─────────────────────────────────┐
│  AWS ALB → EKS → Flask API      │
│  /nandhana-student/courses      │
└──────────────┬──────────────────┘
               │
               ▼
        Amazon DynamoDB
      (nandhana-course table)


  GitHub ──► AWS Amplify CI/CD ──► S3 Hosting
              (amplify.yml)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Build Tool | Vite |
| Language | JavaScript (JSX) |
| Styling | Inline CSS-in-JS (IBM Plex fonts) |
| HTTP Client | Native `fetch` API |
| Hosting | Amazon S3 via AWS Amplify |
| CI/CD | AWS Amplify Build (`amplify.yml`) |

---

## Project Structure

```
course-frontend/
├── App.jsx            # Main application component (all UI & logic)
├── main.jsx           # React entry point
├── index.html         # HTML shell
├── vite.config.js     # Vite configuration
├── package.json       # Dependencies and scripts
├── package-lock.json  # Lockfile
├── amplify.yml        # AWS Amplify build specification
├── .env.example       # Environment variable template
├── .gitignore
└── dist/              # Production build output (generated)
```

---

## Features

### Course Registry Table
- Lists all courses fetched from the DynamoDB-backed API
- Click any row to open a detailed modal with all course fields
- Animated row hover and arrow indicator

### Live Search
- Filter courses by code, name, or department in real time

### Stats Bar
- Displays total courses, currently matching results, distinct departments, and courses with credits defined

### Add Course Panel
- Expandable inline form to `POST` a new course to the API
- Validates required fields (Course Code and Course Name) before enabling submit

### Health Badge
- Polls `/nandhana-student/health` on load and displays a live **ONLINE / OFFLINE** badge with an animated dot

### Toast Notifications
- Success and error toasts auto-dismiss after 3.5 seconds

---

## Local Development

### Prerequisites

- Node.js 18+
- npm

### Setup

```bash
# Clone the repository
git clone https://github.com/nandhanapsuresh/course-frontend.git
cd course-frontend

# Install dependencies
npm ci

# Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`.

> **Note:** The app calls the backend API directly. Make sure the backend service is running and accessible, or update `API_BASE` in `App.jsx` to point to a local instance.

---

## Environment Variables

Copy `.env.example` to `.env` and configure as needed:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `VITE_API_BASE` | Base URL of the backend API *(optional — currently hardcoded in `App.jsx`)* |

> To make the API base URL configurable via environment, replace the `API_BASE` constant in `App.jsx` with `import.meta.env.VITE_API_BASE`.

---

## Build & Deploy

### Production Build

```bash
npm run build
```

Output is written to the `dist/` directory. This folder contains the static assets to be hosted on S3.

### Manual S3 Deploy

```bash
aws s3 sync dist/ s3://nandhana-course-public --region ap-south-2
```

---

## AWS Amplify CI/CD

The `amplify.yml` file defines the Amplify build pipeline:

| Phase | Commands |
|---|---|
| `preBuild` | `npm ci` — clean install from lockfile |
| `build` | `npm run build` — Vite production build |
| **Artifacts** | `dist/**/*` — all files in the build output folder |
| **Cache** | `node_modules/**/*` — cached between builds for faster deploys |

Every push to the connected branch triggers a full rebuild and redeployment automatically.

---

## Connecting to the Backend

This frontend is the companion UI for the [aws-cloud-native-course](https://github.com/nandhanapsuresh/aws-cloud-native-course) backend repository.

| Endpoint consumed | Purpose |
|---|---|
| `GET /nandhana-student/health` | Backend health check |
| `GET /nandhana-student/courses` | Fetch all courses |
| `GET /nandhana-student/courses/:id` | Fetch a single course |
| `POST /nandhana-student/courses` | Create a new course |

CORS is configured on the backend to allow requests from the S3-hosted frontend origin.

---

## Author

**Nandhana P Suresh**
Academic project — AWS Cloud Native Course

---

*Built with React + Vite · Hosted on Amazon S3 · Deployed via AWS Amplify*
