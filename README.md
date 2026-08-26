# networkwalks-B082-week3-Cybersecurity-lab-setup
Comparative Security Guide: PDF Password Recovery Methods

A detailed breakdown comparing offline password recovery using John the Ripper (JTR) & Johnny GUI against browser-based extraction using Networkwalks (NW) Web Tools.

📊 Overview & Comparison

<img width="1040" height="230" alt="image" src="https://github.com/user-attachments/assets/5b6cd13b-706b-4305-9140-aa4bf2a0a36f" />


🛠️ Method 1: Local Cracking (JTR & Johnny GUI)

Overview
John the Ripper (JTR) is an open-source command-line password recovery engine. Johnny provides a GUI frontend wrapper for john.exe, allowing users to configure parameters without CLI commands.

Detailed Step-by-Step Workflow

1. Setup & Integration
   
Extract the downloaded John the Ripper package (e.g., C:\JohnTheRipper).
Install Johnny GUI using its wizard installer.
Launch Johnny, open Settings, and map the path to john.exe (located in C:\JohnTheRipper\run\john.exe).

2. Hash Extraction & Formatting

Extract the header hash using an offline tool (such as pdf2john.pl or pdf2john.py located in JTR's run/ folder) or an online extractor.
Open Notepad and format the hash payload:
Remove any wrapper syntax such as b'...' or surrounding single quotes.
Verify the text string begins directly with $pdf$.
Save the document as hash1.txt.

3. Attack Execution
   
Open Johnny, click Open password file, and load hash1.txt.
Click Start new attack (uses default hybrid wordlist/rule configurations).
Retrieve the cracked credential from the application table once complete.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2d853288-cf3a-460e-9e2f-e7b1214e0060" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5eeb9535-6bbf-473b-965b-ad06345890e0" />





🌐 Method 2: Online Cracking (Networkwalks Tools)
Overview

Networkwalks provides browser-based utilities designed for educational labs. The process separates hash extraction and hash cracking into two distinct, zero-installation web tools.

Detailed Step-by-Step Workflow

1. Hash Extraction
Navigate to the Networkwalks Hash Calculator in your browser (networkwalks.com/hash-calculator/).
Upload My Locked PDF1.pdf.
The server parses the file metadata and returns the extracted $pdf$... hash string.
Copy the entire generated output string directly.

3. Password Cracking
Open the Networkwalks Password Cracker (networkwalks.com/password-cracker/).
Paste the $pdf$... hash string into the input field.
Click Start Attack. The server cross-references the hash against its internal dictionary.
View the plaintext result printed on the web console once matched.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/177a1563-278e-4159-aec1-32717440775d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9dc27ece-e1c9-47d4-974f-00e5a10fa88f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7b6f3504-5c01-4423-8783-8abfd46232aa" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a347b2f3-24b4-4656-92fc-a8773d04acef" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d3d3666f-7462-49ca-b878-9af5c78023d3" />


🔒 Security & Defensive Takeaways

Hash Storage Vulnerability: Encrypted PDF containers do not store plain text passwords; they store hash values derived from key derivation functions (KDFs). Extracting the hash allows offline testing without triggering account lockouts or rate limits.

Dictionary Sensitivity: Weak passwords (e.g., password1) are resolved almost instantly regardless of whether local or web-based engines are used.

Mitigation: Use strong passphrases (16+ characters combining uppercase, lowercase, numbers, and special symbols) to render dictionary and brute-force computational attacks mathematically unfeasible.





👤 Author Unzila Cybersecurity Professional B082 LinkedIn: https://www.linkedin.com/in/unzila-tanveer-71144139b

📌 Project Information Program Name: Cybersecurity program at Networkwalks | Week: 02 | Repository: GitHub
