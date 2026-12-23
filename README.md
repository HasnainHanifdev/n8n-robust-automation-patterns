   # Robust n8n Automation Patterns

   This repository contains production-grade n8n workflows designed to solve common enterprise automation challenges.

   ## 1. Idempotent Lead Ingestion with Exponential Backoff

   **Problem:** Webhooks often deliver duplicate payloads due to network retries, and external APIs frequently fail or rate-limit (429/5xx errors). Standard automations create duplicate database records or crash silently.

   **Solution:** This workflow implements a robust ingestion pipeline that guarantees data integrity and graceful failure handling.

   ### Architecture
   1. **Webhook Ingestion:** Receives POST payloads from external systems.
   2. **Idempotency Check (Code Node):** Queries a database (simulated here) to check if the `external_id` already exists.
   3. **Smart Routing (IF Node):** 
      - If **Duplicate**: Instantly returns a `200 OK` with a "skipped" status, preventing duplicate writes.
      - If **New**: Routes to the external API.
   4. **Resilient API Call (HTTP Request):** Configured with **Retry On Fail** using **Exponential Backoff** (3 tries). This automatically handles transient 429/5xx errors without crashing the workflow.
   5. **Graceful Response:** Returns a clean JSON response to the sender in both success and skip scenarios.

   ### How to Use
   1. Import the `idempotent-lead-ingestion.json` file into your n8n instance.
   2. Update the Code Node to connect to your actual database (Postgres/Supabase).
   3. Update the HTTP Request node with your target API endpoint.
   4. Test by sending duplicate payloads to verify the skip logic.
