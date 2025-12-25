📋 Overview

Task 1: Plagiarism Detector
Computes Minimum Edit Distance (MED) between student sentences and a database of original texts.
Flags potential plagiarism if MED ≤ a threshold (default: 3).
Generates a detailed Markdown report (plagiarism_report.md).
Uses a hash-table database for originals and efficient sentence splitting.

Task 2: Sentiment-Aware Conversational Agent
Analyzes user input sentiment using DistilBERT (or offline heuristic fallback).
Generates empathetic responses conditioned on sentiment using DialoGPT-medium.
Handles positive, negative, and neutral sentiments.


Additional features:

Unit tests for core functions (e.g., MED calculation, sentence splitting).
Full demo runner for both tasks.
Optional Gradio frontend: A colorful, tabbed UI for plagiarism checking and chatbot interaction (provides a shareable link in Colab).

⚙️ Requirements

Python 3.8+
Libraries: transformers, torch, gradio (installed automatically if missing via the notebook's setup cell).
No additional dependencies for core functionality; internet access required for model downloads (offline fallback available for sentiment analysis).

🛠️ Setup and Installation

Clone or download this repository.
Install dependencies (if not using the notebook's auto-install):textpip install transformers torch gradio
Open the notebook in Jupyter, Colab, or VS Code:
In Colab: Upload Plag detector & sent response.ipynb and run cells top-to-bottom.
Locally: Use jupyter notebook or jupyter lab.


Note: The setup cell is safe to rerun—it checks for missing packages and installs only if needed. For offline use, the sentiment task falls back to a heuristic without models.
🚀 How to Run
Running the Notebook

Run the Setup cell to ensure dependencies.
Run Imports and the task-specific code cells.
For demos:
Task 1 Demo: Run the run_task1() cell (uses default input; customize as needed). Outputs findings and saves plagiarism_report.md.
Task 2 Demo: Run the run_task2() cell (uses default input). Outputs sentiment and bot reply.

Run Unit Tests to verify core functions.
For the full back-to-back demo, run the Full Demo Execution cell.
For the interactive UI, run the Gradio Frontend cell—launches a web interface (public link in Colab).
