# ai-gmail-smart-labeler
AI-powered Gmail email classification and automatic labeling using Claude and n8n.

## Problem
Managing a growing Gmail inbox manually is time-consuming and makes it difficult to organize emails consistently.

## Solution
This workflow uses Claude AI to classify incoming emails and automatically applies custom Gmail labels using the Gmail API.

## Tech
- n8n
- Gmail API
- Anthropic Claude
- JavaScript

## Workflow
Gmail Trigger
→ Claude
→ Get Labels
→ Match Label
→ Apply Label

![Workflow](AI%20Email%20Classification%20System.png)

## Demo

![Demo](demo.gif)

## Features
- AI-powered email classification
- Dynamic Gmail label lookup
- Automatic Gmail labeling
- No hardcoded label IDs
- Easily extensible for summaries, task extraction, and prioritization

## Setup
1. Clone this repository
2. Import `gmail-smart-labeler.json` into n8n
3. Connect Gmail OAuth
4. Connect Anthropic API
5. Create Gmail labels
6. Activate workflow

## Future Improvements
- Email summarization
- Priority detection
- Task extraction
- Daily digest
- Calendar integration

**Design Decision**: Gmail reserves certain system label names (e.g. Social, Promotions, Updates). To avoid conflicts with built-in categories, this workflow uses custom user labels such as Socials and Travels.
