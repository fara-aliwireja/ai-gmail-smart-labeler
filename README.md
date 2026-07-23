# ai-gmail-smart-labeler
AI-powered Gmail email classification and automatic labeling using Claude and n8n.

**Problem**
Managing Gmail manually is time-consuming.

**Solution**
Automatically classify incoming emails using Claude AI and apply Gmail labels dynamically.

**Tech**
- n8n
- Gmail API
- Anthropic Claude
- JavaScript

**Workflow**
Gmail Trigger
→ Claude
→ Get Labels
→ Match Label
→ Apply Label

**Design Decision**: Gmail reserves certain system label names (e.g. Social, Promotions, Updates). To avoid conflicts with built-in categories, this workflow uses custom user labels such as Socials and Travels.
