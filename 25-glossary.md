# 25 — Technical Glossary

Definitions for technical terms, frameworks, and tools used in the system:

- **AES-256-CBC:** Advanced Encryption Standard cipher using a 256-bit key size running in Cipher Block Chaining mode.
- **AP Isolation (Access Point Isolation):** A router configuration that blocks connected wireless client devices from communicating directly with each other. Must be disabled for LAN deployments.
- **Audit Log:** An immutable history log tracking administrative and user actions.
- **BSON (Binary JSON):** The binary serialization format MongoDB uses to store documents.
- **CORS (Cross-Origin Resource Sharing):** A browser security feature that restricts web pages from making requests to a different domain than the one that served the page.
- **CryptoJS:** A JavaScript library of cryptographic standards. The system decodes its ciphertext outputs in Python.
- **delegate_id:** A unique ticket identifier assigned to event attendees.
- **Django REST Framework (DRF):** A toolkit for building web APIs in Django.
- **EVP Bytes-to-Key:** An OpenSSL key derivation algorithm used to generate cryptographically secure keys and IVs from passphrases and salts.
- **Gunicorn:** A Python WSGI HTTP server designed to handle concurrent Python processes.
- **JWT (JSON Web Token):** A stateless token standard used to securely transmit credentials between clients and servers.
- **LAN (Local Area Network):** A private computer network restricted to a local physical area, such as a building or event venue.
- **mkcert:** A development tool that creates locally trusted SSL certificates.
- **MongoEngine:** A Document Object-Document Mapper (ODM) for mapping Python objects to MongoDB.
- **NoSQL:** A class of database management systems that store data in formats other than relational tables.
- **NotUniqueError:** An ODM exception raised when a write operation violates a unique index constraint.
- **openpyxl:** A Python library for reading and writing Excel spreadsheet files.
- **PKCS#7 Padding:** A standard padding scheme for block ciphers, filling empty block slots with byte value markers.
- **pycryptodome:** A Python cryptography library.
- **qr_fingerprint:** A unique field storing the raw encrypted QR code payload to prevent duplicate scan entries.
- **Rate Limiting:** A control policy that limits the number of requests a client can make within a given window.
- **Self-Signed Certificate:** An SSL certificate signed by the entity that created it, rather than a trusted certificate authority.
- **Shadcn UI:** A collection of reusable UI components styled with Tailwind CSS.
- **WSGI (Web Server Gateway Interface):** A standard interface for Python web applications to communicate with web servers.
- **ZXing (Zebra Crossing):** An open-source multi-format barcode and QR code image processing library.
