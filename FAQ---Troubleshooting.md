# FAQ / Troubleshooting

### The program says 'All files processed' but doesn't exit
- Check for errors in the terminal.
- Make sure you close the GUI window.

### Files are moved to the wrong folder or disappear
- Double-check your `preferences.json` destination.
- Use the log/debug print statements in `move_file_to_folder`.

### LLM always picks Inbox
- Add more correction examples or update canonical prompt samples.
- Check that your model is loading correctly.

*Open an issue if you’re stuck!*
