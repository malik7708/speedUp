# Wi-Fi Security Auditing Tool

**For authorized penetration testing only.**

## Install

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/speedUp.git
cd speedUp

# Decrypt the binary (contact author for password)
gpg --decrypt speedUp.gpg > speedUp

# Install globally
sudo ln -s ~/speedUp /usr/local/bin/speedUp
sudo chmod +x /usr/local/bin/speedUp

# Install dependencies
sudo apt install aircrack-ng hcxtools hashcat wordlists
```

## Run

```bash
sudo speedUp   (for auto)
sudo speedUp --help  (for manual)
```
## Requirements
- Kali Linux
- Wireless adapter supporting monitor mode
- Written authorization to test the target network
