# Day 02 — Password Security, Credential Attacks & MFA

## 📌 Overview & Scenario
Following up on the unauthorized access discovered on Day 01, McSkidy's root-cause analysis revealed weak password hygiene across Wareville's elves—including predictable patterns, OSINT-guessable personal details, and password reuse between SleighTrack and personal accounts. The goal of this challenge is to analyze common credential attack vectors, evaluate password weaknesses through hands-on scenarios, and apply layered defenses using password managers and Multi-Factor Authentication (MFA).

## 🛠️ Tools & Concepts Used
* **Concepts:** Password Entropy & Length, Brute Force Attacks, Dictionary Attacks, Credential Stuffing, Open-Source Intelligence (OSINT) Profiling, Password Managers (Cloud vs. Local Vaults), Multi-Factor Authentication (MFA)
* **Authentication Factors Covered:**
  * **Knowledge factor:** Something you know (password, PIN)
  * **Possession factor:** Something you have (authenticator app, hardware security key)
  * **Inherence factor:** Something you are (biometrics such as fingerprint or facial recognition)

---

## 🔍 Investigation & Walkthrough

### 1. Identifying Weak Password Patterns
Audited common credential anti-patterns that dramatically reduce cracking time:
* **Simple Numeric / Dictionary Words (`123456`, `password`, `iloveyou`):** Immediately compromised by automated dictionary and brute-force lists.
* **Keyboard Walk Patterns (`qwerty`, `tyuiop`):** Sequential keystrokes on a keyboard layout that appear predictable and easy to enumerate.
* **Personal Information (`sarah1990`, `Fluffy99`):** Names, birth years, and pet names easily harvested from public social media profiles.
* **Primary Defense:** Prioritizing **password length** (e.g., long, random passphrases) over short, complex strings to exponentially increase brute-force resistance.

### 2. Understanding Credential Attack Vectors
Mapped how attackers exploit weak or reused credentials across services:

| Attack Type | Mechanism | Exploited Weakness |
| :--- | :--- | :--- |
| **Brute Force** | Systematically tests every possible character combination | Short passwords with low character entropy |
| **Dictionary Attack** | Tests pre-built wordlists, common phrases, and leaked dumps | Dictionary words and predictable substitutions |
| **Credential Stuffing** | Replays leaked `username:password` pairs across multiple platforms | Password reuse across personal and corporate accounts |

### 3. Hands-On Security Scenarios
Completed three practical mini-challenges demonstrating credential vulnerabilities and layered defenses:
* **The Break-In:** Audited and remediated basic security checklist misconfigurations to prevent unauthorized account entry (`THM{Ch3ckl1st_B34ts_H4ck3rs}`).
* **The Stalker's Notebook:** Demonstrated how publicly shared personal details (pets, dates, favorites) expose security questions and personal passwords to OSINT-driven guessing (`THM{Y0ur_P0st5_4r3_Clu35}`).
* **The Spare Key:** Demonstrated how adding a second authentication factor blocks account takeover even when a valid password is compromised (`THM{MFA_St0ps_Br34ch3s}`).

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| Which attacker technique reuses the same leaked password across multiple services? | `Credential Stuffing` |
| What is the name of the error users make when they create passwords such as: qwerty, tyuiop? | `Keyboard walk pattern` |
| What is the most important best practice you should use in a password? | `Length` |
| What is the name of the password you can't forget when you are using a password manager? | `master password` |
| What is the flag for The Break-In challenge? | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| What is the flag for The Stalker's Notebook challenge? | `THM{Y0ur_P0st5_4r3_Clu35}` |
| What is the flag for The Spare Key challenge? | `THM{MFA_St0ps_Br34ch3s}` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Eliminate Password Reuse:** Deploy a dedicated password manager—either cloud-synced (e.g., **1Password**) or local/offline (e.g., **KeePass**)—to generate unique, high-entropy passwords for every service while requiring users to memorize only a single strong **master password**.
* **Enforce Multi-Factor Authentication (MFA):** Require at least two distinct authentication factors across all critical applications so that credentials stolen via phishing or third-party data breaches cannot be used alone to authenticate.
* **Prevent OSINT-Based Guessing:** Avoid embedding personal details (birth years, pet names, family names) in passwords or security recovery questions, and check corporate credentials against known breach databases.