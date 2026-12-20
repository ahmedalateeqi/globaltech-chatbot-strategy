# GlobalTech Retail — Multi-Lingual Chatbot Strategy & Gemini Prototype

Repository containing the executive strategy memo and Gemini API prototype prepared for **GlobalTech Retail** on behalf of **NexusGen AI**.

## Repository Structure

```text
globaltech-chatbot-strategy/
├── src/
│   └── gemini_bot_prototype.py
├── docs/
│   └── strategy_memo.md
├── data/
│   └── sample_translations.csv
├── .env.example
└── README.md
```

## Quick Start

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(or `pip install google-generativeai`)*
2. Configure environment variables:
   ```bash
   cp .env.example .env
   # Add your GEMINI_API_KEY value
   ```
3. Run the prototype:
   ```bash
   python src/gemini_bot_prototype.py
   ```
