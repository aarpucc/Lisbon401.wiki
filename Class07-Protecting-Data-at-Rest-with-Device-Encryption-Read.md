### From your day to day computer use, provide examples of when data is at rest and when it is in transit.
* Data in transit, or data in motion, is data that actively moves from one location to another, over the Internet or through a private network. Data protection in transit is the protection of that data as it travels from network to network or is transferred from a local storage device to a cloud storage device – wherever the data is in motion, effective data protection measures for data in transit are critical, as data is often considered less secure while in motion. Example:
  * Web Browsing: When you browse the internet, data such as website content, login credentials, and form submissions are transmitted from web servers to your computer over the network, making it data in transit.
  * Email Sending: When you send an email, the message and its attachments are transmitted from your email client to the email server and then to the recipient's email server over the internet, making it data in transit.
  * File Uploads: Uploading files to cloud storage services, file-sharing platforms, or email attachments involves transmitting data from your device to remote servers over the internet, making it data in transit.
  * Instant Messaging: Sending messages, photos, or files via instant messaging platforms involves transmitting data between devices or servers over the internet, making it data in transit.
  * Online Shopping: When making online purchases, sensitive information such as credit card details and shipping addresses are transmitted from your device to the merchant's server over the internet, making it data in transit.
* Data at rest is data that is not actively moving from one device to another or from one network to another, such as data stored on a hard drive, laptop, flash drive, or otherwise archived/stored. Data at rest protection aims to protect inactive data stored on any device or network. Data at rest is considered less vulnerable than data in transit, attackers often consider data at rest a more valuable target than data in motion. example:
  * Stored documents: Word documents, Excel documents, presentations, and PDF files saved to your computer's hard drive or cloud storage are examples of data at rest.
  * Emails in Inbox: Emails received and stored in your email client's inbox are considered inactive data until accessed or moved.
  * Photos and videos: Stored on smartphones, computers or external hard drives are examples of data at rest until accessed or shared.
  * Database Entries: Information stored in databases, such as customer records, product catalogs, and inventory lists, is considered inactive data when it is not being actively queried or updated.
  * Archived files: ZIP files, compressed folders, or backups stored on a local drive or cloud storage service are examples of data at rest until extracted or restored.
***

### Explain the role data encryption with regards to the CIA triad.
Data encryption plays a crucial role in upholding the CIA's triad principles – Confidentiality, Integrity and Availability – by providing a robust layer of protection for sensitive information:
* Confidentiality:
Encryption ensures confidentiality by scrambling data into an unreadable format using cryptographic algorithms and keys. Only authorized people with access to the decryption key can decrypt and access the original information. This prevents unauthorized users, including hackers and malicious actors, from intercepting and understanding the encrypted data, thus safeguarding its confidentiality.
* Integrity:
Encryption helps maintain data integrity by protecting it from unauthorized modification or tampering. When data is encrypted, any change to its encrypted form will result in an entirely different ciphertext. By comparing encrypted data with its original ciphertext, organizations can verify its integrity. If the ciphertexts do not match, this indicates that the data has been compromised, ensuring that the data remains accurate, complete and unchanged.
* Availability:
By preventing unauthorized access and tampering and protecting data from security breaches and unauthorized modifications, encryption helps maintain the availability of critical information. Additionally, encryption can be combined with other security measures, such as access controls and backup systems, to ensure uninterrupted access to data when needed.
Thus, data encryption is a fundamental component of data security that aligns with the principles of the CIA triad. In this sense, by encrypting sensitive information, organizations can protect its confidentiality, maintain its integrity and indirectly contribute to its availability , thereby improving the overall cybersecurity posture and mitigating the risk of data breaches and unauthorized access.

***
source:
[Data Protection: Data In transit vs. Data At Rest](https://www.digitalguardian.com/blog/data-protection-data-in-transit-vs-data-at-rest)