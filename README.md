# AI Document Filtering & Classification (Example used - Game patch notes)

## Overview
This project filters and classifies Steam news posts using a Gemini LLM.

- Verifies whether a post is a patch note
- Extracts structured changes (bug, feature, balance_change)
- Outputs structured JSON
- Logs all LLM responses for traceability

## Project Structure
- `filter_patch_notes.py` – Main execution file
- `gpt_api.py` – Gemini API integration
- `prompts.py` – System and user prompt construction
- `file_handler.py` – JSON import/export logic
- `game_data.py` – Data models
- `logger.py` – Stdout logging to file

## Requirements
- Python 3.13
- Gemini API Key

## Setup

1. Create virtual environment:

       python -m venv venv


2. Activate:

   Windows:

   `venv\Scripts\activate`


   Mac/Linux:

   `source venv/bin/activate`


3. Install dependencies:

       pip install -r requirements.txt


4. Add environment variable:

   Create a `.env` file in the root directory:


   API_KEY=your_gemini_api_key


## Run

    python filter_patch_notes.py


By default:
- Input: `sample/raw_news`
- Output: `sample/llm_filtered`
- Logs: `output/logs/llm_filter.log`

## Output

For each valid patch note:
- Structured classification (bug, feature, balance_change)
- JSON output file
- Full execution log with LLM responses