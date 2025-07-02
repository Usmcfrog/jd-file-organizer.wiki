# Getting Started

### Prerequisites
- Python 3.9+ (recommend Miniconda/venv)
- Required dependencies (`pip install -r requirements.txt`)
- Download your LLM model (see README)

### Installation

```bash
git clone https://github.com/Usmcfrog/jd-file-organizer.git
cd jd-file-organizer
pip install -r requirements.txt

### Quick Start
Configure your folders in preferences.json.

Customize your Johnny.Decimal structure in jd_structure.json.

Run the app:

```bash
Copy
Edit
python main.py
Select files to organize. Review or correct the suggested folder as needed.



### **3. How It Works**

```markdown
# How It Works

JD File Organizer processes files in 4 steps:

1. **OCR Extraction**: Text is extracted from each PDF or image.
2. **LLM Classification**: The content is passed to a local LLM, which suggests the best Johnny.Decimal code.
3. **User Review**: The user can correct the suggested folder. Corrections are logged.
4. **Auto-Learning**: Future prompts include recent corrections, improving accuracy over time.

### Johnny.Decimal System

JD File Organizer is designed around the [Johnny.Decimal](https://johnnydecimal.com/) method for organizing everything.
- Your folder structure is defined in `jd_structure.json`.
- The tool can handle deeply nested, tree-structured hierarchies.

