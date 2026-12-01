# AI Support Bot

### Multi-Agent Customer Support Automation System

An AI-powered customer support automation system built with n8n, Telegram, Google Sheets and specialized AI agents.

## Overview

AI Support Bot is a multi-agent customer support solution designed for an electronics e-commerce store.

The system automatically classifies customer messages, identifies their priority and routes requests to specialized AI agents.

Each agent handles a specific department and uses dedicated instructions and tools.

## Features

- AI-powered message classification.
- Automatic department routing.
- Eight specialized AI agents.
- Telegram integration.
- Google Sheets integration.
- Order information lookup.
- Order verification using verification codes.
- Customer complaint processing.
- Automatic support ticket creation.
- Conversation state management.
- Context-aware AI responses.

## Departments

| Department | Responsibility |
|---|---|
| Finance | Payment and financial questions |
| Sales | Product recommendations |
| Orders | Order information and delivery |
| Technical Support | Technical assistance |
| Warranty | Warranty-related requests |
| Account Support | Account access issues |
| Complaints | Customer complaints and tickets |
| First Line | General customer questions |

## Architecture

Telegram Trigger → AI Classification → Context Retrieval → Department Routing → Specialized AI Agent → Tools → Telegram Response.

## Technology Stack

- n8n
- AI Agents
- Telegram Bot API
- Google Sheets
- n8n Data Tables
- Workflow Automation

## Security

Order information is retrieved through a dedicated verification workflow.

The system checks the order number and verification code before returning protected order information.

Complaint ticket creation is also conditional on successful order verification.

## Project Status

MVP completed.

The project has been tested using representative customer support scenarios.

Some conversational edge cases and production integrations remain outside the current MVP scope.

## Portfolio

See the project documentation and demonstration materials in this repository.

## Workflow Architecture

The main n8n workflow showing the complete AI support system, including message classification, department routing and specialized AI agents.

![AI Support Bot Architecture](screenshots/main-workflow.png)

## Telegram Bot Demonstration

Example of a customer interaction with the AI Support Bot.

The system understands customer requests, routes them to the appropriate department and generates context-aware responses.

![Telegram Bot Demo](screenshots/telegram-demo.png)

## Documentation

- [Demonstration Scenarios](docs/demo-scenarios.md)

## Screenshots

### Workflow Architecture

![Main Workflow](screenshots/main-workflow.png)

### Telegram Bot Demonstration

![Telegram Demo](screenshots/telegram-demo.png)
