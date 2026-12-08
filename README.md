:::writing{variant="document" id="63822"}
# 🔐 SecureVault – File Encryption and Decryption Tool

## 📌 Project Overview

SecureVault is a Python-based file encryption and decryption application designed to protect sensitive information from unauthorized access. The application uses **AES-256-GCM (Advanced Encryption Standard – Galois/Counter Mode)** to securely encrypt files and authenticate their contents.

It uses password-based key derivation with PBKDF2-HMAC-SHA256 and a randomly generated salt to derive a secure encryption key. Each encryption operation also generates a unique random nonce, ensuring that encrypted outputs differ even when the same file and password are used.

The application provides a web-based interface using HTML, CSS, JavaScript, and Flask, with SQLite planned for maintaining file operation history.

## 🎯 Objectives

- Protect confidential files from unauthorized access.
- Implement AES-256-GCM encryption and decryption.
- Generate encryption keys using password-based key derivation.
- Use random salt and nonce for every encryption operation.
- Detect incorrect passwords and modified encrypted files.
- Provide a user-friendly file upload interface.

## ✨ Key Features

1. **AES-256-GCM Encryption:** Authenticated encryption for file protection.
2. **Password-Based Security:** Uses PBKDF2-HMAC-SHA256 to derive encryption keys.
3. **Random Salt Generation:** Generates a unique salt for every encryption.
4. **Secure Decryption:** Recovers original file contents using the correct password.
5. **File Upload:** Supports uploading files through the web interface.
6. **File Integrity Verification:** Detects tampering through GCM authentication.
7. **Activity History:** Designed to maintain encryption and decryption records using SQLite.
8. **Web Interface:** Provides separate encryption, decryption, and history pages.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Cryptography | Encryption implementation |
| AES-256-GCM | Authenticated file encryption |
| PBKDF2-HMAC-SHA256 | Password-based key derivation |
| Flask | Web application framework |
| HTML5 | Webpage structure |
| CSS3 | User interface design |
| JavaScript | Frontend interactions |
| SQLite | Activity history database |

## 🔄 Project Workflow

1. Select a file for encryption.
2. Enter an encryption password.
3. Generate a random salt and nonce.
4. Derive a 256-bit encryption key using PBKDF2.
5. Encrypt the original file using AES-256-GCM.
6. Save the encrypted output with the `.enc` extension.
7. Upload the encrypted file for decryption.
8. Enter the original password.
9. Authenticate and decrypt the encrypted data.
10. Recover the original file.

## 📂 Project Structure

```text
File_Encryption_Tool/
│
├── app.py
├── config.py
├── encrypt.py
├── decrypt.py
├── init.py
├── models.py
├── database.py
├── test_encryption.py
├── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── encrypt.html
│   ├── decrypt.html
│   └── history.html
│
├── static/
│   ├── style.css
│   └── script.js
│
├── uploads/
├── encrypted_files/
├── decrypted_files/
│
└── file_encryption.db
```

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project folder

```bash
cd File_Encryption_Tool
```

### Step 3: Create a virtual environment

```bash
python -m venv venv
```

### Step 4: Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the application

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

## 🧪 Testing

Run the encryption unit tests:

```bash
python -m unittest test_encryption -v
```

Test cases include:

- File encryption.
- File decryption.
- Incorrect password handling.
- Original file content verification.

## 🔒 Security Considerations

- Never share encryption passwords.
- Keep important encryption credentials safe.
- Use a unique random salt and nonce for every encryption.
- Do not upload secret keys or confidential files to GitHub.
- Never commit the virtual environment or generated sensitive files.
- Keep backups of important original files.

## 🚀 Future Enhancements

- Password strength indicator.
- Drag-and-drop file upload.
- Multiple file encryption.
- Encryption and decryption activity dashboard.
- Secure key management.
- File size and encryption performance analysis.
- Improved graphical user interface.

## 👨‍💻 Project Category

**Cybersecurity | Cryptography | Python Development | File Security**

---

Developed as a cybersecurity project to demonstrate practical implementation of cryptographic techniques and secure file handling.# File-encryption-tool
