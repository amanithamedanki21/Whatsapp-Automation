# Whatsapp-Automation


# AI-Powered WhatsApp Automation Agent using n8n

An LLM-powered conversational automation project designed to interpret incoming WhatsApp messages, understand user intent, and generate relevant, context-aware responses using AI.

Built using **n8n, Google Gemini, AI Agent, Simple Memory, and Google Sheets**, the project focuses on intelligent message processing, prompt-based response generation, conversational memory, and customer interaction management.

## Project Overview

Traditional automated messaging systems often depend on predefined replies and keyword matching, limiting their ability to understand different expressions of the same query or handle follow-up conversations.

This project introduces an AI-powered conversational agent that understands incoming messages, interprets user intent, and generates meaningful responses using a Large Language Model (LLM).

The AI Agent follows configured System Message instructions to maintain consistent communication, generate relevant responses, and validate outputs against predefined response requirements. Simple Memory supports conversational continuity, while Google Sheets maintains structured customer interaction records.

## Key Features

- LLM-powered interpretation of incoming messages
- Intelligent understanding of customer intent
- Context-aware response generation
- Google Gemini Chat Model integration
- AI Agent with customizable System Message instructions
- Simple Memory for conversational continuity
- Prompt-based response control and validation
- Google Sheets integration for customer interaction management
- Automated storage of customer messages and AI-generated responses
- Visual workflow automation using n8n

## AI Agent Behaviour

The AI Agent is designed to function as an intelligent conversational assistant rather than a basic predefined auto-reply system.

Its behaviour is controlled through prompt instructions:

### 1. Message Understanding
- Analyses incoming messages to understand their meaning and intent.
- Interprets different ways of expressing similar queries.
- Identifies the context before generating a response.

### 2. Context-Aware Conversations
- Uses Simple Memory to maintain conversational context.
- Considers previous interactions when responding to follow-up messages.
- Avoids treating every incoming message as an unrelated conversation.

### 3. Intelligent Response Generation
- Uses Google Gemini to generate natural-language responses.
- Produces relevant, clear, and conversational replies.
- Adapts responses according to the user's message and conversation context.

### 4. Prompt-Based Behaviour Control
- Follows configured System Message instructions.
- Maintains a consistent and professional communication style.
- Avoids irrelevant, misleading, or unsupported responses.

### 5. Response Validation
- Applies configured response requirements to maintain relevance and consistency.
- Checks generated responses against the expected communication behaviour.
- Aims to prevent inappropriate or unrelated replies.

## Problem It Solves

Businesses receive repetitive customer enquiries through messaging platforms. Manually responding to every message can increase workload and response time.

This project aims to simplify customer communication by:

- Reducing repetitive manual responses.
- Providing faster initial customer support.
- Understanding customer queries using AI.
- Maintaining conversational context.
- Storing customer interaction records.
- Supporting consistent and relevant communication.

## Workflow Process

1. An incoming message is received through the configured chat trigger.
2. The message is passed to the AI Agent.
3. The AI Agent interprets the message using Google Gemini.
4. Simple Memory provides previous conversational context.
5. The AI Agent generates a relevant response based on its configured instructions.
6. The generated response is checked against the configured response requirements.
7. Customer interaction details are stored in Google Sheets.
8. The response is returned through the configured chat interface.

### Workflow Architecture

```text
Incoming Message
       |
       v
Chat Message Trigger
       |
       v
    AI Agent
       |
   +---+----------------+
   |                    |
   v                    v
Google Gemini       Simple Memory
 Chat Model
       |
       v
Generated AI Response
       |
       v
Google Sheets
       |
       v
Customer Interaction Records
```

**Note:** Google Gemini Chat Model and Simple Memory are connected to the AI Agent as supporting components, not separate sequential processing nodes.

## Google Sheets Integration

Google Sheets is used to maintain structured customer interaction records.

The spreadsheet, named **WhatsApp Customer Data**, contains the following fields:

| Field | Description |
|---|---|
| Name | Customer name |
| Phone Number | Customer contact number |
| Message | Incoming customer message |
| AI Response | Generated AI response |
| Date & Time | Interaction timestamp |

This integration helps maintain communication records and makes previous customer interactions easier to review.

## Example Use Case

**Incoming Message:**

```text
Hi, I want to know more about your services.
Can you explain what you offer?
```

**AI-Generated Response:**

```text
Hello!

Thank you for reaching out.

I'd be happy to help you understand our services.
Could you please let me know which particular
service you are interested in?

I'll be glad to assist you further!
```

The response is generated dynamically based on the incoming message and the AI Agent's configured instructions rather than being selected from predefined replies.

## Tech Stack

- **n8n** – Visual workflow automation platform
- **AI Agent** – Intelligent message interpretation and response generation
- **Google Gemini Chat Model** – Large Language Model for natural-language understanding and generation
- **Simple Memory** – Conversational context management
- **Google Sheets** – Customer interaction storage
- **Prompt Engineering** – Defines agent behaviour and response instructions
- **APIs** – Messaging and service integration architecture

## Screenshots

### Complete n8n Workflow

<img width="1488" height="610" alt="image" src="https://github.com/user-attachments/assets/427de271-90e2-4df3-ae3e-5ec7e79c7496" />


### AI Agent Configuration

<img width="1866" height="802" alt="image" src="https://github.com/user-attachments/assets/b19f4621-a426-433f-bd0b-4b1bf1385a6f" />


### Google Gemini Chat Model Connection

<img width="1863" height="807" alt="image" src="https://github.com/user-attachments/assets/0c340233-1ff7-4171-9d97-f5626b1cfc04" />


### Simple Memory Integration

<img width="1843" height="813" alt="image" src="https://github.com/user-attachments/assets/a0436679-a27e-43bb-bbd8-8767e53aaffe" />

### Google Sheets Integration

<img width="1862" height="802" alt="image" src="https://github.com/user-attachments/assets/a8a56629-ff61-4b00-b7d7-137fa60bcb93" />


## How to Use

1. Clone or download this repository.
2. Open your n8n instance.
3. Import the workflow JSON file if available.
4. Configure Google Gemini API credentials.
5. Connect Google Gemini Chat Model to the AI Agent.
6. Configure Simple Memory for conversational context.
7. Connect your Google Sheets account.
8. Create a spreadsheet named `WhatsApp Customer Data`.
9. Add the required columns: Name, Phone Number, Message, AI Response, and Date & Time.
10. Configure the AI Agent's System Message and response instructions.
11. Map the incoming message and generated response to the Google Sheets fields.
12. Test the workflow using sample conversations.
13. Verify response generation, conversational context, and spreadsheet records.

For actual WhatsApp messaging, configure the WhatsApp Business Cloud API, Meta Developer application, incoming webhook, and message-sending integration.

## Current Implementation and Scope

The current implementation is an n8n-based AI conversational automation prototype.

The workflow demonstrates:

- Incoming chat message processing using n8n Chat Message Trigger.
- LLM-powered message interpretation and response generation.
- Conversational context management using Simple Memory.
- Google Sheets integration for storing customer interactions.

**WhatsApp API integration is not yet completed.** The current prototype was tested using the n8n chat interface and does not directly receive or send messages through a personal WhatsApp account.

Additionally, response validation currently relies on configured prompt instructions rather than a separate fact-checking or validation model.

## Future Enhancements

- Integrate WhatsApp Business Cloud API for real-time messaging.
- Enable automated WhatsApp message delivery.
- Implement customer-specific conversation tracking.
- Introduce advanced response validation and output filtering.
- Add human approval for sensitive interactions.
- Implement error handling and workflow monitoring.
- Extend multilingual conversational support.

## Security Note

- Never expose Google Gemini API keys or OAuth credentials.
- Do not publish customer phone numbers or private conversations.
- Remove sensitive credentials from exported n8n workflow JSON files.
- Use n8n credentials or environment variables for secrets.
- Use anonymized screenshots and sample customer data.

## Project Status

**AI Conversational Automation Prototype – Developed using n8n**

The project demonstrates LLM-powered message interpretation, context-aware response generation, prompt-based response control, and customer interaction storage.

Direct WhatsApp Business API integration remains a planned enhancement.

## Author

**Amanitha Medanki**  
B.Tech – Artificial Intelligence and Machine Learning  
Aditya University, Surampalem

GitHub: [amanithamedanki21](https://github.com/amanithamedanki21)
