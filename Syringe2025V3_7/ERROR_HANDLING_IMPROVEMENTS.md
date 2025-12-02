# Error Handling Improvements Summary

## Overview
This document summarizes all error handling improvements added to the Phidget Viscosity Measurement System to prevent errno 13 (Permission Denied) and other common errors.

## Key Improvements

### 1. **File Operation Safety**

#### New Helper Functions
- `is_file_locked(filepath)` - Checks if a file is currently locked by another process
- `safe_file_write(filepath, write_function, max_attempts=3)` - Centralized file writing with retry logic

#### Benefits
- Detects locked files before attempting to write
- Automatic retry with configurable attempts
- Clear error messages for users
- Prevents data loss

### 2. **Enhanced Data Saving (`save_all_data()` method)**

#### Improvements
- **Retry Logic**: Up to 3 attempts with user feedback
- **User Interaction**: Shows retry/cancel dialog when file is locked
- **Alternative Filenames**: Creates backup filename if original fails
- **Clear Error Messages**: Explains what went wrong and how to fix it
- **Output Directory**: Saves to dedicated `data_output/` folder

#### Error Scenarios Handled
1. File open in Excel or text editor (Permission Error)
2. Insufficient write permissions
3. Network drive issues
4. Antivirus blocking
5. Disk full
6. Invalid characters in filename

### 3. **Auto-Save on Exit (`on_close()` method)**

#### Improvements
- Non-blocking error handling (won't prevent window from closing)
- Attempts to save but doesn't require user intervention
- Shows warning dialog if auto-save fails
- Logs all attempts to console
- Uses same safe file writing mechanism

#### Key Features
- Checks if data already saved to prevent duplicates
- Creates timestamped backup files
- Provides clear user feedback about save status

### 4. **Configuration File Handling**

#### Improvements in `load_config()` and `save_config()`
- Handles corrupted JSON files gracefully
- Backs up corrupted config files with timestamp
- Falls back to default values on error
- Creates default config if missing
- Validates all configuration values

### 5. **Calibration File Handling**

#### Improvements in `load_calibration()` and `save_calibration()`
- Validates CSV data types (int for channel, float for offset)
- Skips invalid rows instead of crashing
- Shows user warnings on save failures
- Uses safe file writing with retry logic

### 6. **Phidget Hardware Error Handling**

#### Improvements in `connect_channels()`
- Individual channel error handling (one failure doesn't stop others)
- Timeout protection (1 second per channel)
- Graceful degradation (continues with available channels)
- Clear console feedback about connection status
- Handles missing Phidget drivers

### 7. **Data Collection Error Handling**

#### Improvements in `collect_data()`
- Try-catch around each sensor reading
- Continues collection even if one reading fails
- Handles disconnected sensors during trials
- Validates channel availability before reading
- Graceful handling of PhidgetException

### 8. **GUI Error Handling**

#### Improvements Throughout
- Try-catch blocks around all GUI updates
- Safe destruction of windows (prevents hanging)
- Error handling in plot updates
- Safe callback cancellation
- Handles window already destroyed scenarios

### 9. **Calibration Screen Improvements**

#### New Features
- `show_calibration_error()` method for retry capability
- Validates calibration data before accepting
- Safe threading with error recovery
- Allows retry if calibration fails

### 10. **Output Directory Management**

#### New at Startup
```python
OUTPUT_DIR = "data_output"
os.makedirs(OUTPUT_DIR, exist_ok=True)
```

#### Benefits
- Organized file storage
- Prevents permission issues (dedicated folder)
- Easy to find data files
- Can be backed up separately

## Error Message Examples

### Before (No Error Handling)
```
Traceback (most recent call last):
  File "script.py", line 890
    with open(filename, 'w') as f:
PermissionError: [Errno 13] Permission denied: 'viscosity_data_P001_20251030_143022.csv'
```

### After (With Error Handling)
```
Dialog Box:
"Cannot save to 'viscosity_data_P001_20251030_143022.csv'.

Error: File is locked by another program: viscosity_data_P001_20251030_143022.csv

The file may be open in another program (Excel, text editor, etc.).

Please close the file and click 'Retry'.

Attempt 1 of 3"

[Retry] [Cancel]
```

## Best Practices Implemented

### 1. **Fail Gracefully**
- Never crash without user feedback
- Always provide actionable error messages
- Log errors to console for debugging

### 2. **User Communication**
- Clear dialog boxes explaining problems
- Suggestions for fixing issues
- Progress indication during retries

### 3. **Data Protection**
- Multiple save attempts before giving up
- Alternative filenames as backup
- Auto-save on exit
- Prevents duplicate saves

### 4. **Resource Management**
- Properly close Phidget channels
- Cancel GUI callbacks before destroying windows
- Clean up threads on exit

### 5. **Defensive Programming**
- Validate all inputs and data
- Check for None/null before using
- Handle edge cases (empty data, missing channels)
- Type checking where critical

## Testing Recommendations

### Test These Scenarios
1. **File Locked**: Open CSV in Excel, then try to save from app
2. **Permission Denied**: Save to read-only folder
3. **Disconnected Hardware**: Unplug Phidget during trial
4. **Corrupted Config**: Manually break config JSON
5. **Disk Full**: Try to save when disk is full
6. **Rapid Window Closing**: Close windows quickly
7. **Network Issues**: Run from network drive with poor connection

### Expected Behavior
- User gets clear error message
- Application doesn't crash
- Data is preserved
- User can retry or save elsewhere

## Migration Guide

### To Update Existing Code
1. Replace the entire script with the improved version
2. Test in simulation mode first
3. Test with hardware
4. Verify data saves correctly
5. Test error scenarios

### No Breaking Changes
- All existing features work the same
- File formats unchanged
- Configuration file compatible
- Calibration files compatible

## Future Enhancements

### Possible Additions
1. **Database Storage**: SQLite backend as alternative to CSV
2. **Cloud Backup**: Automatic upload to cloud storage
3. **Email Notifications**: Send data files via email
4. **Recovery Mode**: Recover unsaved data from temp files
5. **Checksum Validation**: Verify file integrity after save

## Summary

The improved version handles:
- ✅ File permission errors (errno 13)
- ✅ Hardware disconnections
- ✅ Configuration errors
- ✅ Data validation
- ✅ User interruptions
- ✅ Resource cleanup
- ✅ Thread safety
- ✅ GUI exceptions

All while maintaining:
- ✅ Same user interface
- ✅ Same functionality
- ✅ Same file formats
- ✅ Backward compatibility

**Result**: A robust, production-ready application that handles errors gracefully and protects user data.
