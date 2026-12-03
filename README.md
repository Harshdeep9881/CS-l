# Cybersecurity Laboratory Practicals

A practical guide to preparing a Kali Linux environment and performing
12 cybersecurity experiments using common security tools.

> **Scope and safety:** Perform scans and security tests only on systems
> you own or have explicit permission to test. Use locally hosted
> vulnerable applications such as DVWA wherever possible.

## Practical Index — Quick Access

Use the links below to jump directly to any practical in this README.

| Practical | Topic | Main tool | Go to practical |
|---|---|---|---|
| 2 | Port and Service Scanning | Nmap | [Open Practical 2](#practical-2-port-and-service-scanning-with-nmap) |
| 3 | Vulnerability Scanning | OpenVAS / GVM | [Open Practical 3](#practical-3-vulnerability-scanning-with-openvas) |
| 4 | Password Auditing | John the Ripper | [Open Practical 4](#practical-4-password-auditing-with-john-the-ripper) |
| 5 | Firewall Configuration | UFW | [Open Practical 5](#practical-5-firewall-configuration-with-ufw) |
| 6 | Intrusion Detection | Snort | [Open Practical 6](#practical-6-intrusion-detection-with-snort) |
| 7 | Encryption and Decryption | OpenSSL | [Open Practical 7](#practical-7-encryption-and-decryption-with-openssl) |
| 8 | Web Application Security Testing | OWASP ZAP | [Open Practical 8](#practical-8-web-application-security-testing-with-owasp-zap) |
| 9 | SQL Injection | DVWA / SQL | [Open Practical 9](#practical-9-sql-injection) |
| 10 | Cross-Site Scripting (XSS) | DVWA / Browser | [Open Practical 10](#practical-10-cross-site-scripting-xss) |
| 11 | Secure Coding Practices | Python | [Open Practical 11](#practical-11-secure-coding-practices) |
| 12 | Digital Signatures | GPG | [Open Practical 12](#practical-12-digital-signatures-with-gpg) |
| 13 | Network Traffic Analysis | Wireshark | [Open Practical 13](#practical-13-network-traffic-analysis-with-wireshark) |

---

## Table of Contents

-   [Environment Preparation](#environment-preparation)
-   [Practical 2: Port and Service Scanning with
    Nmap](#practical-2-port-and-service-scanning-with-nmap)
-   [Practical 3: Vulnerability Scanning with
    OpenVAS](#practical-3-vulnerability-scanning-with-openvas)
-   [Practical 4: Password Auditing with John the
    Ripper](#practical-4-password-auditing-with-john-the-ripper)
-   [Practical 5: Firewall Configuration with
    UFW](#practical-5-firewall-configuration-with-ufw)
-   [Practical 6: Intrusion Detection with
    Snort](#practical-6-intrusion-detection-with-snort)
-   [Practical 7: Encryption and Decryption with
    OpenSSL](#practical-7-encryption-and-decryption-with-openssl)
-   [Practical 8: Web Application Security Testing with OWASP
    ZAP](#practical-8-web-application-security-testing-with-owasp-zap)
-   [Practical 9: SQL Injection](#practical-9-sql-injection)
-   [Practical 10: Cross-Site Scripting
    (XSS)](#practical-10-cross-site-scripting-xss)
-   [Practical 11: Secure Coding
    Practices](#practical-11-secure-coding-practices)
-   [Practical 12: Digital Signatures with
    GPG](#practical-12-digital-signatures-with-gpg)
-   [Practical 13: Network Traffic Analysis with
    Wireshark](#practical-13-network-traffic-analysis-with-wireshark)

## Environment Preparation

The experiments are intended to be performed on a Kali Linux machine,
preferably in a controlled virtual-machine lab.

### 1. Start Kali Linux

1.  Open VMware and start the Kali Linux virtual machine.
2.  Open a terminal.

### 2. Update Kali Linux

``` bash
sudo apt update
sudo apt upgrade -y
```

### 3. Install common tools

``` bash
sudo apt install -y \
  nmap \
  john \
  ufw \
  snort \
  openssl \
  gpg \
  wireshark \
  python3 \
  python3-pip \
  git \
  curl \
  wget
```

Some tools, particularly Snort and Wireshark, may ask configuration
questions during installation. For Wireshark, allow non-root users to
capture packets if prompted.

### 4. Verify installations

Run these commands individually:

``` bash
nmap --version
john --version
snort -V
openssl version
gpg --version
wireshark --version
python3 --version
```

If version information is displayed, the corresponding tool is
installed.

### Recommended workflow for each practical

1.  Install the tool.
2.  Verify the installation.
3.  Prepare the input or authorized target.
4.  Execute the command or procedure.
5.  Observe the output.
6.  Explain the result.

------------------------------------------------------------------------

## Practical 2: Port and Service Scanning with Nmap

**Aim:** To scan a system for open ports and identify running services
using Nmap.

### What is Nmap?

Nmap (Network Mapper) is a network scanning tool used to discover hosts,
open ports, and services running on a network.

### Installation

``` bash
sudo apt install nmap -y
```

### Procedure

**Step 1: Check your machine's IP address.**

``` bash
ip addr
```

**Step 2: Scan your own machine.**

``` bash
nmap 127.0.0.1
```

`127.0.0.1` is the localhost address.

**Step 3: Perform a service-version scan.**

``` bash
nmap -sV 127.0.0.1
```

**Step 4: Scan specific ports.**

``` bash
nmap -p 22,80,443 127.0.0.1
```

### Understanding the output

  Field     Meaning
  --------- -----------------------------------------------
  PORT      Port number
  STATE     Whether the port is open, closed, or filtered
  SERVICE   Service associated with the port
  VERSION   Detected service version

### Explanation for the practical examination

> I used Nmap to scan my local system, identify open ports, and detect
> the services running on those ports. This helps administrators
> understand which network services are exposed.

### Viva questions

1.  What is Nmap?
2.  What is a port?
3.  What is the difference between TCP and UDP?
4.  What does `-sV` do?
5.  What is localhost?

------------------------------------------------------------------------

## Practical 3: Vulnerability Scanning with OpenVAS

**Aim:** To identify security vulnerabilities in a system using OpenVAS.

### What is OpenVAS?

OpenVAS is a vulnerability scanning tool that checks systems for known
security weaknesses, outdated software, and misconfigurations. Its
modern scanner is part of Greenbone Vulnerability Management (GVM).

### Installation on Kali Linux

``` bash
sudo apt update
sudo apt install gvm -y
```

### Initialize feeds and configuration

``` bash
sudo gvm-setup
```

This can take a long time because vulnerability feeds need to be
downloaded.

### Check the installation

``` bash
sudo gvm-check-setup
```

### Start the services

``` bash
sudo gvm-start
```

Open the displayed web interface address, usually:

``` text
https://127.0.0.1:9392
```

Log in using the credentials created during setup.

### Procedure

1.  Open the Greenbone dashboard.
2.  Go to **Scans**.
3.  Create a new target.
4.  Use your own lab machine or another authorized machine.
5.  Create a scan task.
6.  Start the scan.
7.  Wait for completion.
8.  Open the report.
9.  Examine the vulnerabilities and severity levels.

### Understanding the results

  Severity   Meaning
  ---------- ----------------------------
  Critical   Very serious vulnerability
  High       Significant security risk
  Medium     Moderate security risk
  Low        Minor security issue
  Log        Informational finding

### Explanation for the practical examination

> I installed OpenVAS and configured a vulnerability scan against an
> authorized lab target. It identified possible weaknesses and generated
> a report with severity levels so that administrators can prioritize
> security fixes.

### Viva questions

1.  What is vulnerability scanning?
2.  What is OpenVAS?
3.  What is CVE?
4.  What is CVSS?
5.  What is the difference between vulnerability scanning and
    penetration testing?

------------------------------------------------------------------------

## Practical 4: Password Auditing with John the Ripper

**Aim:** To understand password security and test password hashes using
John the Ripper.

### What is John the Ripper?

John the Ripper is a password auditing tool that tests password hashes
against possible passwords.

### Installation

``` bash
sudo apt install john -y
```

### Procedure

**Step 1: Create a sample password file.**

``` bash
echo -n "hello123" > password.txt
```

**Step 2: Generate an MD5-crypt hash for this controlled
demonstration.**

``` bash
openssl passwd -1 -salt demo hello123
```

Copy the generated hash.

**Step 3: Save the hash in a file.**

``` bash
nano hash.txt
```

Paste the hash, then save using `Ctrl + O`, press `Enter`, and exit with
`Ctrl + X`.

**Step 4: Create a small wordlist.**

``` bash
echo -e "password\nhello123\nadmin123\nwelcome" > wordlist.txt
```

**Step 5: Run John the Ripper.**

``` bash
john --format=md5crypt --wordlist=wordlist.txt hash.txt
```

**Step 6: Display the recovered password.**

``` bash
john --show --format=md5crypt hash.txt
```

### What happened?

John tried passwords from the wordlist, hashed each candidate using the
specified algorithm, and compared the result with the stored hash.

### Explanation for the practical examination

> I generated a sample password hash and used John the Ripper with a
> wordlist to demonstrate password auditing. It shows why weak and
> commonly used passwords are vulnerable.

### Viva questions

1.  What is password hashing?
2.  What is a dictionary attack?
3.  What is a salt?
4.  What is the difference between encryption and hashing?
5.  Why should we avoid weak passwords?

------------------------------------------------------------------------

## Practical 5: Firewall Configuration with UFW

**Aim:** To configure a firewall to control incoming network traffic.

### What is a firewall?

A firewall is a security mechanism that monitors and controls incoming
and outgoing network traffic according to predefined rules.

### Installation

``` bash
sudo apt install ufw -y
```

### Procedure

**Step 1: Check firewall status.**

``` bash
sudo ufw status
```

**Step 2: Enable the firewall.**

``` bash
sudo ufw enable
```

**Step 3: Allow SSH traffic if remote SSH access is required.**

``` bash
sudo ufw allow 22/tcp
```

**Step 4: Block incoming traffic on port 8080.**

``` bash
sudo ufw deny 8080/tcp
```

**Step 5: Display firewall rules.**

``` bash
sudo ufw status numbered
```

**Step 6: Remove the test rule when finished.**

``` bash
sudo ufw delete deny 8080/tcp
```

### Explanation for the practical examination

> I configured UFW, a Linux firewall, to control incoming connections. I
> created a rule to block traffic on port 8080 and verified that the
> rule appeared in the firewall configuration.

### Viva questions

1.  What is a firewall?
2.  What is UFW?
3.  What is an inbound rule?
4.  What is an outbound rule?
5.  What is the difference between a firewall and antivirus?

------------------------------------------------------------------------

## Practical 6: Intrusion Detection with Snort

**Aim:** To detect suspicious network traffic using Snort.

### What is Snort?

Snort is an open-source Network Intrusion Detection and Prevention
System (IDS/IPS). It monitors network packets and identifies suspicious
traffic using predefined rules.

### Installation

``` bash
sudo apt install snort -y
```

### Procedure

**Step 1: Find your network interface.**

``` bash
ip a
```

Look for an interface such as `eth0` or `ens33`.

**Step 2: Check the Snort version.**

``` bash
snort -V
```

**Step 3: Create a simple detection rule.**

``` bash
sudo nano /etc/snort/rules/local.rules
```

Add this rule:

``` text
alert icmp any any -> any any (msg:"ICMP Traffic Detected"; sid:1000001; rev:1;)
```

**Step 4: Test the configuration.**

``` bash
sudo snort -T -c /etc/snort/snort.conf
```

> **Version note:** The exact configuration path and rule-loading
> options depend on the Snort version. Kali may install Snort 3, which
> uses a different configuration format from Snort 2. Check the
> installed version and configuration before running the detection test.

### Concept

The rule tells Snort to generate an alert when it detects ICMP traffic.

### Explanation for the practical examination

> I configured Snort with a custom detection rule to identify ICMP
> traffic. When matching packets are observed, Snort generates an alert.
> This demonstrates basic network intrusion detection.

### Viva questions

1.  What is IDS?
2.  What is IPS?
3.  What is Snort?
4.  What is a detection rule?
5.  What is the difference between signature-based and anomaly-based
    detection?

------------------------------------------------------------------------

## Practical 7: Encryption and Decryption with OpenSSL

**Aim:** To encrypt and decrypt files using symmetric and asymmetric
encryption.

### What is OpenSSL?

OpenSSL is a cryptographic toolkit used for encryption, decryption,
hashing, and digital certificate operations.

### Installation

``` bash
sudo apt install openssl -y
```

### Part A: Symmetric encryption

Symmetric encryption uses the same key to encrypt and decrypt data.

**Step 1: Create a text file.**

``` bash
echo "This is my secret message" > message.txt
```

**Step 2: Encrypt the file.**

``` bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out message.enc
```

Enter a password when prompted.

**Step 3: Decrypt the file.**

``` bash
openssl enc -d -aes-256-cbc -pbkdf2 -in message.enc -out decrypted.txt
```

Enter the same password.

**Step 4: Check the decrypted content.**

``` bash
cat decrypted.txt
```

Expected content:

``` text
This is my secret message
```

### Part B: Asymmetric encryption

Asymmetric encryption uses two keys:

-   **Public key:** Used to encrypt data.
-   **Private key:** Used to decrypt data.

**Step 1: Generate a private key.**

``` bash
openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048
```

**Step 2: Extract the public key.**

``` bash
openssl pkey -in private.pem -pubout -out public.pem
```

**Step 3: Create a short message.**

``` bash
echo "Hello Cybersecurity" > secret.txt
```

**Step 4: Encrypt using the public key.**

``` bash
openssl pkeyutl -encrypt -pubin -inkey public.pem -in secret.txt -out secret.enc
```

**Step 5: Decrypt using the private key.**

``` bash
openssl pkeyutl -decrypt -inkey private.pem -in secret.enc -out recovered.txt
```

**Step 6: Verify.**

``` bash
cat recovered.txt
```

### Explanation for the practical examination

> I demonstrated symmetric encryption using AES, where the same password
> is used for encryption and decryption. I also demonstrated asymmetric
> encryption using RSA, where the public key encrypts the data and the
> private key decrypts it.

### Viva questions

1.  What is encryption?
2.  What is symmetric encryption?
3.  What is asymmetric encryption?
4.  What is AES?
5.  What is RSA?
6.  Which key is used for decryption in RSA?

------------------------------------------------------------------------

## Practical 8: Web Application Security Testing with OWASP ZAP

**Aim:** To identify security vulnerabilities in a web application using
OWASP ZAP.

### What is OWASP ZAP?

OWASP ZAP (Zed Attack Proxy) is a web application security testing tool
used to identify security weaknesses.

### Installation

``` bash
sudo apt install zaproxy -y
```

If the package is not available, use the official ZAP installation
method.

### Procedure

**Step 1: Open ZAP.**

``` bash
zaproxy
```

**Step 2:** Select a temporary session.

**Step 3:** Open your browser through ZAP's automated browser option.

**Step 4:** Enter a local application URL, for example:

``` text
http://127.0.0.1:8080
```

**Step 5:** Browse the application so ZAP can observe the requests.

**Step 6:** Open the **Alerts** section.

**Step 7:** Examine the findings.

Common findings include:

-   Missing security headers.
-   Cookie security weaknesses.
-   Information disclosure.
-   Cross-site scripting indicators.
-   SQL injection indicators.

**Step 8:** Generate a report.

> **Important:** Passive scanning observes traffic. Active scanning
> sends test requests that may modify application data. Use active
> scanning only against your own intentionally vulnerable lab
> application.

### Explanation for the practical examination

> I used OWASP ZAP as a proxy to inspect web application requests and
> responses. I analyzed the security alerts to identify potential
> vulnerabilities and understand how they can be fixed.

### Viva questions

1.  What is OWASP?
2.  What is ZAP?
3.  What is a proxy?
4.  What is passive scanning?
5.  What is active scanning?
6.  What is a security header?

------------------------------------------------------------------------

## Practical 9: SQL Injection

**Aim:** To understand SQL injection vulnerabilities and demonstrate how
they can be prevented.

### What is SQL Injection?

SQL Injection is a web application vulnerability in which an attacker
manipulates database queries through untrusted user input.

### Part A: Understand the vulnerability

Consider this SQL query:

``` sql
SELECT * FROM users
WHERE username = 'admin'
AND password = '12345';
```

Suppose an application directly combines user input with this query. An
attacker might enter specially crafted SQL syntax to change the query's
meaning.

For a controlled demonstration, use a local vulnerable application such
as DVWA (Damn Vulnerable Web Application).

### Part B: Set up DVWA

This procedure uses a Docker-free installation with Kali Linux, PHP, and
MariaDB/MySQL.

**Install the required packages.**

``` bash
sudo apt install apache2 mariadb-server php php-mysqli php-gd git -y
```

**Start the services.**

``` bash
sudo service apache2 start
sudo service mariadb start
```

**Download DVWA.**

``` bash
cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git
```

**Set up the configuration.**

``` bash
cd /var/www/html/DVWA/config
sudo cp config.inc.php.dist config.inc.php
```

Set the appropriate database credentials in the configuration file and
create the DVWA database and user.

Open:

``` text
http://127.0.0.1/DVWA/
```

Follow the setup page to create the database.

### Part C: Perform the demonstration

1.  Log in to DVWA.
2.  Set the security level to **Low**.
3.  Open the **SQL Injection** section.
4.  Examine how the application handles user input.
5.  Test how input can change the database query.
6.  Observe the results.

### Part D: Prevention

Use parameterized queries instead of directly joining user input into
SQL.

Python example:

``` python
cursor.execute(
    "SELECT * FROM users WHERE username = %s",
    (username,)
)
```

### Explanation for the practical examination

> I demonstrated SQL injection using a deliberately vulnerable local
> application. I understood how unsafe user input can manipulate
> database queries and how parameterized queries prevent this
> vulnerability.

### Viva questions

1.  What is SQL Injection?
2.  What is a database?
3.  What is a query?
4.  What is a prepared statement?
5.  How can SQL Injection be prevented?

------------------------------------------------------------------------

## Practical 10: Cross-Site Scripting (XSS)

**Aim:** To understand XSS vulnerabilities and demonstrate their
prevention.

### What is XSS?

Cross-Site Scripting is a web security vulnerability in which malicious
JavaScript executes in another user's browser through an application
that does not properly handle untrusted input.

### Part A: Understand XSS

Suppose a website accepts a user's name and displays it. An unsafe
application might directly insert the input into HTML.

For a controlled local test, use this input:

``` html
<script>alert('XSS Demonstration')</script>
```

If the application incorrectly handles the input, the browser may
execute the JavaScript and display an alert.

### Part B: Perform the practical

You can use the same DVWA installation from Practical 9.

1.  Open DVWA.
2.  Select **DVWA Security**.
3.  Set the security level to **Low**.
4.  Open the **XSS (Reflected)** section.
5.  Enter your own test input.
6.  Observe the browser response.
7.  Understand whether the input is treated as text or executable
    HTML/JavaScript.

Only test in your local DVWA environment.

### Part C: Prevention

Use proper output encoding.

Python example:

``` python
import html

user_input = "<script>alert('XSS')</script>"
safe_output = html.escape(user_input)
print(safe_output)
```

Output:

``` text
&lt;script&gt;alert(&#x27;XSS&#x27;)&lt;/script&gt;
```

The browser should display the input as text rather than execute it as
HTML.

### Explanation for the practical examination

> I demonstrated reflected XSS using DVWA. I learned that improper
> handling of user input can cause JavaScript to execute in a victim's
> browser. Output encoding and safe handling of user input help prevent
> XSS.

### Viva questions

1.  What is XSS?
2.  What is JavaScript?
3.  What is reflected XSS?
4.  What is stored XSS?
5.  How can XSS be prevented?
6.  What is output encoding?

------------------------------------------------------------------------

## Practical 11: Secure Coding Practices

**Aim:** To implement secure coding practices in a programming project.

### What is secure coding?

Secure coding means writing programs in a way that reduces security
vulnerabilities and protects sensitive information.

This practical uses Python.

### Procedure

**Step 1: Create a Python file.**

``` bash
nano secure_app.py
```

**Step 2: Write the following code.**

``` python
import hashlib
import re
import html

# Input validation
username = input("Enter username: ")

if not re.fullmatch(r"[a-zA-Z0-9_]{3,20}", username):
    print("Invalid username")
else:
    print("Valid username")

# Password hashing demonstration
password = "MyPassword123"
hashed_password = hashlib.sha256(password.encode()).hexdigest()
print("Password Hash:", hashed_password)

# Safe HTML output
user_input = "<script>alert('XSS')</script>"
safe_input = html.escape(user_input)
print("Safe Output:", safe_input)
```

**Step 3: Save and execute.**

``` bash
python3 secure_app.py
```

**Step 4: Enter different usernames.**

Try a valid username:

``` text
rahul123
```

Then try an invalid username:

``` text
rahul@123
```

Observe the validation results.

### Important concepts

  Secure coding practice   Purpose
  ------------------------ --------------------------------------
  Input validation         Reject invalid input
  Output encoding          Prevent XSS
  Password hashing         Avoid storing plain passwords
  Parameterized queries    Prevent SQL injection
  Access control           Restrict unauthorized users
  Error handling           Avoid exposing sensitive information

> **Security note:** SHA-256 demonstrates hashing, but real password
> storage should use Argon2id, bcrypt, or scrypt with appropriate salts
> and work factors.

### Explanation for the practical examination

> I implemented secure coding techniques in Python, including input
> validation, password hashing, and output encoding. These techniques
> help prevent common security vulnerabilities.

### Viva questions

1.  What is secure coding?
2.  What is input validation?
3.  What is password hashing?
4.  What is output encoding?
5.  Why should passwords not be stored in plain text?

------------------------------------------------------------------------

## Practical 12: Digital Signatures with GPG

**Aim:** To create and verify digital signatures using GPG.

### What is GPG?

GPG stands for GNU Privacy Guard. It is used for encryption, decryption,
and digital signatures.

A digital signature helps verify:

-   **Authenticity:** Who signed the file?
-   **Integrity:** Has the file been modified?
-   **Non-repudiation:** Provides evidence that the holder of the
    signing key signed it.

### Installation

``` bash
sudo apt install gnupg -y
```

### Procedure

**Step 1: Generate a key pair.**

``` bash
gpg --full-generate-key
```

Select the key type and size, and enter your name and email.

**Step 2: List your keys.**

``` bash
gpg --list-keys
```

**Step 3: Create a sample file.**

``` bash
echo "This is my digital signature practical" > document.txt
```

**Step 4: Sign the document.**

``` bash
gpg --clearsign document.txt
```

This creates:

``` text
document.txt.asc
```

**Step 5: Verify the signature.**

``` bash
gpg --verify document.txt.asc
```

**Step 6:** Modify the signed content in a separate copy and verify
again to understand signature failure.

### How does it work?

1.  GPG calculates a hash of the document.
2.  The hash is signed using the private key.
3.  The receiver verifies the signature using the public key.
4.  If the content is modified, verification fails.

### Explanation for the practical examination

> I generated a GPG key pair and digitally signed a document using my
> private key. Then I verified the signature using the public key to
> demonstrate document authenticity and integrity.

### Viva questions

1.  What is GPG?
2.  What is a digital signature?
3.  What is a public key?
4.  What is a private key?
5.  What is the difference between encryption and digital signing?

------------------------------------------------------------------------

## Practical 13: Network Traffic Analysis with Wireshark

**Aim:** To analyze network traffic and identify security-related
information using Wireshark.

### What is Wireshark?

Wireshark is a network protocol analyzer that captures and examines
packets travelling through a network interface.

### Installation

``` bash
sudo apt install wireshark -y
```

### Procedure

**Step 1: Start Wireshark.**

``` bash
wireshark
```

**Step 2: Select your network interface.**

For example:

-   `eth0`
-   `ens33`
-   `wlan0`

**Step 3:** Start capturing packets.

**Step 4: Open another terminal and generate traffic.**

``` bash
ping -c 4 google.com
```

**Step 5:** Return to Wireshark. You should see packets appearing in the
capture window.

**Step 6: Apply display filters.**

  Filter                   Purpose
  ------------------------ -----------------------------------
  `icmp`                   Shows ICMP packets
  `dns`                    Shows DNS packets
  `tcp`                    Shows TCP packets
  `udp`                    Shows UDP packets
  `http`                   Shows HTTP packets
  `ip.addr == 127.0.0.1`   Shows packets involving localhost

**Step 7:** Select a packet and examine:

-   Source IP address.
-   Destination IP address.
-   Protocol.
-   Packet length.
-   Packet details.

**Step 8:** Stop capturing and save your capture as a `.pcapng` file if
required.

### Explanation for the practical examination

> I used Wireshark to capture and analyze network packets. I generated
> ICMP traffic using ping and applied protocol filters to examine source
> addresses, destination addresses, and packet information.

### Viva questions

1.  What is Wireshark?
2.  What is packet capturing?
3.  What is a protocol?
4.  What is an IP address?
5.  What is a packet filter?
6.  What is the difference between TCP and UDP?

------------------------------------------------------------------------

## End of Practicals

This guide covers the 12 cybersecurity practicals listed in the
laboratory preparation document, from network scanning and vulnerability
assessment to secure coding, digital signatures, and packet analysis.
