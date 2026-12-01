# **Penetration Test Report**

| **Pentester Name (Cybersecurity Professional)** | Elijah Cauyan |
| --- | --- |
| **Batch** | B084-Networkwalks |
| **Date** | November 29, 2026 |
| **Target** | Mediroza General Hospital’s website (https://medirozahospital.com) |
| **Permission secured from client?** | Yes |
| **Phases Covered** | Phase 1: Initial Access Phase 2: Data Extraction Phase 3: Brute-force Phase 4: Post-penetration Test Report |
<br>
<div align="center">

**LIABILITY DISCLAIMER**

</div>

During this report, I have performed penetration testing activities on authorized systems. All the steps and procedures shown in the report are all purely for educational purposes and must not be used to harm others nor break the law. The instructors, authors, and Networkwalks are not responsible for what you do with this knowledge, and any action you take is your own responsibility; misuse of the knowledge can lead to criminal charges, penalties, and a permanent record.
<br>
<br>
<div align="center">

**PROFESSIONAL SUMMARY**

</div>

This report covers a penetration test on Mediroza General Hospital’s website (https://medirozahospital.com) to discover vulnerabilities, weaknesses, and recommendations to improve their security posture.

Additionally, another goal of the penetration test is to acquire the confidential files of the patients as well as find the salaries of all the hospital members and shareholders’ details of the hospital.

Overall, the penetration test was successful, and a number of critical vulnerabilities were found. However, for Mediroza General Hospital, there are many improvements that are needed to improve their security posture; fortunately, at the end of the report, there are recommendations and remediations for Mediroza General Hospital to take into consideration for the betterment of their security.
<br>
<br>
<div align="center">

**METHODOLOGY**

</div>

**Scope**

The scope of the penetration test report is finding vulnerabilities, SQL injections, and brute-force attacks on the client: https://medirozahospital.com, with authorization from the client themselves and Networkwalks.

However, in this report, social engineering, Distributed Denial of Service, and other testing methods that were not stated in the report were not attempted as per authorization limitation.

**Phases**

The report covers four phases:

- Phase 1: Initial Access
- Phase 2: Data extraction
- Phase 3: Brute-force
- Phase 4: Post-penetration Test Report
<br>
<div align="center">

**TOOLS USED**

</div>

| **Tool** | **Purpose** |
| --- | --- |
| Kali Linux | Operating System used for penetration testing tools and activities |
| Linux Terminal | Provides Linux command-line functionality to execute commands and run various penetration testing tools |
| cURL | Retrieves information from a website, such as its publicly accessible files and directories |
| Wafw00f | Detects whether there is a Web Application Firewall that protects the website |
| OnlineHashCrack.com | Calculates the hash values of encrypted PDF files, which can then be used for password cracking |
| Johnny | Provides a graphical interface for password cracking by loading hash files and attempting to recover their original passwords |
| Networkwalks password cracker | Attempts to identify the passwords of encrypted PDF files using a list of possible passwords |
| QPDF | Decrypts encrypted PDF files using their corresponding passwords and creates a new unencrypted PDF file |
| ExifTool | Extracts and analyzes metadata from files, such as author information, file properties, and comments |
<br>
<div align="center">

**ACTIVITIES PERFORMED**

</div>

**Phase 1: Initial Access**

**Reconnaissance**

Figure 1: Robots.txt
<br>
![](1.png)
<br>
As shown in Figure 1, after executing the command “curl https://medirozahospital.com/robots.txt”, it reveals multiple folders that should be hidden and ignored by search engines, such as “/patient/”, “/staff/”, “/old/”.
<br>
<br>

Figure 1.1: Wafw00f
<br>
![](2.png)
<br>
As shown in Figure 1.1, after executing “wafw00f https://medirozahospital.com”, it shows that the website is being protected by the LiteSpeed (LiteSpeed Technologies) WAF.
<br>
<br>

**Test for common usernames and password**

Figure 2: Username not found
<br>
![](3.png)
<br>

Figure 2.1: Incorrect password
<br>
![](4.png)
<br>
As shown in Figure 2, upon entering “test” in the username tab and “password123” in the password tab, the website returns “Username not found”. However, for the username “admin” with the password “password123”, it returns “incorrect password”. This tells us that “test” is not a valid username, but “admin” is. This means it is possible for us to break into the account called “admin”.
<br>
<br>

Figure 2.3: Test for SQL injection
<br>
![](5.png)
<br>

Figure 2.4: Full SQL Injection
<br>
![](6.png)
<br>

Figure 2.5: Gained access
<br>
![](7.png)
<br>
As shown in Figure 2.3, after adding a comma at the end of the username and logging in, it gave a warning message which states “Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ‘’’ at line 1”.

After the prompt in Figure 2.3, it gave me the confidence to continue on with the SQL injection, as shown in Figure 2.4, wherein I added “‘ –” at the end of the admin username, which comments out anything after that, including the password.

Lastly, as shown in Figure 2.5, we have successfully logged into the admin account, which reveals the 3 confidential PDFs.
<br>
<br>

**Phase 2: Brute-force into the locked PDFs**

**Onlinehashcrack & Johnny**

Figure 3: Get the hash values of all 3 locked PDFs
<br>
![](8.png)
<br>

Figure 3.1: Create a new hash file for each PDF and save the hash
<br>
![](9.png)
<br>
As shown in Figure 3, the website “onlinehashcrack.com” was used to get the hash values of the locked PDFs. Additionally, as shown in Figure 3.1, after obtaining the hash values of each PDF, they are saved in a hash file which will be used for Johnny later on.
<br>
<br>

Figure 4: Open Johnny
<br>
![](10.png)
<br>

Figure 4.1: Select hash files
<br>
![](11.png)
<br>

Figure 4.2: Start attack
<br>
![](12.png)
<br>

Figure 4.3: Results
<br>
![](13.png)
<br>
As shown in Figure 4 and Figure 4.1, Johnny was opened and navigated to File>Open password file (PASSWD format)>kali>Documents>Internship-week4 and then the 3 hash values that were saved earlier. However, after initiating the attack in Figure 4.2, it returned no passwords, as shown in Figure 4.2. Meaning, we must result in different brute-forcing alternatives.
<br>
<br>

**Networkwalks password cracker**

Figure 5: Enter hash values from each hash files in the networkwalks password cracker
<br>
![](14.png)
<br>

Figure 5.1: Start cracking and repeat for all 3 PDFs
<br>
![](15.png)
<br>

Figure 5.2: Hash 2 Results
<br>
![](16.png)
<br>

Figure 5.3: Hash 3 Results
<br>
![](17.png)
<br>
As shown in Figure 5 and Figure 5.1, the hash value of PDF 1 was entered in networkwalks’ password cracker tool and began cracking the password for the locked PDF, which succeeded as shown in Figure 5.1. This was repeated for the remaining PDFs as shown in Figures 5.2 and 5.3. However, for the final PDF, the 100 built-in words on the website did not match PDF 3.
<br>
<br>

Figure 5.4: Upload password list
<br>
![](18.png)
<br>

Figure 5.5: Start cracking
<br>
![](31.png)
<br>
As shown in Figure 5.4, there is a password file list being uploaded to networkwalks’ password cracker tool, which consists of 14344380 words that could possibly match the locked PDFs' password and reveal the password.
<br>
<br>

Figure 5.6: Results
<br>
![](19.png)
<br>
As shown in Figure 5.5, the password cracking procedure started with the password file list of 14344370 began, and for the results, the password was successfully found which is “!@#$%^&” after 72204 word attempts as shown in Figure 5.6.
<br>
<br>

**Passwords**

The password for each file are:

- Patient Record 1 PDF - “123456”
- Patient Record 1 PDF - “password”
- Patient Record 1 PD - “!@#$%^&”
<br>
<br>

**Patient Record Contents**

Figure 6: Patient Record 1 Contents
<br>
![](20.png)
<br>

Figure 6.1: Patient Record 2 Contents
<br>
![](21.png)
<br>

Figure 6.2: Patient Record 3 Contents
<br>
![](22.png)
<br>

Figure 7: Removal of Encryption Patient Record 1 - 3
<br>
![](23.png)
<br>
As shown in Figure 7, the directory was changed to the same folder as the locked patient reports in order for qpdf to detect the files. Additionally, the command “sudo qpdf –password=’(passwordOfTheLockedReport)’ –decrypt patient_report_#.pdf UnclockedPR#.pdf” was executed, which decrypted the files and created a new PDF file for each one, as shown in the right of Figure 7.
<br>
<br>

**Meta Analysis of each File**

Figure 8: Patient Report 1
<br>
![](24.png)
<br>

Figure 8.1: Patient Report 2
<br>
![](25.png)
<br>

Figure 8.2: Patient Report 3
<br>
![](26.png)
<br>
As shown in Figure 8 - 8.2, each of the unencrypted patient reports was analyzed using the command “exiftool UnlockedPR#.pdf” which analyzes the metadata of each file. There were no significant findings for patient reports 1 and 2.

However, for patient report 3, in the “comments” section, it mentions “DB backup moved to /old before site migration, do not delete”. This means that, for the finding earlier in Figure 1, the folder “/old/” contains Mediroza’s database backup.
<br>
<br>

**Phase 3: Find the critical data exposure on the client server**

**Investigating /old/ folder**

Figure 9: /old/
<br>
![](27.png)
<br>

Figure 9.1: mediroza_db_backup_2019.sql
<br>
![](28.png)
<br>

Figure 9.2:
<br>
![](29.png)
<br>

Figure 9.3:
<br>
![](30.png)
<br>
As shown in Figure 9, upon changing the website’s URL to “https://medirozahospital.com/old/”, it shows a file called “mediroza_db_backup_2019.sql”. After opening the file as shown in Figure 9.1 - 9.3, it reveals the entire query used to create the database. Moreover, it shows all of the hospital employees, including their IDs, full names, job titles, department, emails, phone numbers, national ID, monthly salary, and join date. Additionally, it shows all of the hospital’s shareholders, including their IDs, shareholder names, share percentage, shares held, and share class.
<br>
<br>
<div align="center">

**POST-PENETRATION TEST REPORT**

</div>

**Risk Rating**

| **Risk** | **Evidence** | **Potential Impact** | **Risk Level** |
| --- | --- | --- | --- |
| Publicly exposed directories | Running “curl https://medirozahospital.com/robots.txt” exposed the different hidden directories including “/old/” which stores the database backup. | Bad actors could easily gain easy reconnaissance about the website as it reveals hidden directories including the directory “/old/” which consist of the hospital’s backup database. | Medium |
| Visible SQL syntax errors in the login page | On the patient login page, when entering a username that does not exist, it gives an output saying “Username not found”. However, when entering a username that already exists, such as “admin”, it gives an output saying “incorrect password” | Bad actors could enumerate common usernames for the login, and as shown earlier, one of them is admin. | Medium |
| SQL Injection Vulnerability | After adding a comma after the username and attempting to sign in, the website outputs “Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ‘’’ at line 1” meaning that the login page is able to receive SQL injections, which was tested and proven to be a way of authentication by adding “‘--” after the admin username which fully bypasses the password condition in the login page by commenting out the condition in the back-end of the page. | Bad actors can easily bypass the login page by doing SQL injections in the input just like what I attempted. Additionally, if the website that is visible to the public has this vulnerability, any attacker that is able to fully get remote access in the internal systems could easily escalate their privileges if their security posture is only at this level with such high public visibility. | High |
| Weak Passwords | The passwords for the Patient Reports 1 & 2 were easily found within 100 common passwords, and for patient report 3, it was found after 72204 word attempts after uploading a list of possible passwords file of 14344380 words. | Bad actors could easily find the password for each encrypted file and potentially blackmail each person with their results. | Medium |
| Metadata comments exposure | After running “exiftool UnlockedPR3.pdf” it revealed a comment which states “DB backup moved to /old before site migration, do not delete”. | Bad actors could make use of accidental information exposure, such as what was exposed in the metadata of “UnlockedPR3.pdf”. | Medium |
| Sensitive Database Backup Exposure | After changing the URL to “https://medirozahospital.com/old/” it reveals the SQL file of the backup database. | Bad actors could blackmail and attempt phishing/whaling attacks on each individual exposed in the database since it shows all of their personal identifiable information, even their salary and shareholder standings. | High |
<br>
<div align="center">

**RECOMMENDATIONS AND REMEDIATION**

</div>

1. **Remove and secure publicly exposed directories** - Directories such as “/old/” should not be visible to the public especially since it contains all of the sensitive information of each person in the hospital inside the database.

2. **Remove visible SQL syntax errors in the login page** - Make the output the same whether a person attempting to log in has inputted the correct username or not.

3. **Patch SQL injection vulnerability** - Improve the backend code of the login page so that it is not able to take in SQL queries for an input.

4. **Add password complexity** - Make it a requirement for each username’s password to have at least a lowercase character, an uppercase character, a number, and a special character.

5. **Double-check all files uploaded to the website** - Run a check on all the files that are visible on the website, especially the reports about each patient, as they might store confidential information, just like what was shown in the metadata of Patient_Record_3.pdf.

6. **Remove database backup** - The database of the hospital should not be stored on the website and must be stored somewhere offline with redundancy and consistent backups.
<br>
<div align="center">

**CONCLUSION**

</div>

In conclusion, the penetration test for the client “https://medirozahospital.com” was successful. There were multiple vulnerabilities found within the website, including exposure of SQL syntax, a SQL injection vulnerability, easy-to-guess passwords for encrypted patient record files, metadata comments exposure, and sensitive database backup exposure. The database exposed a number of personal identifiable information about each person, including emails, numbers, monthly salary, shares of the company, and more.

Recommendations and remediations were also created to improve the website’s security posture, especially considering that there were a number of vulnerabilities to address.

Overall, the penetration testing was successful. Personally, I found it very enjoyable and educational to find all of the vulnerabilities of the website and come up with potential risks that it may come with if a bad actor were to find it first.
