# Supplier Evaluation & Operations Agent

### A Multi-Agent AI System for Evidence-Based Supplier Evaluation

An AI-powered procurement decision-support system built using **n8n** and specialised AI agents. The system evaluates supplier quotations, analyses historical supplier performance, identifies compliance risks, and generates evidence-based recommendations for management.

## Project Overview

Everest Manufacturing Pvt. Ltd. needs to evaluate supplier quotations for purchasing 25 laptops. Manually comparing quotations, technical specifications, delivery terms, warranties, and supplier histories can be time-consuming and inconsistent.

This project automates the evaluation process through a six-agent workflow while keeping the final purchasing decision under human control.

## Multi-Agent Architecture

| Agent | Responsibility |
|---|---|
| Requirements & Policy Agent | Extracts purchase requirements and business rules. |
| Quotation Analysis Agent | Evaluates supplier quotations against mandatory and preferred conditions. |
| Supplier History Agent | Analyses supplier ratings, delivery records, and historical performance. |
| Risk & Compliance Agent | Identifies compliance issues, risks, and missing information. |
| Supplier Evaluation Agent | Compares suppliers and develops recommendations. |
| Supervisor / Reporting Agent | Produces the final management report. |

## Workflow

1. Retrieve business requirements and supplier data.
2. Extract mandatory requirements and preferred conditions.
3. Analyse supplier quotations and historical performance separately.
4. Consolidate findings through risk and compliance analysis.
5. Compare suppliers and generate an evidence-based recommendation.
6. Generate a management-ready report.
7. Send the recommendation for human approval through Gmail.

## Technologies Used

- **n8n** – Workflow automation and orchestration.
- **OpenRouter** – AI model integration.
- **GPT-4.1 Nano** – Language model used by the agents.
- **Gmail** – Human-in-the-loop approval.
- **JSON** – Structured agent outputs and workflow configuration.

## Key Features

- Six specialised AI agents.
- Automated supplier quotation analysis.
- Mandatory and preferred requirement separation.
- Historical supplier performance evaluation.
- Risk and compliance identification.
- Structured JSON outputs.
- Evidence-based supplier recommendations.
- Human approval and rejection mechanism.
- Handling of missing and unclear supplier information.

## Business Rules

The demonstration procurement scenario uses the following requirements:

- 25 laptops.
- Maximum budget of NPR 2,500,000.
- Minimum 16 GB RAM.
- Minimum 512 GB SSD.
- Intel Core i5 or equivalent and above.
- Licensed Windows 11 Pro.
- Minimum two-year warranty.
- Preferred delivery within 14 days.
- Preferred payment 30 days after delivery.

## Human-in-the-Loop

The system is designed as a decision-support solution, not an autonomous purchasing system.

AI agents analyse the evidence and generate recommendations. The Operations Manager retains responsibility for the final approval or rejection.

## Testing

Four validation scenarios were used:

- Normal operation.
- Incomplete supplier information.
- Changed procurement policy.
- Changed supplier evidence.

All four validation scenarios passed during project testing.

## Repository Structure

```text
supplier-evaluation-operations-agent/
│
├── n8n-workflow/
│   └── supplier-evaluation-workflow-public.json
│
├── documentation/
│   └── project-report.pdf
│
├── screenshots/
│
└── README.md
```

## Getting Started

1. Install or access an n8n instance.
2. Import the workflow JSON from `n8n-workflow/`.
3. Configure your own OpenRouter API credentials.
4. Configure Gmail credentials and the approval recipient.
5. Review the business data and supplier information.
6. Execute the workflow and inspect the agent outputs.
7. Test the human approval process.

**Note:** Credentials are intentionally excluded from this repository. External service credentials must be configured by the person importing the workflow.

## Project Scope and Limitations

This project demonstrates AI-powered procurement analysis and workflow automation using a simulated business scenario. It does not place purchase orders, make payments, or independently authorise supplier selection.

## Author

**Krish Tuchhe**

AI Automation | Multi-Agent Systems | Workflow Automation

---

*Developed as an AI automation capstone project.*
