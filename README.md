# Smart Manufacturing Implementation at AutoParts Inc.

## Overview
This project presents a comprehensive AI Agent implementation strategy for AutoParts Inc., a mid-sized automotive manufacturer facing quality and efficiency challenges. The solution proposes a "Connected Factory" ecosystem utilizing three distinct AI agents to reduce defect rates, predict machine downtime, and optimize production scheduling.

## Link to Simulation JSON/Workflow
https://dizemp.app.n8n.cloud/workflow/1dutnP8Idap3LFVQ

## Project Structure
*   **`report.md`**: The full assignment report containing the executive summary, detailed agent strategy, ROI analysis, and risk assessment.
*   **`n8n_simulation.json`**: An importable workflow file for **n8n** that simulates the interaction between the Quality Sentinel, Predictive Guardian, and Dynamic Scheduler agents.

## AI Agent Strategy
The solution is built around three core agents:
1.  **Quality Sentinel (Perception):** Uses computer vision to detect defects in real-time and identify root causes.
2.  **Predictive Guardian (Prediction):** Analyzes IoT sensor data to predict equipment failure and schedule maintenance proactively.
3.  **Dynamic Scheduler (Planning):** Re-optimizes production schedules on the fly based on input from the Sentinel and Guardian.

## How to Run the Simulation
The simulation demonstrates the self-correcting loop where a high defect rate triggers a maintenance check and a subsequent production reschedule.

### Prerequisites
*   [n8n](https://n8n.io/) (Cloud or Self-Hosted/Desktop version)

### Steps
1.  **Launch n8n** and open your dashboard.
2.  **Create a new workflow**.
3.  **Import the JSON file**:
    *   Click the **(...)** menu in the top-right corner of the canvas.
    *   Select **Import from File**.
    *   Choose `n8n_simulation.json` from this directory.
4.  **Execute the Workflow**:
    *   Click the **Execute Workflow** button (usually at the bottom).
5.  **Verify Results**:
    *   Inspect the final node (**Dynamic Scheduler**) to see the output action: `{"action": "Reschedule Production", ...}`.
    *   This confirms the chain reaction: *Defect Detected -> Health Check -> Schedule Updated*.

## Key Metrics (Projected)
*   **Defect Rate:** <3% (from 15%)
*   **ROI:** Positive within 12 months
*   **Downtime:** 30-40% reduction in unplanned outages

---


