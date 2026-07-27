# Daily-Github-dairy-week-training-
# Password Strength Analyser — 4-Week Project Diary

## Project Information

| Field | Details |
|---|---|
| Project Name | Password Strength Analyser |
| Domain | Cyber Security |
| Programming Language | Python 3.13 |
| Operating System | Kali Linux |
| Development Environment | Kali Linux Terminal |
| Duration | 4 Weeks (20 Working Days) |
| Testing Framework | Python unittest |

---

# Week 1 — Introduction, Planning and Environment Setup

## Day 1 — Introduction to Cyber Security and Project Selection

**Objective:** Understand the basics of cyber security and select a beginner-friendly project related to password security.

**Work Completed:**
- Studied the basic purpose of cyber security.
- Explored the importance of password security.
- Reviewed common password-related threats.
- Selected Password Strength Analyser as the project.
- Identified the project's main objectives and planned its basic features.

**What I Learned:** Strong passwords help protect digital accounts and sensitive information. Password security is an important part of authentication.

**Challenges Faced:** Selecting a project that was suitable for my current programming knowledge but still useful in cyber security.

**Solution:** Chose a Python-based project that could demonstrate practical password-security concepts.

**Key Takeaway:** A practical project is a good way to connect programming concepts with real-world security problems.

**Daily Reflection:** Today gave me a clear understanding of the project topic and its purpose.

---

## Day 2 — Understanding Password Security

**Objective:** Learn how passwords are used for authentication and understand the characteristics of strong and weak passwords.

**Work Completed:**
- Studied password authentication.
- Reviewed password length and character diversity.
- Identified common and predictable password patterns.
- Compared examples of weak and strong passwords.
- Prepared basic criteria for evaluating password strength.

**What I Learned:** Password strength depends on more than complexity. Length, predictability and whether a password is commonly used also matter.

**Challenges Faced:** Understanding why a password that looks complicated may still be easy to guess.

**Solution:** Compared different password examples and identified common weaknesses.

**Key Takeaway:** A strong password should be long, unique and difficult to predict.

**Daily Reflection:** I developed a better understanding of the security factors that the application would need to check.

---

## Day 3 — Setting Up the Development Environment in Kali Linux

**Objective:** Prepare the development environment and learn to execute Python programs in Kali Linux.

**Work Completed:**
- Opened the Kali Linux environment.
- Checked the installed Python version.
- Created the project directory `password-strength-analyser`.
- Created the initial Python file.
- Practised running Python scripts through the terminal.

**What I Learned:** Basic Linux terminal commands, directory navigation and Python script execution.

**Challenges Faced:** Managing project folders and files through the Linux terminal.

**Solution:** Practised commands such as `cd`, `mkdir`, `ls` and `python3`.

**Key Takeaway:** Kali Linux provides a useful environment for learning and developing cyber security applications.

**Daily Reflection:** The development environment was prepared for the next stages of the project.

---

## Day 4 — Python Fundamentals and Project Structure

**Objective:** Review Python concepts and organize the application into separate modules.

**Work Completed:**
- Practised Python functions and conditional statements.
- Reviewed loops and string operations.
- Learned how Python modules are imported.
- Created folders for analyser components, data and tests.
- Planned separate modules for password checking, pattern detection and suggestions.

**Project Structure:**

```text
password-strength-analyser/
├── main.py
├── analyser/
│   ├── common_passwords.py
│   ├── password_patterns.py
│   ├── strength_checker.py
│   └── suggestions.py
├── data/
│   └── common_passwords.txt
└── tests/
    └── test_strength.py
