# Unread Email Summariser
An n8n workflow that finds up to five unread Gmail messages when manually triggered.
It uses an OpenAI model to create a one-line summary of no more than 20 words per email.
The workflow combines the summaries into a single message.
It emails the combined summaries; configure Gmail and OpenAI credentials in n8n before running.

## n8n Workflow

![n8n workflow](assets/n8n-workflow.png)

## Output

Example email containing the five generated summaries:

![Example summary email](assets/output-example.png)