## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
1. To preserve confidentiality, I would implement encryption for data-at-rest using OpenPGP and data-in-transit using secure protocols like SFTP and FTPS. I would also set up 2-factor authentication to restrict access.

2. To preserve integrity, I would enable hash functions and digital signatures that can detect any unauthorized changes to data.

3. To ensure availability, I would set up a high availability (HA) cluster with either an active-passive or active-active configuration to reduce downtime.

## Explain how hashing verifies data integrity using non-technical terms.
- Hashing works like a fingerprint for data. When a file is hashed it produces a unique string of text. If the file is changed and hashed again, it will produce a different string. By comparing the hashes, you can easily check if a file has been altered or tampered. If the hashes match, the data integrity is verified.

## How is hashing and encryption different?
- Hashing produces a fingerprint that represents the data, while encryption scrambles the actual data using a secret key. Hashing is used to verify integrity as it detects changes. Encryption is used to provide confidentiality by making data unreadable without the key. Hashing the data does not change it, while encryption transforms the data into ciphertext.

## Things I want to know more about

##Sources 
https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet
https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/