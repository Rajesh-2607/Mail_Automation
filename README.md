# AI-Powered Email Ingestion & Structuring Pipeline

An automated data integration pipeline that securely authenticates with the Gmail API to query, retrieve, and parse targeted unread messages (specifically tracking internships and career updates). It utilizes a local instance of Llama 3 via Ollama to structure the unstructured data, before delivering readable summaries directly to a Discord channel.

## Features

- **API-Driven Data Ingestion**: Automated retrieval of targeted unread emails using n8n and the Gmail API.
- **Self-Hosted Inference Integration**: On-device Large Language Model (LLM) orchestration routing raw email text to a local Llama 3 instance powered by Ollama.
- **Unstructured Data Processing**: Prompt-engineering heuristics to parse cluttered corporate emails into readable Markdown-formatted briefs.
- **Real-Time Target Delivery**: Discord API integration to push extracted, structured summaries into an active server channel via webhooks.
- **Infrastructure as Code (IaC)**: Reproducible deployment utilizing `docker-compose.yaml` with resource isolation, automatic restart policies (`unless-stopped`), local timezone configuration (`Asia/Kolkata`), and cross-host routing.

## Prerequisites

- [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/)
- [Ollama](https://ollama.com/) running locally with the `llama3` model pulled (`ollama run llama3`).
- Gmail API credentials configured.
- Discord Webhook URL.

## Setup & Deployment

1. **Start the n8n container**:
   Ensure Docker is running, then start the n8n service defined in the `docker-compose.yaml`:
   ```bash
   docker-compose up -d
   ```
   *Note: The `docker-compose.yaml` includes a crucial `extra_hosts` configuration (`host.docker.internal:host-gateway`) to allow the n8n container to seamlessly communicate with Ollama running on your host machine's loopback interface, resolving `ECONNREFUSED` issues on port `11434`.*

2. **Access n8n**:
   Navigate to `http://localhost:5678` in your web browser.

3. **Import the Workflow**:
   Import the provided `My workflow.json` file into your n8n workspace.

4. **Configure Credentials in n8n**:
   - Set up your **Gmail OAuth2** credentials.
   - Verify the **Ollama** node is connected to your local instance.
   - Add your **Discord Webhook URL** to the Discord delivery node.

5. **Activate the Workflow**:
   Toggle the workflow to active. The Schedule Trigger is configured to run at a specific interval (e.g., daily) to process new internship, application, and offer-related emails.
