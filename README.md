# Contact Manager

A robust C++ contact management system with persistent storage, phone validation, and search functionality.

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Singleton](https://img.shields.io/badge/Pattern-Singleton-purple.svg)
![Data Persistence](https://img.shields.io/badge/Storage-Binary-green.svg)

---

## Features

- **Contact Management** - Add, view, and search contacts efficiently
- **Phone Validation** - Regex-based phone number validation
- **Persistent Storage** - Binary file storage with automatic loading
- **Singleton Pattern** - Single manager instance across the application
- **Exception Handling** - Comprehensive error management
- **Data Validation** - Input validation and sanitization

---

## How to Run

```bash
g++ -o contact_manager contact_manager.cpp
./contact_manager
```

---

## Contact Information

Each contact stores:
- **Phone Number** - Validated with regex pattern
- **Name** - Required field
- **Address** - Optional location information
- **Description** - Optional additional details

---

## Menu Options

| Option | Description | Function |
|--------|-------------|----------|
| **1** | Add Contact | Create new contact with validation |
| **2** | Show All | Display all stored contacts |
| **3** | Search Contact | Find contact by phone number |
| **4** | Exit | Save and close application |

---

## Phone Number Validation

Accepts formats:
- `+1234567890` (with country code)
- `1234567890` (10-15 digits)
- International format supported

---

## Data Storage

- **File**: `contacts.dat` (binary format)
- **Automatic Loading**: Contacts loaded on startup
- **Auto-save**: Changes saved immediately after add operations
- **RAII Design**: Proper resource management

---

## Class Structure

### Contact Class
- Stores contact data (phone, name, address, description)
- Getter methods for data access
- Display functionality

### ContactManager Class
- **Singleton Pattern**: Single global instance
- **CRUD Operations**: Create, Read contacts
- **File I/O**: Binary storage with error handling
- **Validation**: Phone number regex validation

---

## Technical Highlights

- **Modern C++**: Uses smart pointers and move semantics
- **Regex Validation**: Phone number pattern matching
- **Exception Safety**: Comprehensive error handling
- **Memory Management**: Automatic resource cleanup
- **Clean Architecture**: Separation of concerns

---

## Sample Usage

```
******Contact Manager******
1. Add Contact
2. Show All Contacts
3. Search Contact
4. Exit
Choose option: 1

Enter your Phone no.:
+1234567890
Enter Name:John Doe
Enter your address: 123 Main St
Enter the Description: Friend

Contact added successfully!
```

---

## Build Requirements

- C++ compiler with C++11 or higher
- Standard library with regex support
- File system access permissions

---

## File Structure

```
contact_manager.cpp    # Main application
contacts.dat          # Contact storage (created automatically)
```
