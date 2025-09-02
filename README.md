# Build Logger 🛠️📊 <img src="https://github.com/user-attachments/assets/671fc71c-3d65-4a2b-afca-8157b6bb2651" alt="Icon" width="20" height="20" style="border-radius: 50%;">  

<p align="center">
  <img src="https://github.com/user-attachments/assets/70488be6-5b5c-4d4e-9329-b6f3becb0d11" alt="Image" style="width:50%; height:auto;">
</p>  

[![Node.js](https://img.shields.io/badge/Node.js-16%2B-green?style=flat-square)](https://nodejs.org/)  
[![VS Code](https://img.shields.io/badge/VS%20Code-1.75%2B-blue?style=flat-square)](https://code.visualstudio.com/)  
[![Build Status](https://img.shields.io/badge/Build-Passing-pink?style=flat-square)](https://github.com/shantanu2002git/Build-Logger-AI/actions)  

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
