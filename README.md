# Customer Support Assistant

An automated customer support assistant built with **n8n** and **Webhooks**.

## About the Project

This project automates basic customer support by receiving messages, identifying customer intent, and returning appropriate responses.

It was developed as a practical project to explore workflow automation, conditional logic, and webhook integrations using n8n.

## Features

- Receives customer messages through a Webhook.
- Supports manual testing through a Manual Trigger.
- Validates incoming messages.
- Identifies requests about services and business hours.
- Provides a general response for other inquiries.
- Returns responses in JSON format.

## Workflow Logic

The workflow processes messages through three possible response paths:

1. **Services:** Answers questions about available services.
2. **Business Hours:** Provides business operating hours.
3. **General Response:** Handles messages that do not match the previous conditions.

## Technologies Used

- n8n
- Webhooks
- HTTP POST
- JSON
- PowerShell

## Testing

The workflow was tested locally using PowerShell HTTP POST requests.

All three response paths were successfully tested:

- Services request.
- Business hours request.
- General inquiry.

## Current Project Status

- [x] Workflow structure completed.
- [x] Webhook configured.
- [x] Conditional logic implemented.
- [x] Three response paths tested.
- [x] JSON responses validated.
- [ ] WhatsApp integration.
- [ ] Production deployment.

## Future Improvements

- Integrate with the WhatsApp Business Platform.
- Expand customer intent recognition.
- Add more automated responses.
- Improve error handling.

## Author

**Automation Development Project**

Built with n8n.
