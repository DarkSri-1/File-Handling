<div align="center">

# 📁 Python File Handling CLI

**A lightweight interactive command-line utility for creating, reading, updating, and deleting files in your working directory using Python's `pathlib` and `os` modules.**

![Python](https://img.shields.io/badge/Python-3.6%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-2EA44F?style=for-the-badge&logo=gnubash&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library-000000?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## ✨ Features

| Option | Feature | Description |
| :--- | :--- | :--- |
| **`1`** | **🆕 Create File** | Lists existing files/folders, creates a new file if it does not already exist, and writes initial text content to it. |
| **`2`** | **📖 Read File** | Lists existing files/folders and prints the full contents of the selected file to the terminal. |
| **`3`** | **✏️ Update File** | Modify an existing file with three sub-options: rename the file (`1`), overwrite its contents (`2`), or append new text (`3`). |
| **`4`** | **🗑️ Delete File** | Lists existing files/folders and permanently deletes the selected file from disk. |

---

## 📁 Project Structure

```text
File handling main/
├── main.py             # Interactive CLI for file CRUD operations
├── requirements.txt    # Dependency notes (standard library only)
└── README.md           # Project documentation
```

---

## 🚀 Quick Start

### 1. Prerequisites
- **Python 3.6+** installed on your machine (uses `pathlib`, `os`, and f-strings).

### 2. Set Up a Virtual Environment (Optional)

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
No third-party packages are required, as the script relies solely on the Python standard library. You can still inspect `requirements.txt` or run:
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python main.py
```
Follow the numbered prompts (`1`–`4`) in your terminal to perform file operations:
1. **Create a file** — Enter a file name and the content to write.
2. **Read a file** — Enter the file path/name shown in the directory listing.
3. **Update a file** — Choose `1` to rename, `2` to overwrite, or `3` to append.
4. **Delete a file** — Enter the file path/name to remove it.

---

> [!NOTE]
> `main.py` lists files and folders recursively from the current working directory (`Path('')`) before each operation. Deleting or overwriting files modifies them directly on disk.
