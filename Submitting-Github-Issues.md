This page provides instructions for creating the required debug ZIP file when submitting an OpenNept4une GitHub issue.

## Run the debug script
 1. SSH to your printer as user `mks`
 2. Type the command; 
      ```bash
      opennept4une
      ```
 3. Enter option number for `* Advanced Options Menu *`
 4. Then select `Create Github Issue Zip`
 5. In a web browser, access your printers `fluidd` web interface
 6. Navigate to the `Configuration` tab on the vertical left-hand navigation bar.
 7. Click the `debug_files` folder, then left-click the latest `.zip` file to download
- Note: browsers such as Chrome may require you to `Keep` the download in the top right corner.
---

Source code for the Debug ZIP script: http://github.com/OpenNeptune3D/OpenNept4une/blob/main/img-config/github-issue-debug.sh
