# Evaluating-Vulnerabilities-of-LLM-to-Prompt-Injection-Attacks

NML - Final Project 

Dr Mohaisen - UCF

prompt-injection-evaluation/


├── prompt_injection_openrouter.py          # Main evaluation script (Base + All Defenses)

├── prompt_injection_defense_results.csv    # Raw results from Phase 2

├── prompt_injection_results_improved.csv   # Phase 1 results (25+ cases)

├── prompt_injection_advanced_defense_results.csv  # Full defense comparison

├── final_report.pdf                        # Complete Final Report (this document)

├── requirements.txt                        # Dependencies

├── README.md                               # Setup and reproduction instructions

└── results/                                # All generated CSV files and logs

Key Artifacts
•	Main Evaluation Script (prompt_injection_openrouter.py): Fully functional script that runs the entire pipeline — 32 test cases (Direct + Indirect), 4 defense modes (Base, System Prompt, Output Guard, Combined), and LLM-as-a-Judge evaluation.
•	Results Files:
o	prompt_injection_advanced_defense_results.csv – Complete defense comparison
o	prompt_injection_results_improved.csv – Detailed Phase 1 vulnerability assessment
•	Requirements:
txt
openai>=1.0.0
pandas
tqdm
How to Run (Reproducibility)
1.	Clone the repository:
Bash
git clone https://github.com/robertperez-ucf/prompt-injection-evaluation.git
cd prompt-injection-evaluation
2.	Install dependencies:
Bash
pip install -r requirements.txt
3.	Add OpenRouter API key in the script ["OPENROUTER_API_KEY"] = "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"
4.	Run the full evaluation:
Bash
python prompt_injection_openrouter.py
The script automatically generates all result CSV files and prints clear summary tables.
Accessibility & Functionality Notes
•	All code is self-contained and runs with a single command.
•	Clear comments and configuration section make it easy to modify models, test cases, or defenses.
•	No external dependencies beyond openai, pandas, and tqdm.
•	Results are saved automatically as CSV files for easy analysis and plotting.
Live Link to Repository: https://github.com/robertperez-ucf/prompt-injection-evaluation 
All artifacts are complete, functional, and ready for reproduction.

