# Learning Guide: Artifacts to Find
The artifacts to find are listed in both the LTrace Behavioral Report and in the professor's [Learning Guide: Interpreting ltrace Malware Analysis Results](https://docs.google.com/document/d/1P3bxxeOQ_uXQkSjxM0-Cx_doPP5CgShHx9HJt_YWZoc/edit?tab=t.0).

## Artifacts to Find Tables

File Path | Purpose
-- | --
/tmp/test_script.sh | Executable shell script for execution simulation
/tmp/.bashrc_test | Simulated shell profile modification for persistence
/tmp/test.service | Systemd service file for persistence
/tmp/crontab_test | Cron job entry for scheduled persistence
/tmp/temp_data.dat | Temporary file for defense evasion demonstration
/var/tmp/cache.dat | Alternative temp location for defense evasion
/tmp/test_file.txt | File operations demonstration
/tmp/test_renamed.txt | File rename operation demonstration
/tmp/test_dir/ | Directory operations demonstration


File | Original Permissions | Purpose
-- | -- | --
/tmp/test_script.sh | Default (0644) | Make executable
/tmp/test_file.txt | Default | Standard file permissions


File Path | Access Type | Purpose
-- | -- | --
/etc/passwd | Read | Account discovery
/etc/passwd | Read | Credential access simulation
/etc/shadow | Attempted Read | Password hash access (fails without root)
Home Directory | Directory Listing | Check for SSH credentials

## Bash Script to Locate Artifacts
I created a [bash script](https://github.com/savannahc502/Learning_LTrace_DynamicAnalysis/blob/main/read_found_artifacts.sh) that uses the `cat` command to read the content of the files used by the malware.

However, some of the artifacts listed in the "to find" tables were not found after running the script. This is because after running the malware, the remaining files on the system are: 
* /tmp/test_script.sh - Executable shell script
* /tmp/.bashrc_test - Shell profile modification
* /tmp/test.service - Systemd service file
* /tmp/crontab_test - Cron job entry
* /tmp/test_renamed.txt - Renamed file

This is why the output of the script may be "No such file or directory" for some of the file names listed in the previous section. The malware will create files and then delete them to try and cover its tracks. 