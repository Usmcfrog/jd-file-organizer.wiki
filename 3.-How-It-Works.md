JD File Organizer processes files in 4 steps:

1. **OCR Extraction**: Text is extracted from each PDF or image.
2. **LLM Classification**: The content is passed to a local LLM, which suggests the best Johnny.Decimal code.
3. **User Review**: The user can correct the suggested folder. Corrections are logged.
4. **Auto-Learning**: Future prompts include recent corrections, improving accuracy over time.

### Johnny.Decimal System

JD File Organizer is designed around the [Johnny.Decimal](https://johnnydecimal.com/) method for organizing everything.
- Your folder structure is defined in `jd_structure.json`.
- The tool can handle deeply nested, tree-structured hierarchies.
