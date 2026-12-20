# 🔐 Hash Identifier | Python Cybersecurity Project

![Python](https://img.shields.io/badge/Python-3.13+-blue?logo=python)
![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-red)
![Platform](https://img.shields.io/badge/Platform-Windows%20PowerShell-blue)
![Project](https://img.shields.io/badge/Project-Hash%20Identification-green)

## 📌 Project Overview

Hash Identifier is a Python-based cybersecurity tool designed to identify potential hashing algorithms by analyzing hash strings.

The tool examines hash length, prefixes, and character patterns to identify possible algorithms and display confidence levels with explanations.

In this project, I executed and tested the Hash Identifier tool using Windows PowerShell to understand how different cryptographic hash formats are identified.

I successfully tested four different hash formats:

- MD5
- SHA-256
- MySQL5
- bcrypt

The testing helped me understand hash identification techniques, algorithm recognition, and how multiple hashing algorithms can share similar characteristics.

---

## 🎯 Project Objectives

- Understand cryptographic hash identification.
- Explore different hashing algorithms.
- Analyze hash lengths and recognizable prefixes.
- Execute a Python-based security tool.
- Understand confidence levels in hash identification.
- Gain practical experience using PowerShell for cybersecurity testing.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Hash identification tool |
| Windows PowerShell | Command-line environment |
| Hash Identifier | Hash algorithm recognition |
| just | Executing the Python tool |
| Cryptographic Hashing | Understanding hash structures |

---

## ⚙️ How the Tool Works

Hash Identifier analyzes the input string and compares its characteristics against known hash formats.

### 🔍 Hash Identification Workflow

```text
             ┌───────────────────────┐
             │      User Input       │
             │      Hash String      │
             └───────────┬───────────┘
                         │
                         ▼
             ┌───────────────────────┐
             │   Analyze Hash Length │
             │      and Prefix       │
             └───────────┬───────────┘
                         │
                         ▼
             ┌───────────────────────┐
             │  Examine Character    │
             │       Patterns        │
             └───────────┬───────────┘
                         │
                         ▼
             ┌───────────────────────┐
             │ Compare Known Hash    │
             │      Algorithms       │
             └───────────┬───────────┘
                         │
                         ▼
             ┌───────────────────────┐
             │ Generate Possible     │
             │ Algorithm Candidates  │
             └───────────┬───────────┘
                         │
                         ▼
             ┌───────────────────────┐
             │ Display Algorithm,    │
             │ Confidence & Reason   │
             └───────────────────────┘
```

---

## 🚀 Project Execution

I executed the Hash Identifier tool through Windows PowerShell.

### Step 1: Navigate to the Project Directory

```powershell
cd C:\Users\viren\Cybersecurity-Projects\PROJECTS\foundations\hash-identifier
```

### Step 2: Execute the Hash Identifier

The following command was used to identify different hash formats:

```powershell
just run -- <hash_value>
```

The tool analyzes the supplied input and displays possible matching algorithms.

---

# 🧪 Practical Testing and Results

## 🔹 Test 1: MD5 Hash Identification

### Input Hash

```text
5f4dcc3b5aa765d61d8327deb882cf99
```

### Command Executed

```powershell
just run -- 5f4dcc3b5aa765d61d8327deb882cf99
```

### Results

| Algorithm | Confidence | Reason |
|-----------|------------|--------|
| MD5 | Medium | 32 hexadecimal characters |
| NTLM | Low | Also possible at this length |
| MD4 | Low | Also possible at this length |
| RIPEMD-128 | Low | Also possible at this length |

### 🔍 Observation

The tool identified MD5 as the most likely algorithm.

However, it also detected NTLM, MD4, and RIPEMD-128 as possible candidates because these algorithms can produce hashes with the same hexadecimal length.

### ✅ What I Learned

Hash length alone cannot guarantee the exact hashing algorithm.

Multiple algorithms may generate outputs with identical lengths, making additional information necessary for accurate identification.

---

## 🔹 Test 2: SHA-256 Hash Identification

### Input Hash

```text
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

### Command Executed

```powershell
just run -- e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

### Results

| Algorithm | Confidence | Reason |
|-----------|------------|--------|
| SHA-256 | Medium | 64 hexadecimal characters |
| SHA3-256 | Low | Also possible at this length |
| BLAKE2s-256 | Low | Also possible at this length |
| RIPEMD-256 | Low | Also possible at this length |

### 🔍 Observation

The tool identified SHA-256 as the most likely candidate.

However, other algorithms producing 256-bit outputs were also listed.

### ✅ What I Learned

Different cryptographic algorithms may generate hash values of the same length.

Therefore, hash identification requires examining multiple characteristics rather than relying exclusively on the number of characters.

---

## 🔹 Test 3: MySQL5 Hash Identification

### Input Hash

```text
*A4B6157319038724E3560894F7F932C8886EBFCF
```

### Command Executed

```powershell
just run -- '*A4B6157319038724E3560894F7F932C8886EBFCF'
```

### Results

| Algorithm | Confidence | Reason |
|-----------|------------|--------|
| MySQL5 | High | Starts with * followed by 40 uppercase hexadecimal characters |

### 🔍 Observation

The tool identified MySQL5 with high confidence.

Unlike the previous tests, this hash contained a distinctive structure that helped the tool identify its format more confidently.

### ✅ What I Learned

Some hash formats contain recognizable prefixes or structural patterns.

These characteristics can provide stronger identification signals than hash length alone.

---

## 🔹 Test 4: bcrypt Hash Identification

### Input Hash

```text
$2b$12$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36WQNQy.uK4Of2T7G.VHvgvWK
```

### Command Executed

```powershell
just run -- '$2b$12$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36WQNQy.uK4Of2T7G.VHvgvWK'
```

### Results

| Algorithm | Confidence | Reason |
|-----------|------------|--------|
| bcrypt | High | Recognizable $2b$ prefix |

### 🔍 Observation

The tool successfully identified bcrypt with high confidence.

The recognizable `$2b$` prefix allowed the tool to distinguish bcrypt from other hashing algorithms.

### ✅ What I Learned

Some password hashing formats include prefixes that provide information about the algorithm.

Recognizing these prefixes is useful when analyzing password hashes during authorized security assessments.

---

## 📊 Testing Summary

The following table summarizes the results obtained during practical testing.

| Test | Hash Algorithm | Confidence | Identification Method |
|------|----------------|------------|----------------------|
| 1 | MD5 | Medium | Hash length |
| 2 | SHA-256 | Medium | Hash length |
| 3 | MySQL5 | High | Structural pattern |
| 4 | bcrypt | High | Algorithm prefix |

### Key Findings

1. MD5 and SHA-256 were identified using hexadecimal hash lengths.
2. Multiple algorithms appeared as possible candidates for the same hash length.
3. MySQL5 was identified using its distinctive structure.
4. bcrypt was identified using its recognizable prefix.
5. Prefix-based identification produced high-confidence results in the tested examples.

---

### 1. Cryptographic Hashing

Hashing is a one-way mathematical process that converts input data into a fixed-length digest.

Hash functions are commonly used for:

- Password verification
- File integrity checking
- Digital signatures
- Data integrity verification

### 2. Hash Identification

Hash identification involves analyzing the structure of a hash string to determine which algorithms may have generated it.

### 3. Hash Length Analysis

Different algorithms generate digests of different lengths.

For example:

| Algorithm | Hexadecimal Length |
|-----------|-------------------|
| MD5 | 32 |
| SHA-1 | 40 |
| SHA-256 | 64 |
| SHA-512 | 128 |

However, different algorithms can share the same output length.

### 4. Prefix-Based Identification

Certain password hashing formats contain recognizable prefixes.

Examples:

- `$2b$` indicates bcrypt.
- `$argon2id$` indicates Argon2id.
- `$apr1$` indicates Apache MD5-crypt.

### 5. Confidence-Based Identification

The tool displays confidence levels to communicate how strongly the input matches a particular hash format.

High confidence indicates a stronger format match, not mathematical proof of the algorithm used.

---

## 🎯 Skills Practiced

- Cryptographic Hash Identification
- Hash Structure Analysis
- Python Security Tool Execution
- Windows PowerShell
- Command-Line Operations
- Pattern Recognition
- Cybersecurity Fundamentals
- Security Tool Testing

---

## ⚠️ Limitations

- Hash length alone cannot definitively identify an algorithm.
- Multiple hash algorithms may share similar characteristics.
- Confidence levels do not guarantee identification accuracy.
- Hash identification does not decrypt or 














