# AI Connect – Customer Support Assistant

A proof-of-concept customer support application built using TensorPass AI Connect and OpenRouter.

## Project Overview

This project explores how businesses can integrate AI-powered customer support into their websites using TensorPass AI Connect, allowing customers to connect their own AI provider.

## Features

- AI-powered customer support interface
- TensorPass AI Connect Web Component integration
- OpenRouter authentication
- Real AI-generated responses
- Responsive customer support interface
- Support for order, payment, account and technical enquiries

## Technologies Used

- HTML5
- CSS3
- JavaScript
- TensorPass AI Connect
- OpenRouter
- Python HTTP Server

## Getting Started

Clone this repository or download the source files.

Navigate to the project directory and run:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

Select Sign in with OpenRouter, complete authentication and submit a support question.

## Testing Results

| Test Scenario | Result |
|---|---|
| AI Connect component rendering | Passed |
| OpenRouter authentication initiation | Passed |
| New-user onboarding | Required troubleshooting |
| AI provider connection | Passed |
| Customer support question submission | Passed |
| AI-generated response | Passed |

## Technical Observations

During initial OpenRouter authentication, the AI Connect interface remained in a waiting state while the new-user onboarding process was taking place.

After troubleshooting the authentication flow, I successfully connected OpenRouter and received an AI-generated response.

This highlighted an opportunity to improve authentication recovery and provide clearer guidance when onboarding interrupts the connection process.

The underlying cause has not been confirmed.

## Current Limitations

- The application does not connect to a live customer or order database.
- AI responses provide general support guidance.
- Authentication and AI responses were tested using Chrome on macOS.
- Native iOS wallet integration has not been tested.

## Future Improvements

- MCP-based customer support knowledge base
- Order-status lookup using sample data
- Improved authentication recovery guidance
- Human support escalation

## Acknowledgements

This project was developed while exploring the TensorPass AI Connect open-source project.

Official repository: https://github.com/tensorpass/aiconnect

## Author

Vinitha A
