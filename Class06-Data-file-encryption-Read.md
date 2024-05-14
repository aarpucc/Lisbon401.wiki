### You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
* Confidentiality: refers to the principle of restricting access to or knowledge of certain information to certain individuals. A company may not want competitors to know its trade secrets, key personnel salaries, customer list, products in development, or sales and marketing plans. A law firm may want to preserve attorney-client privilege, a healthcare organization may want to protect ePHI and comply with HIPAA/HITECH requirements, business partners may want to keep transaction details between themselves and so on, therefore, it is imperative to establish countermeasures that can mitigate unauthorized access and disclosure.
* Integrity: Refers to the principle of preventing data tampering. Data integrity is critical in business transactions where unauthorized changes to data (whether intentional or accidental) can lead to misreporting and (in the case of fraudulent changes) financial losses. Just like confidentiality, integrity can also be compromised during data transfers through man-in-the-middle or on-path attacks (where attackers can intercept the data, make changes, and then forward the changed data to the intended recipient) or through a direct server hack.
* Availability: When you need it and the data becomes inaccessible? That could be a problem, right? In the case of file transfers, data access issues can be caused by a variety of reasons. Power outages, network outages, server failures, lost files, DDoS attacks, and natural disasters are events that can render data inaccessible. Availability issues can be a serious problem, especially if they involve business-critical data. Even more so if the data is part of a supply chain, where multiple organizations or business units may suffer.
### Explain how hashing verifies data integrity using non-technical terms.
* Hashing is like creating a unique fingerprint for the data you want to encrypt. It takes all the data and instructions and puts them through a special mathematical process. This process creates a short, scrambled code that represents the initial data. We'll call this a "hash."
* If we send someone the data to analyze and if anything changes. They write down the modified data and also write down the original hash you gave them. So when recovering the original data you can use the same hashing process on the modified data. This creates a new hash code based on the changes.
* Combining the codes:
So if the original data has not been changed, the new hash you create will be exactly the same as the original hash you had. They are like fingerprints – if they match, the data is likely to be the same, however:
* Catching tampering:
If someone changes a single piece of data or instruction, the new hash will be different. It's like a fingerprint mismatch. This indicates that the information has been changed.
* Benefits of hashing:
  * Fast and Efficient: Creating and comparing hash codes is much faster than comparing entire files or documents.
  * Detects any changes: Even small modifications will change the hash, making it a good way to detect changes.
  * Secure: The hash function itself is designed to be one-way. It is easy to create a hash from the data, but extremely difficult to recreate the original data from the hash alone.
* In the digital world:
Hashing is used to check the integrity of downloaded files, software updates, and passwords. It is a way of ensuring that the exact data expected is obtained, without any unexpected modifications.
### How is hashing and encryption different?
Ashing and encryption are important tools used for data security, but they serve different purposes:
* Hashing: checking data integrity
  * Hashing is like creating a unique fingerprint for that set of data to ensure that it has not been altered.
  * Creating a Hash: The data is put through a mathematical function like a hash function. This function scrambles data into a shorter, fixed-length code called a hash.
  * Checking integrity: If someone modifies the data even slightly, the hash will be completely different. It's like a fingerprint: a small change creates a new fingerprint.
  * Benefits:
   * Fast and Efficient: Creating and comparing hash codes is faster than comparing entire files.
   * Detects any changes: Even small modifications alter the hash, making it a good way to detect tampering.
   * One-way function: It is easy to create a hash from the data, but it is very difficult to recreate the original data from the hash alone.
  * Hashing: Used to verify the integrity of downloaded files, software updates, or to securely store password representations (not actual passwords).
  * Purpose Verify data integrity
  * Original Data Not recovered from the hash
  * Speed Faster (compare shorter hash codes)
  * Tampering Check Detects any changes
* Encryption: protecting data privacy
  * It's like scrambling all the data with a secret code. This code (encryption key) is necessary to decrypt the data and read it.
  * Cryptography: Uses a secret key (encryption key) to scramble all data into an unreadable format called ciphertext.
  * Decryption: Only someone with the same secret key can decrypt the ciphertext back to the original data.
  * Encryption: Used to protect sensitive data at rest (stored on a disk) or in transit (sent over a network) to prevent unauthorized access.
  * Purpose Secure data confidentiality
  * Original Date
  * Can be recovered with the decryption key
  * Speed Slower (encrypts/decrypts entire data)
  * Tampering Check May or may not detect tampering
In some cases, both hashing and encryption can be used together to increase security. Like this:
***

source:
[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)
[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)