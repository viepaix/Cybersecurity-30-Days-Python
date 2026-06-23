# 30-Day Python + Cybersecurity YouTube Series — Checklist

Track each video from idea to publish. Days 1–3 cover Python fundamentals; Days 4–30 build practical cybersecurity tools with Python.

**Per-video workflow (check these for every day):**
`[ ] Research & outline` → `[ ] Write/test code` → `[ ] Record` → `[ ] Edit` → `[ ] Thumbnail + title` → `[ ] Publish`

> ⚠️ **Ethics note:** All offensive tools (scanners, crackers, sniffers, keyloggers) are for educational use on systems you own or have written permission to test. State this in every relevant video.

---

## Phase 1 — Python Foundations (Days 1–3)

### Day 1 — Python Setup & Basics
- [ ] **Research:** install Python, choose an IDE (VS Code), pip, running scripts
- [ ] **Topics:** variables, data types (str, int, float, bool), `print()`, `input()`, comments
- [ ] **Demo:** tiny interactive script (e.g. greeting / simple calculator)
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 2 — Control Flow & Functions
- [ ] **Research:** clean code basics, indentation rules
- [ ] **Topics:** `if/elif/else`, `for`/`while` loops, `range()`, functions, arguments, return values
- [ ] **Demo:** number-guessing game
- [ ] Code tested · [ ] Recorded · [ ] Edited · [ ] Published

### Day 3 — Data Structures, Files & Modules
- [ ] **Research:** standard library overview, `import`, virtual environments
- [ ] **Topics:** lists, dicts, tuples, sets, reading/writing files, `os`/`sys` basics
- [ ] **Demo:** read a text file and count word frequency
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

---

## Phase 2 — Cybersecurity with Python (Days 4–30)

### Day 4 — Intro to Cybersecurity + Python Toolkit Setup
- [ ] **Research:** CIA triad, red vs blue team, legal/ethics, lab setup (VM, Kali, VirtualBox)
- [ ] **Topics:** virtual environments, useful libraries (`requests`, `scapy`, `cryptography`, `socket`)
- [ ] **Demo:** set up a safe practice lab
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published
      
### Day 5 — Networking Basics with Sockets
- [ ] **Research:** TCP/IP, ports, client/server model
- [ ] **Topics:** `socket` module, create TCP client/server
- [ ] **Demo:** simple chat or echo server
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 6 — Build a Port Scanner
- [ ] **Research:** well-known ports, TCP connect scan, threading basics
- [ ] **Topics:** sockets + threading for speed
- [ ] **Demo:** multithreaded port scanner
- [ ] Code tested
- [ ] Recorded
- [ ] Edited
- [ ] Published
      
### Day 7 — Banner Grabbing & Service Detection
- [ ] **Research:** service banners, fingerprinting
- [ ] **Topics:** connecting to ports and reading responses
- [ ] **Demo:** extend the port scanner to grab banners
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 8 — HTTP Requests with Python
- [ ] **Research:** HTTP methods, status codes, headers
- [ ] **Topics:** `requests` library, GET/POST, headers, sessions
- [ ] **Demo:** check site status / send custom headers
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 9 — Web Recon & Scraping
- [ ] **Research:** OSINT basics, robots.txt, responsible scraping
- [ ] **Topics:** `BeautifulSoup`, parsing HTML, extracting links/emails
- [ ] **Demo:** scrape links/metadata from a target page
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 10 — Hashing Fundamentals
- [ ] **Research:** hashing vs encryption, MD5/SHA, salting
- [ ] **Topics:** `hashlib`, generating/comparing hashes
- [ ] **Demo:** file integrity checker
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 11 — Password Dictionary Attack
- [ ] **Research:** brute force vs dictionary, wordlists (rockyou)
- [ ] **Topics:** iterating wordlists, hashing candidates
- [ ] **Demo:** crack a sample hash with a wordlist
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 12 — Symmetric Encryption
- [ ] **Research:** symmetric vs asymmetric, AES, keys
- [ ] **Topics:** `cryptography` Fernet, encrypt/decrypt
- [ ] **Demo:** encrypt and decrypt a file
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 13 — Asymmetric Encryption (RSA)
- [ ] **Research:** public/private keys, digital signatures
- [ ] **Topics:** RSA key generation, encrypt/sign
- [ ] **Demo:** RSA message exchange
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 14 — Classical Ciphers
- [ ] **Research:** Caesar, substitution, XOR ciphers
- [ ] **Topics:** string manipulation, modular math
- [ ] **Demo:** Caesar cipher encoder/decoder + brute force
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 15 — Steganography
- [ ] **Research:** hiding data in images, LSB technique
- [ ] **Topics:** `Pillow`, manipulating pixels
- [ ] **Demo:** hide and extract a secret message in a PNG
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 16 — Packet Sniffing with Scapy
- [ ] **Research:** packets, headers, promiscuous mode, permissions
- [ ] **Topics:** `scapy` sniff, filtering packets
- [ ] **Demo:** sniff and print packet summaries
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 17 — ARP Spoofing Detector
- [ ] **Research:** ARP, MITM attacks, ARP cache poisoning
- [ ] **Topics:** monitoring ARP packets with scapy
- [ ] **Demo:** detect duplicate MAC/IP mappings
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 18 — Network Scanner with Scapy
- [ ] **Research:** ARP scanning, host discovery
- [ ] **Topics:** crafting ARP requests, parsing responses
- [ ] **Demo:** list live hosts on a subnet
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 19 — DNS & Subdomain Enumeration
- [ ] **Research:** DNS records, subdomain discovery
- [ ] **Topics:** `dnspython`, querying records, wordlist enumeration
- [ ] **Demo:** subdomain finder
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 20 — Web Directory Brute Forcing
- [ ] **Research:** hidden paths, dirbuster concept, status codes
- [ ] **Topics:** `requests` + wordlist, threading
- [ ] **Demo:** directory/file discovery tool
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 21 — Keylogger (Educational)
- [ ] **Research:** ethics & legality, how keyloggers work, detection
- [ ] **Topics:** `pynput`, capturing key events, logging
- [ ] **Demo:** simple keystroke logger (on your own machine)
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 22 — Password Manager / Vault
- [ ] **Research:** secure storage, key derivation (PBKDF2)
- [ ] **Topics:** `cryptography`, master password, encrypted store
- [ ] **Demo:** CLI password vault
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 23 — Log File Analysis
- [ ] **Research:** common log formats (Apache/auth.log), regex
- [ ] **Topics:** `re` module, parsing, aggregating
- [ ] **Demo:** parse a log and summarize events
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 24 — Brute Force / Intrusion Detection from Logs
- [ ] **Research:** failed-login patterns, thresholds, alerting
- [ ] **Topics:** counting events, flagging suspicious IPs
- [ ] **Demo:** detect brute-force attempts in auth logs
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 25 — Email / Phishing Analysis
- [ ] **Research:** email headers, SPF/DKIM, phishing indicators
- [ ] **Topics:** `email` module, parsing headers, extracting links
- [ ] **Demo:** analyze a .eml file for red flags
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 26 — Hash Identifier & Cracker Tool
- [ ] **Research:** hash types/lengths, identification
- [ ] **Topics:** pattern matching, combining hashlib + wordlist
- [ ] **Demo:** identify hash type and attempt crack
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 27 — Basic Vulnerability Scanning
- [ ] **Research:** CVEs, version checks, scanning concepts
- [ ] **Topics:** banner grabbing + version lookup
- [ ] **Demo:** flag outdated services from scan results
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 28 — API Security & Tokens
- [ ] **Research:** API keys, JWT, OAuth basics, secrets handling
- [ ] **Topics:** `requests` with auth, decoding JWT, `.env` files
- [ ] **Demo:** authenticate to an API + inspect a JWT
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 29 — Build a Combined Security Toolkit
- [ ] **Research:** CLI design, `argparse`, packaging
- [ ] **Topics:** combine earlier scripts into one menu-driven tool
- [ ] **Demo:** multi-tool CLI (scanner + hasher + more)
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

### Day 30 — Capstone Project & Series Recap
- [ ] **Research:** next steps, certs (Security+, OSCP), career paths
- [ ] **Topics:** polish capstone, publish code to GitHub
- [ ] **Demo:** showcase the full toolkit + recap the journey
- [ ] Code tested
- [ ] Recorded
- [ ] [ ] Edited
- [ ] [ ] Published

---

## Series Progress

- [ ] Phase 1 complete (Days 1–3)
- [ ] Phase 2 complete (Days 4–30)
- [ ] All code pushed to GitHub
- [ ] Playlist created and organized
