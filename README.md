# 🔐 SteganoVault
### *Advanced Image Steganography Engine*

<div align="center">

![Steganography](https://img.shields.io/badge/🔐%20Steganography-LSB%20Algorithm-ff6b6b?style=for-the-badge&logo=security&logoColor=white)
![C Language](https://img.shields.io/badge/C-Language-00599C?style=for-the-badge&logo=c&logoColor=white)
![BMP Support](https://img.shields.io/badge/BMP-Images-4ecdc4?style=for-the-badge&logo=image&logoColor=white)
![Security](https://img.shields.io/badge/Security-Military%20Grade-red?style=for-the-badge&logo=shield&logoColor=white)

*Hide your secrets in plain sight with military-grade LSB steganography*

[🚀 Quick Start](#-quick-start) • [🎯 Features](#-features) • [🔧 Usage](#-usage) • [🧠 Algorithm](#-algorithm)

</div>

---

## 🌟 What is SteganoVault?

**SteganoVault** is a cutting-edge steganography tool that embeds secret data into BMP images using the **Least Significant Bit (LSB)** technique. Your secrets become invisible, hidden within innocent-looking images.

<div align="center">

```
┌─────────────────┐    🔐 ENCODE    ┌─────────────────┐
│   Secret File   │ ──────────────► │  Stego Image    │
│   (.txt/.c/.sh) │                 │   (.bmp)        │
└─────────────────┘                 └─────────────────┘
                                             │
                                             │ 🔓 DECODE
                                             ▼
                                    ┌─────────────────┐
                                    │ Recovered File  │
                                    │  (Original)     │
                                    └─────────────────┘
```

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎯 Core Capabilities
- **🔐 LSB Encoding** - Hide data in image pixels
- **🔓 Perfect Decoding** - Lossless data recovery
- **📁 Multi-Format** - Support .txt, .c, .sh files
- **🖼️ BMP Images** - Industry-standard bitmap format
- **🔍 Magic Signature** - Built-in data validation

</td>
<td width="50%">

### 🛡️ Security Features
- **🎭 Invisible Hiding** - No visual artifacts
- **🔒 Data Integrity** - Magic string validation
- **📊 Capacity Check** - Automatic size validation
- **⚡ Fast Processing** - Optimized algorithms
- **🚫 Error Handling** - Robust error management

</td>
</tr>
</table>

---

## 🚀 Quick Start

### 📋 Prerequisites

```bash
# Ensure GCC compiler is installed
gcc --version

# Verify you have make utility
make --version
```

### ⚡ Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd "Image Stegnography"

# Build the project
make

# You're ready to go! 🎉
```

---

## 🎮 Usage

### 🔐 Encoding (Hide Data)

```bash
# Hide a secret file in an image
./a.out -e source.bmp secret.txt [output.bmp]

# Example
./a.out -e beautiful.bmp secret.txt stego.bmp
```

### 🔓 Decoding (Extract Data)

```bash
# Extract hidden data from stego image
./a.out -d stego.bmp output_file

# Example
./a.out -d stego.bmp recovered
```

### 📱 Interactive Menu

```
┌─────────────────────────────────────────┐
│           🔐 SteganoVault v1.0          │
├─────────────────────────────────────────┤
│                                         │
│  Usage:                                 │
│  🔐 Encode: ./a.out -e <bmp> <secret>   │
│  🔓 Decode: ./a.out -d <stego> <output> │
│                                         │
│  Supported Formats:                     │
│  📁 Secret: .txt, .c, .sh              │
│  🖼️  Images: .bmp only                  │
│                                         │
└─────────────────────────────────────────┘
```

---

## 🧠 Algorithm Deep Dive

### 🔬 LSB Steganography Explained

<div align="center">

```
Original Pixel: 11010110 (214)
Secret Bit:     1
                ↓
Modified Pixel: 11010111 (215)
                       ↑
                   LSB Changed
```

</div>

### 🏗️ Data Structure

```
┌─────────────────────────────────────────────────────┐
│                  Stego Image Layout                 │
├─────────────────────────────────────────────────────┤
│ BMP Header (54 bytes)                               │
├─────────────────────────────────────────────────────┤
│ Magic String "#*" (16 bits)                        │
├─────────────────────────────────────────────────────┤
│ Extension Size (32 bits)                            │
├─────────────────────────────────────────────────────┤
│ File Extension (.txt/.c/.sh)                        │
├─────────────────────────────────────────────────────┤
│ Secret File Size (32 bits)                         │
├─────────────────────────────────────────────────────┤
│ Secret File Data                                    │
├─────────────────────────────────────────────────────┤
│ Remaining Image Data                                │
└─────────────────────────────────────────────────────┘
```

### ⚙️ Process Flow

```mermaid
graph TD
    A[Input Files] --> B{Operation Type}
    B -->|Encode| C[Validate Capacity]
    B -->|Decode| D[Open Stego Image]
    C --> E[Copy BMP Header]
    E --> F[Encode Magic String]
    F --> G[Encode Extension Size]
    G --> H[Encode Extension]
    H --> I[Encode File Size]
    I --> J[Encode File Data]
    J --> K[Copy Remaining Data]
    D --> L[Skip Header]
    L --> M[Decode Magic String]
    M --> N[Decode Extension Size]
    N --> O[Decode Extension]
    O --> P[Decode File Size]
    P --> Q[Decode File Data]
    K --> R[Complete ✅]
    Q --> R
```

---

## 📁 Project Architecture

```
📦 SteganoVault
├── 🎯 test_encode.c     # Main application entry
├── 🔐 encode.c          # Encoding engine
├── 🔐 encode.h          # Encoding definitions
├── 🔓 decode.c          # Decoding engine  
├── 🔓 decode.h          # Decoding definitions
├── 🏗️ types.h           # Type definitions
├── 🔧 common.h          # Shared constants
├── ⚙️ makefile          # Build configuration
├── 🖼️ beautiful.bmp     # Sample image
├── 📄 secret.txt        # Sample secret file
├── 🔐 stego.bmp         # Generated stego image
├── 📄 output.txt        # Decoded output
└── 📖 README.md         # This documentation
```

---

## 🎯 Technical Specifications

<div align="center">

### 🔧 Core Components

| Component | Function | Technology |
|-----------|----------|------------|
| **LSB Engine** | Bit manipulation | C Bitwise Operations |
| **BMP Parser** | Image processing | Binary File I/O |
| **Magic Validator** | Data integrity | String comparison |
| **Capacity Checker** | Size validation | Mathematical calculation |

### 📊 Performance Metrics

![Encoding Speed](https://img.shields.io/badge/Encoding-⚡%20Fast-success?style=flat-square)
![Memory Usage](https://img.shields.io/badge/Memory-🪶%20Light-blue?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy-💯%20Perfect-brightgreen?style=flat-square)
![Stealth](https://img.shields.io/badge/Stealth-👻%20Invisible-purple?style=flat-square)

</div>

---

## 🔬 Advanced Features

### 🎭 Stealth Mode
- **Zero Visual Impact** - Images look identical
- **Statistical Resistance** - Passes basic steganalysis
- **Format Preservation** - Maintains BMP integrity

### 🛡️ Security Layers
- **Magic String Validation** - Prevents false positives
- **Size Verification** - Ensures data completeness
- **Error Recovery** - Graceful failure handling

### ⚡ Performance Optimizations
- **Efficient I/O** - Minimized file operations
- **Memory Management** - Optimal buffer usage
- **Fast Algorithms** - O(n) complexity encoding/decoding

---

## 🧪 Testing & Examples

### 📝 Sample Workflow

```bash
# 1. Prepare your files
echo "Top Secret Message!" > secret.txt

# 2. Hide the message
./a.out -e beautiful.bmp secret.txt hidden.bmp
# ✅ Encoding is Completed

# 3. Extract the message
./a.out -d hidden.bmp recovered
# ✅ Decoding is Completed

# 4. Verify integrity
diff secret.txt recovered.txt
# (No output = perfect match! 🎉)
```

### 🎯 Supported File Types

| Type | Extension | Max Size | Status |
|------|-----------|----------|--------|
| **Text** | `.txt` | Variable | ✅ Supported |
| **C Source** | `.c` | Variable | ✅ Supported |
| **Shell Script** | `.sh` | Variable | ✅ Supported |
| **Images** | `.bmp` | Host only | ✅ Required |

---

## 🔧 Build System

### 🏗️ Makefile Targets

```bash
# Build everything
make

# Clean build artifacts  
make clean

# Manual compilation
gcc -o steganography *.c
```

### 📋 Dependencies

```c
// Core Libraries
#include <stdio.h>      // File I/O operations
#include <string.h>     // String manipulation
#include <unistd.h>     // Unix standard definitions

// Custom Headers
#include "encode.h"     // Encoding functions
#include "decode.h"     // Decoding functions
#include "types.h"      // Type definitions
#include "common.h"     // Shared constants
```

---

## 🚀 Future Roadmap

<div align="center">

### 🎯 Planned Features

| Feature | Priority | Status |
|---------|----------|--------|
| 🖼️ **PNG Support** | High | 🔄 In Progress |
| 🔐 **AES Encryption** | High | 📋 Planned |
| 🎨 **GUI Interface** | Medium | 💭 Concept |
| 📱 **Mobile App** | Low | 🤔 Research |
| 🌐 **Web Interface** | Medium | 📝 Design |
| 🔍 **Steganalysis Tools** | High | 🔬 Research |

</div>

---

## 🤝 Contributing

<div align="center">

[![Contributors Welcome](https://img.shields.io/badge/Contributors-Welcome-brightgreen?style=for-the-badge&logo=github)](CONTRIBUTING.md)
[![Pull Requests](https://img.shields.io/badge/PRs-Welcome-blue?style=for-the-badge&logo=git)](pulls)

</div>

### 🛠️ Development Setup

```bash
# Fork the repository
git fork <repo-url>

# Create feature branch
git checkout -b feature/amazing-feature

# Make your changes
# ... code, code, code ...

# Commit with conventional commits
git commit -m "feat: add amazing new feature"

# Push and create PR
git push origin feature/amazing-feature
```

### 📋 Contribution Guidelines

- 🧪 **Add tests** for new features
- 📖 **Update documentation** 
- 🎨 **Follow code style** conventions
- 🔍 **Run static analysis** tools
- ✅ **Ensure all tests pass**

---

## 📄 License & Legal

<div align="center">

[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Educational Use](https://img.shields.io/badge/Use-Educational-green?style=for-the-badge)](LICENSE)

**⚠️ IMPORTANT DISCLAIMER ⚠️**

This tool is for **educational purposes only**. Users are responsible for complying with local laws and regulations regarding data hiding and encryption.

</div>

---

## 🏆 Acknowledgments

<div align="center">

### 👨‍💻 Author
**Somanath Pattanashetti**  
*Steganography Enthusiast & Security Researcher*

### 🙏 Special Thanks
- 📚 **Academic Community** - For steganography research
- 🔬 **Security Researchers** - For LSB algorithm insights  
- 💻 **Open Source Community** - For inspiration and tools

---

### 🌟 Show Your Support

Give a ⭐️ if this project helped you learn steganography!

[![GitHub stars](https://img.shields.io/github/stars/yourusername/steganography?style=social)](https://github.com/yourusername/steganography)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/steganography?style=social)](https://github.com/yourusername/steganography)

---

**Made with 🔐 and C | Hide in Plain Sight**

</div>