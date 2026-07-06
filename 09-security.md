# 09 — Security Architecture

The application implements security controls at multiple layers of the stack, protecting against duplicate entry fraud, request spam, token hijacking, and decryption exploits.

---

## 🔑 Cryptographic QR Decryption Logic

QR tickets do not expose raw delegate IDs. Instead, they contain encrypted AES payloads. The backend decrypts these payloads dynamically on verification:

### **1. CryptoJS Compatible Cipher Format**
Payloads are encrypted using the CryptoJS AES engine, which wraps ciphertext in an OpenSSL-compatible format:
- **Salt Prefix:** The first 8 bytes of the binary data match the ASCII string `Salted__`.
- **Salt Key:** Bytes 8 to 15 contain an 8-byte salt value.
- **Payload:** The remaining bytes contain the AES-256-CBC encrypted ciphertext.

### **2. Dynamic Key Derivation: EVP Bytes-To-Key**
Because CryptoJS derives cryptographic keys from a password and salt using the OpenSSL `EVP_BytesToKey` algorithm, the backend uses a custom key derivation helper:
```python
def _evp_bytes_to_key(password: bytes, salt: bytes, key_len: int, iv_len: int):
    derived = b""
    block = b""
    while len(derived) < key_len + iv_len:
        block = MD5.new(block + password + salt).digest()
        derived += block
    return derived[:key_len], derived[key_len:key_len + iv_len]
```
This routine derives a 256-bit AES key (32 bytes) and a 128-bit IV (16 bytes) from the system's `QR_SECRET_KEY` and the salt parsed from the QR code.

### **3. Decryption and Unpadding Flow**
1. **Base64 Normalization:** The input ciphertext string is normalized by replacing URL-safe characters (`-` and `_` with `+` and `/`) and restoring missing padding markers (`=`).
2. **EVP Key Derivation:** The salt value is extracted from bytes 8–15 to generate the AES key and IV.
3. **AES Decryption:** Decrypts the payload using the `pycryptodome` library:
   ```python
   cipher = AES.new(key, AES.MODE_CBC, iv)
   decrypted = cipher.decrypt(encrypted)
   ```
4. **PKCS#7 Unpadding:** Reads the final byte value of the block (`pad_len = decrypted[-1]`). If the value falls between 1 and 16, the corresponding number of padding bytes are stripped.
5. **ID Extraction:** The unpadded bytes are decoded to UTF-8 to extract the `delegate_id`.

---

## 🛑 Rate Limiting & Throttling

To prevent brute-force attacks or database resource exhaustion, the API enforces rate limits on protected endpoints using DRF's throttling middleware:

- **Anonymous Users (`anon`):** Restricted to **100 requests per hour**.
- **Authenticated Users (`user`):** Restricted to **5,000 requests per hour**.
- **QR Verification (`qr_verify`):** Restricted to **1,000 requests per minute** per scanner account. This rate limit handles high-throughput scanning during peak event check-ins while protecting against brute-force scan requests.

---

## 🛡 Security Header Policies

In production, the backend configures security middleware settings to enforce browser-level protections:

- **`X-Frame-Options = "DENY"`:** Prevents clickjacking attacks by blocking the app from rendering inside third-party `<iframe>` blocks.
- **`SECURE_CONTENT_TYPE_NOSNIFF = True`:** Prevents MIME-sniffing attacks by instructing browsers to adhere strictly to server-provided content headers.
- **`SECURE_BROWSER_XSS_FILTER = True`:** Enables standard cross-site scripting (XSS) filters on older web browsers.
- **`CSRF_COOKIE_SECURE = True`** & **`SESSION_COOKIE_SECURE = True`**: Ensures cookies are only transmitted over encrypted HTTPS connections.

---

## 💻 Protection Against Injection Attacks

- **SQL Injection:** The database layer uses a dummy engine that does not process SQL commands. The primary storage layer, MongoDB, does not execute raw strings. Database queries are formatted as BSON schemas via MongoEngine, eliminating SQL injection vectors.
- **NoSQL Injection:** MongoDB queries are structured as objects, avoiding dynamic query string evaluations:
  ```python
  Attendee.objects(event_name=event_name, delegate_id=delegate_id)
  ```
  Since inputs are passed directly to query parameters rather than evaluated dynamically, NoSQL statement injection is blocked.
- **XSS Protections:** Next.js automatically sanitizes strings rendered in React layouts, protecting users against malicious HTML inputs.
