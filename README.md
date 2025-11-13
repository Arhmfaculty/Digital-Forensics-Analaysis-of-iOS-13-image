# 🕵️‍♂️ iPhone SE iOS 13 Forensic Examination

### 🔍 Overview
This repository documents my forensic examination of a **15GB ZIP image** extracted from an **iPhone SE running iOS 13.3.1**.  
The project was completed as part of my **Digital Forensics and Investigations (DFI)** final coursework.

Using **Magnet AXIOM** as the primary tool, I analyzed the logical iTunes backup to uncover user artifacts, communication patterns, and system configurations.  
This analysis demonstrates a complete forensic workflow — from data parsing to artifact interpretation and reporting.

---

### 🧠 Objectives
- Examine and interpret artifacts from an iOS 13 logical extraction (ZIP format).  
- Identify key device information, installed apps, accounts, and communication traces.  
- Evaluate the performance and limitations of various forensic tools.  
- Present lessons learned from practical mobile forensic analysis.

---

### 🧰 Tools Used
| Tool | Purpose | Remarks |
|------|----------|----------|
| **Magnet AXIOM** | Primary analysis tool for iTunes backup parsing | Successfully extracted and categorized artifacts |
| **MOBILedit Forensic Express** | Cross-validation and secondary analysis | Limited results due to incomplete parsing |
| **Autopsy** | Open-source verification | Incompatible with ZIP-based backup format |
| **SQLite Browser / plist Editor** | Manual verification | Used to inspect and confirm extracted data |

---

### 📂 Dataset Description
- **Device:** iPhone SE  
- **Model Identifier:** iPhone8,4  
- **iOS Version:** 13.3.1 (Build 17D50)  
- **Backup Type:** Unencrypted iTunes Backup (ZIP)  
- **Backup Size:** ~15GB  
- **Hash (MD5):** `6E573C6801FDABF096529EA1422EEA47`

> ⚠️ *All data used for this analysis was a controlled test dataset provided for academic purposes.*

---

### 📊 Key Findings
- The device was **jailbroken** using `checkra1n v1.0.1`.  
- Around **33 non-stock applications** were identified (WhatsApp, Discord, LINE, Burner, Venmo, Fitbit, etc.).  
- The default Apple ID used was **thisisdfir@gmail.com**.  
- Communication artifacts revealed recurring contact with **Josh Hickman** across multiple apps.  
- Static location data and Venmo transactions were successfully extracted.  
- Several encrypted or ephemeral data artifacts (Dust, Messenger Kids, Firefox Focus) were **not recoverable** due to logical backup limitations.

---

### 🧩 Lessons Learned
1. **Tool selection is everything.**  
   Each forensic suite handles iTunes backups differently; Magnet AXIOM provided the best results for this case.  

2. **Data format defines depth.**  
   Logical backups limit access to deleted and encrypted content — physical images offer deeper insights.  

3. **Cross-validation is key.**  
   Always verify automated results using manual methods and multiple tools.  

4. **Documentation equals credibility.**  
   Every analysis step was logged to maintain reproducibility and evidence integrity.  

5. **Forensics ≠ Data Extraction.**  
   It’s about context, correlation, and storytelling — turning data into digital truth.

---

### 🧾 Report Summary
The full report includes:
- Chapter 1: Introduction  
- Chapter 2: Literature Review  
- Chapter 3: Methodology (Examination & Analysis Process)  
- Chapter 4: Findings and Analysis  
- Chapter 5: Challenges, Conclusion, and Recommendations  

📄 **[View Full Report (PDF)](./iPhone_SE_Forensic_Report.pdf)**  
*(Add your actual report file to the repo and link it here)*

---

### 🧑‍💻 Author
**Maxwell Antwi**  
Digital Forensics Enthusiast | Cybersecurity Student  

---

### 🏁 Acknowledgments
Special thanks to my **Digital Forensics and Investigations instructors** and colleagues for their guidance and support during this project.

---

### 🛡️ Disclaimer
This project was conducted **for educational and research purposes only** using a controlled test dataset.  
No personally identifiable or live data was used in this analysis.
