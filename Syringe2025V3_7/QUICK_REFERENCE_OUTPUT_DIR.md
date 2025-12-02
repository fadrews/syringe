# Quick Reference: Output Directory Configuration

## TL;DR - How to Change Where Files Are Saved

### Step 1: Open Config File
Open `viscosity_config.json` in any text editor (Notepad, VS Code, etc.)

### Step 2: Find This Line
```json
"output_directory": "C:\\Users\\Public",
```

### Step 3: Change the Path
```json
"output_directory": "YOUR\\DESIRED\\PATH",
```

### Step 4: Save and Run
Save the file and run the program. Done! ✅

---

## Common Paths Examples

### Windows Paths (use double backslashes \\)

**Public folder (default)**:
```json
"output_directory": "C:\\Users\\Public"
```

**Your desktop**:
```json
"output_directory": "C:\\Users\\YourUsername\\Desktop\\Data"
```

**Your documents**:
```json
"output_directory": "C:\\Users\\YourUsername\\Documents\\ViscosityData"
```

**External drive**:
```json
"output_directory": "D:\\Research\\Viscosity"
```

**Network drive**:
```json
"output_directory": "\\\\ServerName\\ShareName\\Data"
```

### Using Variables (automatically expanded)

**User profile**:
```json
"output_directory": "%USERPROFILE%\\Documents\\Data"
```
Expands to: `C:\Users\YourUsername\Documents\Data`

**Home directory**:
```json
"output_directory": "~/Documents/ViscosityData"
```
Expands to: `C:\Users\YourUsername\Documents\ViscosityData`

---

## What Happens When You Change It?

1. ✅ Program reads your new path from config file
2. ✅ Creates the directory if it doesn't exist
3. ✅ Tests if it can write to that location
4. ✅ Saves all data files there
5. ⚠️ If it fails, falls back to current directory

---

## Verification

### Check at Startup
Look for this in the console:
```
✅ Output directory ready: C:\Users\Public
✅ Write access confirmed for: C:\Users\Public
```

### Check When Saving
The dialog shows:
```
Data saved to:
viscosity_data_P001_20251030_143022.csv
```

Full path is: `{your_output_directory}\viscosity_data_P001_20251030_143022.csv`

---

## Troubleshooting

### ❌ "Permission denied"
**Fix**: Use a location where you have write access, like:
- `C:\Users\Public` (always works)
- Your Documents folder
- Your Desktop

### ❌ "Path not found"
**Fix**: Make sure the parent folders exist. For example:
- ❌ `"C:\\Data\\Viscosity"` (if C:\Data doesn't exist)
- ✅ `"C:\\Users\\Public\\Viscosity"` (C:\Users\Public always exists)

### ❌ "Falling back to current directory"
**Fix**: Check the path in your config file:
- Use double backslashes: `\\` not `\`
- Verify the path is spelled correctly
- Make sure you have permissions

---

## Pro Tips

### Organize by Date
Change the config before each experiment session:
```json
"output_directory": "C:\\Users\\Public\\2025-10-30"
```

### Organize by Participant
Use participant-specific folders:
```json
"output_directory": "C:\\Users\\Public\\P001"
```

### Backup Strategy
Save to a local folder, then copy to network/cloud later:
```json
"output_directory": "C:\\Users\\Public\\ViscosityTemp"
```

---

## Summary Table

| What You Want | What To Put in Config |
|---------------|----------------------|
| Default (Public folder) | `"C:\\Users\\Public"` |
| Your Desktop | `"%USERPROFILE%\\Desktop\\Data"` |
| Your Documents | `"%USERPROFILE%\\Documents\\Data"` |
| D: drive | `"D:\\ViscosityData"` |
| Network drive | `"\\\\Server\\Share\\Data"` |
| Current folder | `"."` |

---

## Still Stuck?

1. Try the default: `"C:\\Users\\Public"`
2. Check if your path uses `\\` instead of `\`
3. Run the program and look for error messages in the console
4. Read the full guide: `OUTPUT_DIRECTORY_README.md`

---

**Remember**: The change only applies when you start the program. Edit the config file, save it, then run the program!
