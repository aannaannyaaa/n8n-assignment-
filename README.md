# AI-Powered Event Planning Automation Workflow

## Overview

This project automates the event planning process using AI agents and n8n.

The workflow collects event requirements, generates cost estimates from specialized agents, verifies budget constraints, handles managerial approvals, and stores finalized event records automatically.

**Demo Video** 
[Loom Video Link](https://drive.google.com/drive/folders/18bKflv_ZcUsDIVyrwu-OYOAMyN6hf4lc)


---

## Problem Statement

Traditional event planning involves:

- Manual vendor coordination
- Cost calculations
- Budget approval emails
- Spreadsheet updates
- Repetitive communication

This workflow automates the entire process using AI agents and workflow automation.

---

## Features

### Event Requirement Collection
Captures:

- Event Type
- Guest Count
- Budget
- Location
- Special Requirements

### AI-Based Cost Estimation

The main AI Agent delegates tasks to:

#### Venue Agent
Calculates venue-related costs.

#### Catering Agent
Calculates catering expenses based on:

- Guest count
- Food preferences
- Event type

#### Logistics Agent
Calculates:

- Transportation
- Staffing
- Setup costs

---

### Budget Validation

The workflow calculates:

Total Cost =
Venue Cost +
Catering Cost +
Logistics Cost

The result is compared with the allocated budget.

---

### Approval System

If:
Total Cost ≤ Budget
The workflow proceeds automatically.

If:
Total Cost > Budget
An approval request email is sent to management.

---

### Webhook-Based Approval

Managers can approve or reject directly from email.
The approval action triggers a webhook.
The workflow processes the response automatically.

---

### Data Storage

Approved event data is stored in Google Sheets for:

- Reporting
- Auditing
- Historical records

---

## Workflow Architecture

Form Submission
↓
Preprocessing
↓
AI Agent
↓
├── Venue Agent
├── Catering Agent
└── Logistics Agent
↓
Wait For All
↓
Budget Checker
↓
IF Budget Valid?
↓
├── YES → Email Confirmation → Google Sheets
│
└── NO → Approval Email
↓
Webhook
↓
Switch
↓
├── Approve → Google Sheets
└── Reject → Rejection Email

---

## Sample Input

{ "eventType": "College Cultural Fest", 
"guestCount": 250, 
"budget": 100000, 
"location": "Bangalore", 
"requirements": "Stage setup, DJ, snacks, photography" }

-- 

## Sample Output

{
  "venueEstimate": 45000,
  "cateringEstimate": 30000,
  "logisticsEstimate": 15000,
  "total": 90000,
  "budget": 100000,
  "approved": true
}

--

## Setup Instructions

- Import the workflow JSON into n8n.
- Configure Groq API credentials.
- Configure Gmail credentials.
- Configure Google Sheets credentials.
- Activate the workflow.
- Submit an event request through the form.
- Review generated outputs and approval flow.

-- 

## Technologies Used

- n8n
- Groq LLM
- JavaScript
- Python
- Google Sheets API
- Webhooks
- Gmail API

---

## Future Improvements

- Multi-level approvals
- Vendor recommendation system
- Dynamic pricing integration
- Event dashboard
- Cost optimization suggestions

---

## Contribution Note

This project was developed as a team of two.

### Contribution – Member 1 - @aannaannyaaa

* Designed the client event intake form.
* Created the workflow entry point using the Form Trigger.
* Built the Event Planning Orchestrator Agent.
* Designed prompts for task decomposition.
* Structured the workflow to split responsibilities across Venue, Catering, and Logistics agents.
* Defined the overall agentic architecture and workflow routing.

### Contribution – Member 2 - @Suswetha6

* Implemented the Venue, Catering, and Logistics specialist agents.
* Developed JSON parsing and validation logic.
* Built the Budget Checker deterministic validation system.
* Implemented approval and rejection branching.
* Integrated Gmail notifications and approval workflows.
* Configured Google Sheets logging and workflow persistence.
* Designed the human-in-the-loop approval mechanism.

Both members collaborated on testing, debugging, prompt refinement, and final workflow validation.
