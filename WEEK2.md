
# Week 2 – Core Development and Password Analysis

**Project:** Password Strength Analyser  
**Domain:** Cyber Security  
**Duration:** Day 6 to Day 10  
**Technology:** Python 3.13, Kali Linux

---

## Day 6 – Implementing Password Strength Checker

### Objective
Develop the main password strength evaluation functionality.

### Work Completed
- Started developing `strength_checker.py`.
- Implemented password length checking.
- Added uppercase character detection.
- Added lowercase character detection.
- Added number detection.
- Added special-character checking.
- Implemented the initial scoring mechanism.

### What I Learned
- Python string methods.
- Conditional statements.
- Boolean conditions.
- Function-based programming.
- Password complexity evaluation.

### Challenges Faced
Handling multiple password conditions in an organized way.

### Solution
Used separate conditions and functions to evaluate different password characteristics.

### Daily Progress
Developed the initial password strength checking module.

---

## Day 7 – Common Password Detection

### Objective
Identify commonly used passwords that may be vulnerable to guessing attacks.

### Work Completed
- Created `common_passwords.py`.
- Prepared a local common-password dataset.
- Implemented password comparison functionality.
- Used file handling to read password entries.
- Integrated common-password checking into the analysis process.

### What I Learned
- Python file handling.
- Dictionary attacks.
- Password predictability.
- Searching data in text files.

### Challenges Faced
Comparing user-entered passwords with passwords stored in an external text file.

### Solution
Used Python file handling and string comparison techniques.

### Daily Progress
Successfully implemented the basic common-password detection feature.

---

## Day 8 – Password Pattern Detection

### Objective
Detect predictable patterns that make passwords easier to guess.

### Work Completed
- Created `password_patterns.py`.
- Implemented repeated-character detection.
- Added sequential-number detection.
- Added predictable keyboard-pattern detection.
- Tested examples such as `aaaaaa`, `12345678` and `qwerty123`.

### What I Learned
- String pattern recognition.
- Repeated-character detection.
- Sequential pattern detection.
- Password predictability.

### Challenges Faced
Identifying different predictable patterns without making the checking logic unnecessarily restrictive.

### Solution
Implemented separate pattern-checking conditions.

### Daily Progress
Developed the password pattern detection module.

---

## Day 9 – Developing Password Suggestions Module

### Objective
Provide suggestions to help users improve weak passwords.

### Work Completed
- Created `suggestions.py`.
- Added password improvement recommendations.
- Added suggestions related to password length.
- Added recommendations for using different character types.
- Connected suggestions with password analysis results.

### What I Learned
- Conditional recommendations.
- Python functions.
- User feedback generation.
- Modular programming.

### Challenges Faced
Providing useful suggestions according to the weaknesses detected in a password.

### Solution
Used conditional logic to generate recommendations based on password characteristics.

### Daily Progress
Developed the password suggestion module.

---

## Day 10 – Integration of Project Modules

### Objective
Connect all developed modules and create the main application flow.

### Work Completed
- Integrated the password strength checker.
- Connected common-password detection.
- Integrated pattern detection.
- Connected the suggestions module.
- Updated `main.py`.
- Tested the combined application functionality.

### What I Learned
- Python module integration.
- Import statements.
- Function calling.
- Application execution flow.
- Debugging techniques.

### Challenges Faced
Resolving issues while connecting different Python modules.

### Solution
Tested individual modules separately and corrected errors before integrating them.

### Daily Progress
Successfully integrated the main project components into the application.

---

## Week 2 Summary

During the second week, I focused on developing the main functionality of the Password Strength Analyser.

**Major Achievements:**
- Password strength checker developed.
- Common-password detection implemented.
- Predictable pattern detection implemented.
- Password suggestions module created.
- Main application modules integrated.

**Outcome:** Completed the core development phase of the project.
