# Output Directory Configuration Guide

## Overview
The Phidget Viscosity Measurement System saves all data files to a configurable output directory. This guide explains how to configure and customize the output location.

## Default Behavior

### Default Location
By default, data files are saved to:
```
C:\Users\Public
```

This location is:
- ✅ Accessible to all users on Windows
- ✅ Doesn't require admin permissions
- ✅ Survives user account changes
- ✅ Easy to find and backup

### Configuration File
The output directory is controlled by the `viscosity_config.json` file:

```json
{
    "output_directory": "C:\\Users\\Public",
    ...
}
```

## Customizing the Output Directory

### Method 1: Edit Config File (Recommended)

1. Open `viscosity_config.json` in a text editor
2. Find the `output_directory` setting
3. Change the path to your desired location
4. Save the file

**Important**: Use double backslashes (`\\`) in Windows paths:
```json
"output_directory": "C:\\Users\\Public"
```

### Method 2: First Run Auto-Creation

If no `viscosity_config.json` exists, the program will:
1. Create a default config file with `C:\Users\Public` as output directory
2. Use these settings automatically

## Example Configurations

### Network Drive
```json
{
    "output_directory": "\\\\SERVER\\Share\\PhidgetData"
}
```

### User's Documents Folder
```json
{
    "output_directory": "C:\\Users\\YourUsername\\Documents\\ViscosityData"
}
```

### External Drive
```json
{
    "output_directory": "D:\\Research\\Viscosity"
}
```

### Using Environment Variables
```json
{
    "output_directory": "%USERPROFILE%\\Desktop\\Data"
}
```
This will expand to `C:\Users\YourUsername\Desktop\Data`

### Using ~ Shortcut (Cross-platform)
```json
{
    "output_directory": "~/Documents/ViscosityData"
}
```
- Windows: Expands to `C:\Users\YourUsername\Documents\ViscosityData`
- Mac/Linux: Expands to `/home/username/Documents/ViscosityData`

## Automatic Directory Creation

The program will:
1. ✅ Read the `output_directory` from config
2. ✅ Expand environment variables (like `%USERPROFILE%`)
3. ✅ Expand user paths (like `~`)
4. ✅ Create the directory if it doesn't exist
5. ✅ Test write permissions
6. ✅ Fall back to current directory if there are problems

## Error Handling

### Permission Denied
If the program can't access the configured directory:
```
⚠️ Permission denied creating directory: C:\Program Files\Data
   Falling back to current directory
```

**Solution**: Choose a directory where you have write permissions

### Invalid Path
If the path is invalid:
```
⚠️ Could not create output directory 'X:\InvalidPath': The system cannot find the path specified
   Falling back to current directory
```

**Solution**: Verify the path exists or can be created

### Network Drive Unavailable
If a network drive is not accessible:
```
⚠️ Cannot write to directory '\\SERVER\Share': Network path not found
   Falling back to current directory
```

**Solution**: Verify network connection and drive mapping

## Fallback Behavior

If the configured directory fails, the program will:
1. Print a warning message
2. Fall back to the current directory (where the script is located)
3. Continue running normally
4. Save files in the current directory

## Verifying the Output Directory

### At Startup
Check the console output:
```
✅ Output directory ready: C:\Users\Public
✅ Write access confirmed for: C:\Users\Public
```

### After Saving
Check the save confirmation dialog:
```
Data saved to:
viscosity_data_P001_20251030_143022.csv
```

The full path will be: `{output_directory}\viscosity_data_P001_20251030_143022.csv`

## File Naming Convention

Files are saved with this naming pattern:
```
viscosity_data_{ParticipantID}_{Timestamp}.csv
```

Example:
```
viscosity_data_P001_20251030_143022.csv
```

Breakdown:
- `viscosity_data_` - Prefix
- `P001` - Participant ID
- `20251030` - Date (YYYYMMDD)
- `143022` - Time (HHMMSS)
- `.csv` - File extension

## Best Practices

### 1. Use Accessible Locations
✅ **Good**:
- `C:\Users\Public`
- `C:\Data`
- `D:\Research`

❌ **Avoid**:
- `C:\Program Files` (requires admin)
- `C:\Windows\System32` (system folder)
- Network drives without guaranteed connectivity

### 2. Use Descriptive Paths
```json
{
    "output_directory": "C:\\Users\\Public\\ViscosityStudy_2025"
}
```

### 3. Regular Backups
Set up automatic backups of your output directory to prevent data loss.

### 4. Test Before Experiments
Run the program in simulation mode to verify the output directory works correctly.

## Troubleshooting

### Problem: Files Not Appearing in Expected Location

**Check 1**: Verify config file location
- Config file should be in the same directory as the Python script
- File must be named exactly `viscosity_config.json`

**Check 2**: Check console output at startup
```
✅ Output directory ready: C:\Users\Public
```

**Check 3**: Look for fallback messages
```
⚠️ Falling back to current directory
```

### Problem: Permission Errors When Saving

**Solution 1**: Use `C:\Users\Public` (default)
- This folder has appropriate permissions for all users

**Solution 2**: Create a dedicated data folder
```
C:\ViscosityData
```
Then set permissions appropriately.

**Solution 3**: Use your Documents folder
```json
{
    "output_directory": "C:\\Users\\YourUsername\\Documents"
}
```

### Problem: Network Drive Slow or Unreliable

**Solution**: Use local directory during data collection, then copy files to network drive afterward:
```json
{
    "output_directory": "C:\\Users\\Public\\ViscosityTemp"
}
```

Then manually move files to network storage when convenient.

## Advanced Configuration

### Separating Calibration and Data Files

Currently, calibration files are saved in the program directory while data files go to the configured output directory.

**Calibration files** (saved in program directory):
- `phidget_calibration.csv` (global calibration)
- `phidget_calibration_{ParticipantID}.csv` (per-participant)

**Data files** (saved in configured output directory):
- `viscosity_data_{ParticipantID}_{Timestamp}.csv`

### Organizing by Date or Participant

You can organize files by manually creating subdirectories:

**By Date**:
```json
{
    "output_directory": "C:\\Users\\Public\\Viscosity_2025-10-30"
}
```

**By Participant** (change before each participant):
```json
{
    "output_directory": "C:\\Users\\Public\\Participant_P001"
}
```

## Summary

### Quick Setup Checklist
- [ ] Decide where you want to save data files
- [ ] Edit `viscosity_config.json` 
- [ ] Set `output_directory` to your chosen path
- [ ] Use double backslashes in Windows paths
- [ ] Run the program to verify directory creation
- [ ] Check console for confirmation message

### Default vs Custom

| Aspect | Default (`C:\Users\Public`) | Custom Directory |
|--------|---------------------------|------------------|
| Setup | Automatic | Edit config file |
| Permissions | Always works | May need permissions |
| Organization | Simple | Can be customized |
| Accessibility | All users | Depends on path |

### Need Help?

If you encounter issues:
1. Check console output for error messages
2. Verify the path in `viscosity_config.json`
3. Ensure you have write permissions
4. Test with `C:\Users\Public` first
5. Check this README for solutions

---

**Note**: Changes to `output_directory` take effect the next time you run the program. You don't need to restart if you're just changing it between runs.
