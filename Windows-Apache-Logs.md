<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal: Windows Apache Logs</h1>
<p><strong>Course:</strong> CSI-230/SYS-320-01<br>
<strong>Date:</strong> September 22, 2025<br>
<strong>Author:</strong> [Your Name]</p>
<hr>
<h2>Objective</h2>
<p>Setup XAMPP web server on Windows and analyze Apache logs using PowerShell scripting.</p>
<hr>
<h2>Part 1: XAMPP Setup</h2>
<h3>Installation &amp; Configuration</h3>
<ul>
<li>Installed XAMPP from apachefriends.org</li>
<li>Selected components: Apache, MySQL, PHP, phpMyAdmin</li>
<li>Started Apache &amp; MySQL services</li>
<li>Allowed firewall access (Private &amp; Public networks)</li>
<li>Verified installation at <code>http://localhost</code></li>
</ul>
<p><strong>Key Path:</strong> <code>c:\xampp\htdocs</code></p>
<hr>
<h2>Part 2: Web Pages</h2>
<h3>Setup Steps</h3>
<ol>
<li>Cleared default files from <code>htdocs</code> directory</li>
<li>Created <code>index.html</code> with navigation links</li>
<li>Created <code>page1.html</code>, <code>page2.html</code>, <code>page3.html</code> with back links</li>
<li>Tested all pages using local IP from <code>ipconfig</code></li>
</ol>
<p><strong>Deliverable 1:</strong> Screenshot of working webpage</p>
<h3>Test Log Generation</h3>
<ul>
<li>Generated 5+ local 404 errors (non-existent pages)</li>
<li>Generated 5+ remote 404 errors (lab partner or Ubuntu VM)</li>
</ul>
<hr>
<h2>Part 3: PowerShell Log Analysis</h2>
<p><strong>Environment:</strong> PowerShell ISE (Administrator) in <code>c:\xampp\apache\logs</code></p>
<h3>Commands &amp; Deliverables</h3>

# | Task | Command
-- | -- | --
2 | List all logs | Get-ChildItem -Path c:\xampp\apache\logs -Filter *.log
3 | Last 5 entries | Get-Content access.log -Tail 5
4 | 404/400 errors | Get-Content access.log \| Select-String "404\|400"
5 | Non-200 logs | Get-Content access.log \| Select-String "200" -NotMatch
6 | Error keyword | Get-ChildItem *.log \| Get-Content \| Select-String "error"
7 | 404 IPs only | Get-Content access.log \| Select-String "404" \| ForEach-Object { ($_ -split " ")[0] }
8 | Count IPs | $ips \| Group-Object \| Select-Object Name, Count


<hr>
<h2>Real-World Applications</h2>
<ul>
<li><strong>Security:</strong> Detect attack patterns and suspicious IP addresses</li>
<li><strong>Analytics:</strong> Traffic analysis and popular page tracking</li>
<li><strong>Debugging:</strong> Troubleshoot errors using log data</li>
<li><strong>Automation:</strong> Automated monitoring and alerting systems</li>
</ul>
<hr>
<h2>Quick Reference</h2>
<pre><code class="language-powershell"># Navigate to logs
cd c:\xampp\apache\logs

# Real-time monitoring
Get-Content access.log -Wait -Tail 10

# Export filtered results
Get-Content access.log | Select-String "404" | Out-File 404_errors.txt

# Get unique IP addresses
Get-Content access.log | ForEach-Object { ($_ -split " ")[0] } | Select-Object -Unique
</code></pre>
<hr>
<p><strong>Resources:</strong> <a href="https://www.apachefriends.org/">XAMPP Documentation</a> | Apache HTTP Server | PowerShell (Microsoft Learn)</p></body></html><!--EndFragment-->
</body>
</html># Tech Journal: Windows Apache Logs

**Course:** CSI-230/SYS-320-01  
**Date:** September 22, 2025  
**Author:** [Your Name]

---

## Objective

Setup XAMPP web server on Windows and analyze Apache logs using PowerShell scripting.

---

## Part 1: XAMPP Setup

### Installation & Configuration

- Installed XAMPP from apachefriends.org
- Selected components: Apache, MySQL, PHP, phpMyAdmin
- Started Apache & MySQL services
- Allowed firewall access (Private & Public networks)
- Verified installation at `http://localhost`

**Key Path:** `c:\xampp\htdocs`

---

## Part 2: Web Pages

### Setup Steps
1. Cleared default files from `htdocs` directory
2. Created `index.html` with navigation links
3. Created `page1.html`, `page2.html`, `page3.html` with back links
4. Tested all pages using local IP from `ipconfig`

**Deliverable 1:** Screenshot of working webpage

### Test Log Generation
- Generated 5+ local 404 errors (non-existent pages)
- Generated 5+ remote 404 errors (lab partner or Ubuntu VM)

---

## Part 3: PowerShell Log Analysis

**Environment:** PowerShell ISE (Administrator) in `c:\xampp\apache\logs`

### Commands & Deliverables

| # | Task | Command |
|---|------|---------|
| **2** | List all logs | `Get-ChildItem -Path c:\xampp\apache\logs -Filter *.log` |
| **3** | Last 5 entries | `Get-Content access.log -Tail 5` |
| **4** | 404/400 errors | `Get-Content access.log \| Select-String "404\|400"` |
| **5** | Non-200 logs | `Get-Content access.log \| Select-String "200" -NotMatch` |
| **6** | Error keyword | `Get-ChildItem *.log \| Get-Content \| Select-String "error"` |
| **7** | 404 IPs only | `Get-Content access.log \| Select-String "404" \| ForEach-Object { ($_ -split " ")[0] }` |
| **8** | Count IPs | `$ips \| Group-Object \| Select-Object Name, Count` |

---

## Part 4: Custom Function

### Apache-Logs.ps1
```powershell
function Get-ApacheLogsByFilter {
    param(
        [string]$Page,        # e.g., "index.html"
        [string]$HTTPCode,    # e.g., "200", "404"
        [string]$Browser      # e.g., "Chrome"
    )
    
    $logs = Get-Content "c:\xampp\apache\logs\access.log"
    
    $ips = $logs | Where-Object {
        $_ -match $Page -and $_ -match " $HTTPCode " -and $_ -match $Browser
    } | ForEach-Object { ($_ -split " ")[0] }
    
    return $ips | Group-Object | Select-Object Name, Count
}
```

### main.ps1
```powershell
. .\Apache-Logs.ps1

$results = Get-ApacheLogsByFilter -Page "index.html" -HTTPCode "200" -Browser "Chrome"
$results | Format-Table -AutoSize
```

**Function Purpose:** Filter logs by page, HTTP code, and browser; return IP address counts

**Deliverable 9:** GitHub repository with `Apache-Logs.ps1`, `main.ps1`, and README

---

## Key Takeaways

### Skills Developed
- **XAMPP:** Installation, service management, web root structure
- **Log Analysis:** Apache logs, HTTP status codes, pattern recognition
- **PowerShell:** Pipelines, `Select-String`, functions, dot-sourcing

### HTTP Status Codes
- `200` - OK (Success)
- `400` - Bad Request (Client error)
- `404` - Not Found (Missing resource)

---

## Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Firewall blocking Apache | Allowed through Windows Firewall (both networks) |
| Extracting IPs from logs | Used `($_ -split " ")[0]` to grab first field |
| Function modularity | Dot-sourcing: `. .\Apache-Logs.ps1` |

---

## Real-World Applications

- **Security:** Detect attack patterns and suspicious IP addresses
- **Analytics:** Traffic analysis and popular page tracking
- **Debugging:** Troubleshoot errors using log data
- **Automation:** Automated monitoring and alerting systems

---

## Quick Reference

```powershell
# Navigate to logs
cd c:\xampp\apache\logs

# Real-time monitoring
Get-Content access.log -Wait -Tail 10

# Export filtered results
Get-Content access.log | Select-String "404" | Out-File 404_errors.txt

# Get unique IP addresses
Get-Content access.log | ForEach-Object { ($_ -split " ")[0] } | Select-Object -Unique
```

---

**Resources:** [[XAMPP Documentation](https://www.apachefriends.org/)](https://www.apachefriends.org) | Apache HTTP Server | PowerShell (Microsoft Learn)