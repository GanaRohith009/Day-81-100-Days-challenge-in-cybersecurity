# Day-81-100-Days-challenge-in-cybersecurity
## Day 81: DOM-Based XSS (Practical Session in DVWA)

### 🎯 Objective
To understand the mechanics of DOM-based Cross-Site Scripting by identifying sources and sinks within client-side JavaScript and demonstrating a session hijacking exploit.

### 🛠️ Lab Environment
* **Application:** DVWA (Damn Vulnerable Web App)
* **Security Level:** Low
* **Tools:** Browser DevTools, Local Python Server (for logging)

### 📝 Technical Breakdown

#### 1. Identification (The Source)
Observed that the `default` parameter in the URL was being reflected in a dropdown menu.
- **URL:** `.../vulnerabilities/xss_d/?default=English`
- **Source:** `document.location.href` (or `location.search`)

#### 2. Analysis (The Sink)
Inspected the source code to find the vulnerable logic:
```javascript
var lang = document.location.href.substring(document.location.href.indexOf("default=")+8);
document.write("<option value='" + lang + "'>" + decodeURI(lang) + "</option>");
