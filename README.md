
# Alpha AI Results Bot

Alpha AI Results Bot is an AI-powered assistant that retrieves student examination results
from Google Sheets and delivers them to parents/guardians via WhatsApp.

## Features
- Phone-number based result lookup
- Supports First Term, Second Term, and Third Term sheets
- Handles multiple students per parent
- Automatic resit notification for subjects below 50
- Comparative analysis across terms
- WhatsApp-ready formatted output
- Designed for n8n workflow automation

## Project Structure
```
alpha-ai-results-bot/
│
├── README.md
├── architecture.png
├── workflow_diagram.png
├── sample_prompts.txt
├── system_prompt.txt
├── roadmap.md
└── n8n_workflow_example.json
```

## How It Works
1. Parent sends a message on WhatsApp.
2. Alpha AI asks for the parent's phone number.
3. The system checks the First, Second, and Third Term sheets.
4. User selects the desired term.
5. The bot retrieves the student's results.
6. If any subject score < 50, a resit notice is added.
7. If later terms are selected, the bot generates a comparative analysis.

## Tech Stack
- n8n (workflow automation)
- Google Sheets (data storage)
- WhatsApp API
- AI Agent (prompt-based logic)

## Example Output
Parent: Mr. Johnson
Student: David Johnson

Maths: 45
English: 67
Physics: 78
Chemistry: 55

Total Score: 245
CGPA: 3.2

Note: The student will have to take a resit examination in Maths.
