Customer Support Assistant
A rule-based customer support assistant built with n8n and Webhooks. It receives customer messages, checks their content against configured conditions, and returns an appropriate response in JSON format.

This project was built as a practical exercise in workflow automation, conditional logic, input validation, and webhook communication.
Features
- Greeting recognition: recognizes common greetings such as hello, hi, hey, and good morning.
- Services requests: identifies messages containing the keyword services.
- Business hours: identifies messages containing the keyword hours.
- Human support requests: recognizes common phrases asking to speak with a human representative. The workflow explains that a live transfer is not available yet; it does not perform a handoff.
- Input validation: checks for empty messages and trims whitespace before validation.
- General responses: returns a fallback response when a message does not match the configured conditions.
- JSON response: returns the assistant's answer in a JSON object through the Respond to Webhook node.
- Manual testing: includes a Manual Trigger path for testing within the n8n editor.
How It Works
![Customer Support Assistant Workflow](customer-support-assistant-workflow.png)
1. The workflow receives a customer message through an HTTP POST Webhook or through the Manual Trigger test path.
2. It prepares the message and checks whether the input is empty or contains only whitespace.
3. If the message is valid, the workflow checks the following intents in order:
   - Human support request
   - Greeting
   - Services request
   - Business hours request
   - General response (fallback)
4. The matching response node prepares the resposta_assistente field.
5. For Webhook requests, the Return Assistant Response node sends the result as JSON.
Example Request
The Webhook expects a JSON body with the mensagem_cliente field:
{
  "mensagem_cliente": "What are your business hours?"
}
Example Response
{
  "resposta_assistente": "Our business hours are Monday through Friday, from 8:00 AM to 6:00 PM. Please contact us if you need more information."
}
Requirements
- An n8n instance (the workflow was developed and tested locally).
- PowerShell or another HTTP client for sending test requests.
No third-party credentials are required for the current local tests.
Import and Test
1. Download the workflow JSON from this repository.
2. Import the JSON file into your n8n instance.
3. Open the Receive Customer Message node and copy its Test URL.
4. In n8n, start the Webhook test execution using the button shown in the editor (for example, Execute workflow from Webhook).
5. In PowerShell, replace the URL below with the Test URL copied from your Webhook node, then run the request:
$url = "PASTE_YOUR_WEBHOOK_TEST_URL_HERE"

$body = @{
    mensagem_cliente = "What are your business hours?"
} | ConvertTo-Json

Invoke-RestMethod -Uri $url -Method POST -ContentType "application/json" -Body $body
Start a new Webhook test execution before sending each new test request. The test URL is for local testing and is not a production endpoint.
Test Scenarios
The workflow was tested locally with these scenarios:
Scenario	Example message	Expected behavior
Greeting	Hello!	Returns a greeting response
Services	I want to know about our services.	Returns the services response
Business hours	What are your business hours?	Returns the business hours response
Human support	Can I speak to a human?	Explains that a human transfer is not available yet
General inquiry	I need some help.	Returns the general response
Empty input	An empty message or whitespace only	Requests that the customer send a message
Greeting + services request	Hello, I want to know about our services.	Returns the services response
Greeting + business hours request	Hello, what are your business hours?	Returns the business hours response


Current Limitations
- Intent recognition is based on configured keywords and regular expressions. It is not an AI-powered language understanding system.
- The workflow currently recognizes English phrases configured in its conditions.
- Human support requests are acknowledged, but there is no live-agent handoff.
- WhatsApp integration has not been implemented.
- The Webhook is configured for local testing and does not include authentication. Add appropriate authentication and other production safeguards before exposing an endpoint publicly.
- The workflow is exported inactive and is not a production deployment.
Future Improvements
- Integrate with the WhatsApp Business Platform.
- Add secure authentication and production-ready webhook protection.
- Expand intent recognition and supported languages.
- Implement a real handoff process to a human support agent.
- Add more detailed error handling and automated tests.
Technologies Used
- n8n — workflow automation
- Webhooks / HTTP POST — message intake
- JSON — request and response format
- PowerShell — local endpoint testing
Author
Built as a hands-on workflow automation portfolio project.
