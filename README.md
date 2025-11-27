# Password Cracking Lab 🔐

This project demonstrates a basic password cracking lab using *Hashcat* and *John The Ripper* inside a safe and controlled virtual environment.  
The goal is to understand how weak passwords can be cracked and why strong password policies are important.

---

## Tools Used 🛠

- Kali Linux
- Hashcat
- John The Ripper
- Rockyou Wordlist
- VirtualBox or VMware

---

## Lab Setup ⚙

1. Installed Kali Linux inside VirtualBox.
2. Created a second test machine (Windows or Linux).
3. Created test accounts with different password strengths.
4. Extracted password hashes from the test machine.
5. Used cracking tools to test the strength of the passwords.

---

## Commands Used 💥

### John The Ripper

```bash
john hashes.txt
