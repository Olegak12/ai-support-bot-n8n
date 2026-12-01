# AI Support Bot — Demonstration Scenarios

This document describes the main customer support scenarios tested in the AI Support Bot MVP.

## 1. Order Status Inquiry

**Customer message:**

"Where is my order #ORDER-EXAMPLE?"

**System behavior:**
- Identifies the request as an order inquiry.
- Routes it to the Orders department.
- Requests a verification code.
- Checks the order number and verification code against Google Sheets.
- Returns verified order information.

**Result:** Successful order verification and information retrieval.

## 2. Payment Information

**Customer message:**

"What payment methods are available?"

**System behavior:**
- Routes the request to Finance.
- Generates a relevant response using the Finance agent.
- Returns the answer through Telegram.

**Result:** Successful financial information inquiry.

## 3. Product Consultation

**Customer message:**

"What Xiaomi smartphones are available?"

**System behavior:**
- Routes the request to Sales.
- Identifies the product selection category.
- Asks clarifying questions to understand customer preferences.

**Result:** Successful conversational product consultation.

## 4. Technical Support

**Customer message:**

"My smartphone cannot connect to Wi-Fi after an update."

**System behavior:**
- Routes the request to Technical Support.
- Identifies the connection problem.
- Requests the device model.
- Suggests an initial troubleshooting step.

**Result:** Successful technical support interaction.

## 5. Warranty Inquiry

**Customer message:**

"My smartphone stopped working after two months. Can I request warranty service?"

**System behavior:**
- Routes the request to Warranty.
- Identifies the warranty repair category.
- Requests additional purchase and device information.

**Result:** Successful warranty inquiry.

## 6. Account Support

**Customer message:**

"I forgot my password and cannot receive the password reset email."

**System behavior:**
- Routes the request to Account Support.
- Identifies the password reset category.
- Provides initial troubleshooting recommendations.

**Result:** Successful account support interaction.

## 7. Complaint Processing

**Customer message:**

"I want to complain about the delayed delivery of order #ORDER-EXAMPLE. Verification code: ****."

**System behavior:**
- Routes the request to Complaints.
- Verifies the order using Google Sheets.
- Allows ticket creation only after successful verification.
- Creates or retrieves the support ticket.
- Returns the ticket reference to the AI agent.

**Result:** Successfully registered a complaint.

Example ticket reference: `TICKET-EXAMPLE`.

### Security test

An invalid verification code was also tested.

**Expected behavior:**
- Verification returns false.
- Ticket creation is blocked.
- The customer receives an explanation.

## 8. General Customer Inquiry

**Customer message:**

"Where is your store located?"

**System behavior:**
- Routes the request to First Line.
- Provides a general response.
- Requests the customer's city when additional location information is needed.

**Result:** Successful general inquiry handling.

## Summary

The MVP demonstrates:

- Multi-agent customer support architecture.
- AI-powered classification and routing.
- Integration with Telegram.
- Google Sheets data retrieval.
- Order verification.
- Conditional complaint ticket creation.
- Context storage using n8n Data Tables.
- Specialized AI agents for eight departments.

The project is a demonstration MVP. Production deployment, additional integrations and advanced multi-turn conversation scenarios require further configuration and testing.
