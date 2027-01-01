# TicketRouter – AI-Powered Support Ticket Classification and Routing

## Project Overview

TicketRouter is an AI-powered support ticket classification and routing system. It automatically analyzes customer support tickets, predicts the appropriate support queue, and helps organize tickets efficiently.

## Key Features

- Automatic ticket classification using Machine Learning.
- Prediction confidence scores.
- Six support categories:
  - Billing and Payments
  - Customer Service
  - IT Support
  - Product Support
  - Returns and Exchanges
  - Technical Support
- Ticket creation and retrieval through REST APIs.
- Ticket status management.
- Dashboard for viewing and managing tickets.
- Data drift monitoring using Evidently AI.

## Technologies Used

| Component | Technologies |
|---|---|
| Programming | Python |
| Backend | FastAPI |
| Frontend | React, Vite |
| Machine Learning | FastText |
| Data Versioning | DVC |
| Experiment Tracking | MLflow |
| Monitoring | Evidently AI |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Deployment | Render, GitHub Container Registry |

## Project Architecture

1. Customer submits a support ticket.
2. FastAPI receives the ticket.
3. The trained ML model predicts the appropriate support queue.
4. The system assigns the predicted queue and confidence score.
5. Ticket information is stored and made available through APIs.
6. The frontend displays ticket information.
7. Evidently AI monitors production ticket data for data drift.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check backend health |
| POST | `/api/tickets` | Create a ticket |
| GET | `/api/tickets` | Retrieve tickets |
| GET | `/api/tickets/{id}` | Retrieve an individual ticket |
| PATCH | `/api/tickets/{id}` | Update a ticket |
| GET | `/api/reports/summary` | View ticket summary |
| GET | `/api/reports/queues` | View queue statistics |

## Deployment

**Frontend:** https://ticketrouter-frontend-e3g9.onrender.com

**Backend:** https://ticketrouter-backend-16dv.onrender.com

**Docker Image:** `ghcr.io/gantipraneela-cell/ticketrouter:latest`

## MLOps Pipeline

The project uses:

- DVC for dataset and pipeline versioning.
- MLflow for experiment tracking.
- GitHub Actions for automated testing and monitoring.
- Evidently AI for data drift reports.
- Docker for application containerization.

## Project Repository

https://github.com/gantipraneela-cell/TicketRouter

## Conclusion

TicketRouter demonstrates how Machine Learning and MLOps practices can be combined to build, deploy, test, and monitor an intelligent customer support ticket routing application.

## CI Troubleshooting and Resolution

During GitHub Actions CI setup, two issues were identified and resolved.

### Issue 1: Missing HTTPX dependency

**Root cause:** Starlette TestClient requires HTTPX, but HTTPX was not installed in the GitHub Actions environment.

**Solution:** Added an explicit HTTPX installation step to the CI workflow.

### Issue 2: API test fixture initialization

**Root cause:** The FastAPI application lifespan initializes the predictor during startup, overwriting a mock predictor assigned before TestClient startup.

**Solution:** Updated the test fixture to assign the mock predictor after the TestClient has started.

### Final Result

After applying these fixes, the GitHub Actions CI workflow completed successfully, with backend tests and frontend validation passing.
