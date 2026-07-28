# 🚀 n8n Automation Portfolio

This repository contains production-ready business automation workflows built using **n8n** to streamline lead qualification, CRM synchronization, and executive reporting.

---

## 📂 Repository Structure

```text
n8n-automation-portfolio/
│
├── README.md
│
├── workflow-1-ai-lead-qualification/
│   ├── workflow.json
│   ├── README.md
│   └── architecture.png
│
├── workflow-2-crm-sync/
│   ├── workflow.json
│   ├── README.md
│   └── architecture.png
│
└── workflow-3-sales-report/
    ├── workflow.json
    ├── README.md
    └── architecture.png

{
  "name": "AI Lead Qualification",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "lead-intake",
        "options": {}
      },
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "id": "webhook-1",
      "name": "Webhook Trigger"
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [460, 300],
      "id": "set-1",
      "name": "Set Node"
    },
    {
      "parameters": {
        "prompt": "Analyze this lead and classify as Hot, Warm, or Cold.\n\nName: {{$json.name}}\nCompany: {{$json.company}}\nMessage: {{$json.message}}\n\nReturn JSON format:\n{\n \"score\":\"Hot\",\n \"reason\":\"...\"\n}",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.openAi",
      "typeVersion": 1.6,
      "position": [680, 300],
      "id": "openai-1",
      "name": "OpenAI"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "id": "cond-1",
              "leftValue": "={{ $json.score }}",
              "rightValue": "Hot",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [900, 300],
      "id": "if-1",
      "name": "IF Node"
    },
    {
      "parameters": {
        "operation": "append",
        "documentId": {
          "__rl": true,
          "value": "",
          "mode": "list"
        },
        "sheetName": {
          "__rl": true,
          "value": "",
          "mode": "list"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.5,
      "position": [1140, 200],
      "id": "gsheets-1",
      "name": "Google Sheets"
    },
    {
      "parameters": {
        "sendTo": "sales@example.com",
        "subject": "New Qualified Lead Alert",
        "emailType": "text",
        "message": "A new lead has been classified as Hot."
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [1140, 400],
      "id": "gmail-1",
      "name": "Gmail"
    }
  ],
  "connections": {
    "Webhook Trigger": {
      "main": [
        [
          {
            "node": "Set Node",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Set Node": {
      "main": [
        [
          {
            "node": "OpenAI",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI": {
      "main": [
        [
          {
            "node": "IF Node",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "IF Node": {
      "main": [
        [
          {
            "node": "Google Sheets",
            "type": "main",
            "index": 0
          },
          {
            "node": "Gmail",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
