# Tech Journal: Windows Apache Logs

**Course:** CSI-230/SYS-320-01 - Linux/Unix Programming/Automation and Scripting  
**Date:** September 22, 2025  
**Assignment:** Windows Apache Logs  
**Author:** [Your Name]

---

## Objective

This assignment focuses on setting up XAMPP on Windows, creating a basic web server, and analyzing Apache logs using PowerShell. The goal is to gain hands-on experience with web server logging, log analysis, and PowerShell scripting.

---

## Part 1: XAMPP Setup on Windows

### Installation Steps

1. **Started Windows VM**
   - Ensured VM was running properly before installation

2. **Downloaded and Installed XAMPP**
   - Source: https://www.apachefriends.org
   - Installation notes:
     - Accepted UAC warning
     - Selected only required components: Apache, MySQL, PHP, phpMyAdmin
     - Completed installation wizard
     - Allowed services through firewall (Private & Public networks)

3. **Started Services**
   - Launched XAMPP Control Panel
   - Started Apache service
   - Started MySQL service
   - Confirmed firewall access for both services

4. **Verified Installation**
   - Navigated to `http://localhost` in browser
   - Confirmed XAMPP default page loaded successfully

---

## Part 2: Creating Web Pages

### Setup Process

1. **Prepared Web Root**
   - Navigated to `c:\xampp\htdocs`
   - Deleted default files
   - Enabled "File name extensions" in File Explorer for better visibility

2. **Created Main Page**
   - Created `index.html` in htdocs folder
   - Added navigation links to page1, page2, and page3

3. **Created Sub-Pages**
   - Created `page1.html`, `page2.html`, and `page3.html`
   - Each page included a link back to the main page
   - Maintained consistent navigation structure

4. **Testing**
   - Retrieved IP address using `ipconfig` command
   - Accessed webpage from local browser
   - Tested all navigation links
   - Verified all pages loaded correctly:
     - index.html ✓
     - page1.html ✓
     - page2.html ✓
     - page3.html ✓

### Deliverable 1

**Screenshot:** Access to web page from browser
- Successfully loaded all pages
- All navigation links functional

---

## Part 3: Generating Test Logs

### Creating 404 Errors

1. **Local 404 Generation**
   - Intentionally accessed non-existent pages
   - Generated at least 5 "Not Found" errors from local IP

2. **Remote 404 Generation**
   - Collaborated with lab partner to access my IP
   - Alternative: Used Ubuntu VM
   - Generated minimum 5 "Not Found" errors from different IP address

---

## Part 4: Apache Log Analysis with PowerShell

### Environment Setup

- Launched **PowerShell ISE as Administrator**
- Navigated to Apache logs folder: `c:\xampp\apache\logs`

### Log Analysis Commands

#### Deliverable 2: List All Apache Logs
```powershell
Get-ChildItem -Path c:\xampp\apache\logs -Filter *.log
```

**Purpose:** Display all log files in the Apache logs directory

---

#### Deliverable 3: Display Last 5 Log Entries
```powershell
Get-Content c:\xampp\apache\logs\access.log -Tail 5
```

**Purpose:** Show only the most recent 5 entries from the access log

---

#### Deliverable 4: Filter 404 and 400 Errors
```powershell
Get-Content c:\xampp\apache\logs\access.log | Select-String -Pattern "404|400"
```

**Purpose:** Display only logs containing HTTP 404 (Not Found) or 400 (Bad Request) status codes

---

#### Deliverable 5: Filter Out Successful Requests
```powershell
Get-Content c:\xampp\apache\logs\access.log | Select-String -Pattern "200" -NotMatch
```

**Purpose:** Show all requests that did NOT return HTTP 200 (OK) status

---

#### Deliverable 6: Search Error Logs
```powershell
Get-ChildItem -Path c:\xampp\apache\logs -Filter *.log | Get-Content | Select-String -Pattern "error"
```

**Purpose:** Extract all lines containing the word "error" from all .log files

---

#### Deliverable 7: Extract 404 IP Addresses
```powershell
Get-Content c:\xampp\apache\logs\access.log | Select-String -Pattern "404" | ForEach-Object { ($_ -split " ")[0] }
```

**Purpose:** Display only the IP addresses that received 404 responses

---

#### Deliverable 8: Count Unique IPs with 404s
```powershell
$ips = Get-Content c:\xampp\apache\logs\access.log | Select-String -Pattern "404" | ForEach-Object { ($_ -split " ")[0] }
$ips | Group-Object | Select-Object Name, Count
```

**Purpose:** Count the number of 404 errors per unique IP address

---

## Part 5: PowerShell Functions

### Custom Log Analysis Function

Created a reusable function to analyze Apache logs based on multiple criteria.

#### File: Apache-Logs.ps1
```powershell
function Get-ApacheLogsByFilter {
    param(
        [Parameter(Mandatory=$true)]
        [string]$Page,
        
        [Parameter(Mandatory=$true)]
        [string]$HTTPCode,
        
        [Parameter(Mandatory=$true)]
        [string]$Browser
    )
    
    # Read the access log
    $logPath = "c:\xampp\apache\logs\access.log"
    $logs = Get-Content $logPath
    
    # Filter logs by page, HTTP code, and browser
    $filteredLogs = $logs | Where-Object {
        $_ -match $Page -and 
        $_ -match " $HTTPCode " -and 
        $_ -match $Browser
    }
    
    # Extract IP addresses
    $ips = $filteredLogs | ForEach-Object {
        ($_ -split " ")[0]
    }
    
    # Count occurrences
    $ipCounts = $ips | Group-Object | Select-Object Name, Count
    
    return $ipCounts
}
```

#### File: main.ps1
```powershell
# Import the Apache-Logs function
. .\Apache-Logs.ps1

# Example usage
$results = Get-ApacheLogsByFilter -Page "index.html" -HTTPCode "200" -Browser "Chrome"

Write-Host "IP addresses that accessed index.html with Chrome and got 200 OK:"
$results | Format-Table -AutoSize
```

### Function Explanation

**Inputs:**
1. `$Page` - The page visited or referred from (e.g., index.html, page1.html)
2. `$HTTPCode` - HTTP response code (e.g., 200, 404, 400)
3. `$Browser` - Name of the web browser

**Output:**
- IP addresses matching all criteria
- Count of requests per IP address

**Features:**
- Uses dot-sourcing for modular code organization
- Leverages PowerShell pipeline for efficient data processing
- Groups and counts IP addresses for analysis
- Flexible filtering based on multiple parameters

---

## Deliverable 9: GitHub Repository

**Repository Link:** [GitHub Repository URL]

**Files Submitted:**
- `Apache-Logs.ps1` - Function definition
- `main.ps1` - Main execution script
- `README.md` - Documentation

---

## Key Takeaways

### Technical Skills Developed

1. **Web Server Management**
   - XAMPP installation and configuration
   - Apache service management
   - Understanding web root directory structure

2. **Log Analysis**
   - Reading and interpreting Apache access logs
   - Understanding HTTP status codes
   - Identifying patterns in server logs

3. **PowerShell Scripting**
   - File system navigation and manipulation
   - Text processing with `Select-String`
   - Pipeline operations
   - Function creation and modularization
   - Regular expressions for pattern matching

### Important Concepts

- **HTTP Status Codes:**
  - 200: OK (successful request)
  - 400: Bad Request (client error)
  - 404: Not Found (requested resource doesn't exist)

- **Log Analysis Benefits:**
  - Security monitoring
  - Traffic analysis
  - Debugging web applications
  - Understanding user behavior

---

## Challenges and Solutions

### Challenge 1: Firewall Configuration
**Issue:** Apache couldn't be accessed from other machines  
**Solution:** Allowed Apache through Windows Firewall for both Private and Public networks

### Challenge 2: IP Address Extraction
**Issue:** Log format made it difficult to extract just IP addresses  
**Solution:** Used string splitting with `($_ -split " ")[0]` to get the first field

### Challenge 3: Function Modularity
**Issue:** Needed to call function from separate file  
**Solution:** Used dot-sourcing (`. .\Apache-Logs.ps1`) to import function into main script

---

## Future Applications

This assignment's skills are applicable to:

- **Security Analysis:** Identifying suspicious access patterns or attack attempts
- **Performance Monitoring:** Analyzing server load and response times
- **User Analytics:** Understanding which pages are most accessed
- **Troubleshooting:** Debugging web application issues using log data
- **Automation:** Creating automated log analysis and alerting systems

---

## References

- XAMPP Documentation: https://www.apachefriends.org
- Apache HTTP Server Documentation
- PowerShell Documentation: Microsoft Learn
- HTTP Status Codes: RFC 7231

---

## Appendix: Useful Commands

```powershell
# Navigate to Apache logs
cd c:\xampp\apache\logs

# View all log files
Get-ChildItem *.log

# Real-time log monitoring
Get-Content access.log -Wait -Tail 10

# Export filtered logs to file
Get-Content access.log | Select-String "404" | Out-File 404_errors.txt

# Get unique IP addresses
Get-Content access.log | ForEach-Object { ($_ -split " ")[0] } | Select-Object -Unique
```

---

**End of Journal Entry**
