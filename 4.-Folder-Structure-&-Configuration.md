## jd_structure.json

Defines your Johnny.Decimal folder tree. Each folder has a code and description.
Example:
```json
{
  "name": "Organized Cabinet",
  "children": [
    {
      "name": "11 Personal & Family Administration",
      "children": [
        { "name": "11.01 Inbox" },
        { "name": "11.22 Medical Records" }
      ]
    }
  ]
}
```

### preferences.json

Configures the destination folder and LLM model location:

```bash
{
  "destination_folder": "F:/Organized Cabinet",
  "llm_model_path": "models/mistral-7b-instruct-v0.2.Q5_K_M.gguf"
}
