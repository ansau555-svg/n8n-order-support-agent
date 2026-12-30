# Order Support AI Agent (n8n)

Lightweight customer support AI agent built with n8n, Groq (`openai/gpt-oss-120b`), and HTTP Request tool calling.

## Architecture

```mermaid
flowchart LR
    U["Customer Chat Message"] --> T["Chat Trigger"]
    T --> A["AI Agent (n8n)"]
    A <--> M["Groq Chat Model (openai/gpt-oss-120b)"]
    A <--> G["HTTP Request Tool (GetOrderData)"]
    G --> API["Orders REST API (X-API-KEY)"]
    A --> R["Grounded Answer in Chat"]
```

- **Trigger**: Chat Trigger (`When chat message received`)
- **Agent**: n8n AI Agent node connected to Groq Chat Model
- **Tool**: `GetOrderData` HTTP Request tool for querying order records (price, quantity, category, assigned employee, status)

## Security & Configuration

All secrets, endpoints, and credential references are stripped from `workflow.json`.

1. Copy `.env.example` to `.env` and set your environment variables:
   - `ORDERS_API_URL`: REST endpoint returning order JSON records
   - `ORDERS_API_KEY`: API key passed via the `X-API-KEY` header
   - `GROQ_API_KEY`: Groq API key configured inside n8n credentials
2. Import `workflow.json` into n8n.
3. Attach your Groq Chat Model credential to the **Groq Chat Model** node.
4. Open the built-in Chat panel and test a query such as: `Who is the employee assigned to order 5?`

## License

MIT
