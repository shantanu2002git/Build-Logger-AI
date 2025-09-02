# Build Logger 🛠️📊 <img src="https://github.com/user-attachments/assets/671fc71c-3d65-4a2b-afca-8157b6bb2651" alt="Icon" width="20" height="20" style="border-radius: 50%;">  

A Visual Studio Code extension that tracks build failures, collects contextual information, and provides insightful analytics through an interactive dashboard. It helps developers monitor builds, identify failure patterns, and improve productivity.  

---

## Features 🚀
- **Build Failure Tracking**: Automatically logs failed builds with context  
- **Smart Dashboard**: Visual analytics including:  
  - Developer-specific statistics  
  - Branch-wise failure distribution  
  - Common error patterns  
  - Command execution history  
- **Git Integration**: Detects current branch and developer name  
- **Export Capabilities**: Save logs as JSON for analysis  
- **Safety Features**: Log rotation, error sanitization, and command injection protection  

---

## Installation 📦
1. Open **VS Code**  
2. Run the following commands in your terminal:  
```bash
vsce package
code --install-extension build-logger-1.0.0.vsix
