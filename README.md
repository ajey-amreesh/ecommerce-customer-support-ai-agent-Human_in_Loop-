
# E-commerce Customer Support AI Agent

### Human-in-the-Loop Email Automation | n8n · AI Agent · Gmail · Slack

An AI-powered customer support automation system that processes incoming customer emails, retrieves relevant order information, and generates personalised email responses for human review.

Instead of automatically sending AI-generated replies, the system introduces a Human-in-the-Loop (HITL) approval process through an interactive Slack interface, allowing support agents to review, approve, cancel, or request revisions before an email is sent.

## Project Overview

This project was developed around an e-commerce customer support use case for an RGB lighting company.

The system receives customer support emails through Gmail, extracts the relevant customer and issue details, and passes the information to a reusable AI drafting workflow.

The drafting agent can retrieve customer order information, including order status and other relevant order details, to prepare context-aware responses.

Once the draft is ready, it is sent to Slack as an interactive review card.

A human support agent remains in control of the final action through three options:

- **Send:** Approve the response and send it to the customer through Gmail.
- **Cancel:** Stop the process without sending the email.
- **Re-prepare:** Provide revision instructions and generate an updated draft.

The system combines AI-assisted response generation with human decision-making and controlled email delivery.

## Key Features

- **Automated Email Intake:** Captures incoming customer support emails through Gmail.
- **Email Cleaning & Validation:** Cleans and validates incoming email data before processing.
- **AI-Based Information Extraction:** Extracts customer details, email address, problem type, and specific issue using structured output.
- **Customer Order Lookup:** Retrieves relevant customer and order information through a tool connected to the AI drafting agent.
- **Context-Aware Email Drafting:** Generates tailored customer support responses using the original issue and available order context.
- **Interactive Slack Review:** Presents generated drafts through Slack with interactive Send, Cancel, and Re-prepare actions.
- **Human Approval:** Requires a support agent to approve the response before it is sent.
- **Draft Revision:** Allows the human reviewer to provide instructions and regenerate the response.
- **Reusable Drafting Engine:** Separates email generation from the main workflow so that both new drafts and revisions can use the same sub-workflow.
- **Controlled Email Delivery:** Sends the approved response through Gmail and updates the Slack interface with the resulting status.

## System Architecture

The automation is divided into three interconnected workflows, each with a dedicated responsibility.

### 1. Incoming Email & Initial Processing

**Parent Workflow**

This workflow handles incoming customer support emails and prepares structured information for the drafting engine.

**Processing sequence:**

1. Gmail Trigger captures new customer support emails.
2. A Code node cleans, formats, and validates the incoming email data.
3. Validated data is passed to an AI extraction step.
4. An AI Agent uses a Structured Output Parser to identify relevant information, including:
   - Customer name
   - Customer email address
   - Problem type
   - Specific customer issue
5. A validation step checks the extracted information.
6. The validated customer and issue details are passed to the reusable drafting sub-workflow.

This separates incoming email processing and information extraction from the actual response-generation logic.

### 2. AI Email Drafting Engine

**Reusable Sub-workflow**

This workflow is responsible for generating new email drafts and processing revision requests from human reviewers.

It first determines whether the incoming request is for a new draft or an update to an existing draft.

The AI Agent then processes the available information, including:

- Customer's original support issue
- Extracted customer details
- Relevant order information
- Additional revision instructions from the human reviewer

**Customer Order Information**

The AI Agent has access to a dedicated tool that retrieves relevant customer backend order information.

This allows the drafting process to incorporate details such as:

- Customer order information
- Order status
- Other available order details relevant to the support request

The retrieved information is combined with the incoming customer query to generate a more relevant and context-aware response.

Once the draft is prepared, it is returned to the parent workflow for presentation through Slack.

### 3. Slack Interactive Review & Action Handling

**Human-in-the-Loop Workflow**

This workflow provides the human review interface and handles the actions selected by the support agent.

The generated email draft is posted to Slack as an interactive message containing three actions.

#### Send

When the support agent approves the draft:

1. The Slack interaction webhook receives the action.
2. The incoming payload is validated.
3. The approved draft is passed to Gmail.
4. Gmail sends the reply to the customer.
5. The Slack message is updated to indicate that the email has been sent.

#### Cancel

When the support agent cancels the draft:

1. The cancellation action is received through the Slack webhook.
2. The process is stopped.
3. The Slack interface is updated to indicate that the action was cancelled.
4. No customer email is sent.

#### Re-prepare

When the support agent wants to modify the generated response:

1. The Re-prepare action opens a Slack modal.
2. The reviewer enters specific revision instructions, such as shortening the response or changing its tone.
3. The submitted feedback is passed back into the AI drafting sub-workflow.
4. A waiting message is displayed while the revised draft is generated.
5. The previous draft and waiting notifications are deleted from Slack.
6. The newly generated draft is posted with the same interactive actions.

This creates a revision loop in which human feedback directly influences the next AI-generated response.

## Human-in-the-Loop Decision Flow

The core decision process can be represented as:

**Incoming Customer Email → AI Processing → Customer Order Lookup → Email Draft Generation → Slack Review**

The human reviewer then selects one of three actions:

| Human Action | System Behaviour | Final Result |
|---|---|---|
| Send | Validates the approval and triggers Gmail | Email sent to customer |
| Cancel | Stops the sending process and updates Slack | Email not sent |
| Re-prepare | Collects feedback and runs the drafting workflow again | Revised draft returned to Slack |

The AI handles information processing and response preparation, while the human reviewer retains control over whether the response is sent.

## Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| AI Agent | Customer issue processing and email generation |
| Gmail | Incoming customer emails and outgoing replies |
| Slack | Interactive review, approval, cancellation, and revision |
| Slack Webhooks | Receives and routes interactive actions |
| Slack Modals | Collects human revision instructions |
| Google Sheets | Customer and order detail reference data |
| Code Nodes | Data cleaning, validation, transformation, and action handling |
| Structured Output Parser | Produces structured customer and issue information |
| Sub-workflows | Separates reusable email drafting logic from the main workflow |

## Architecture & Implementation

The project is organised into three workflows:

| Workflow | Responsibility |
|---|---|
| Incoming Email Processing | Receives emails, cleans data, extracts customer information, and validates the request |
| AI Drafting Engine | Retrieves relevant order information and generates or revises email drafts |
| Slack Review & Actions | Handles human approval, cancellation, revision, and email delivery |

The complete workflow architecture, implementation diagrams, Slack interaction output, and customer-order data evidence are included in the project documentation.

## Project Documentation

The detailed project documentation includes:

- Complete project overview
- Three-workflow architecture
- Incoming email processing
- AI drafting engine
- Customer order information retrieval
- Slack interactive review process
- Send, Cancel, and Re-prepare action handling
- Workflow architecture screenshots
- Slack output screenshot
- Customer order data screenshot

**[View Complete Project Documentation (PDF)](./pdf_documentation/ecommerce_customer_support_ai_agent_documentation.pdf)**

## Project Outcome

This project demonstrates how AI can assist customer support operations without removing human control from important customer-facing decisions.

By combining structured email processing, customer-order information retrieval, reusable AI drafting, and interactive Slack actions, the system creates a controlled workflow for preparing and reviewing customer support responses.

The Human-in-the-Loop design ensures that AI-generated responses are reviewed by a human before delivery, while also allowing reviewers to request revisions without restarting the entire process.

**The result is an AI-assisted customer support workflow that combines automation, contextual response generation, human approval, and controlled email delivery.**
