# WhatsApp Automation using Python

## Overview

This project automates the process of sending WhatsApp messages using data from an Excel file. It leverages Python to read contact details and interact with WhatsApp Web for message delivery. The tool is designed to handle repetitive messaging tasks efficiently.

---

## Features

* Read contact details from an Excel file
* Send messages to multiple recipients automatically
* Support for personalized messages
* Configurable delay between messages
* Basic error handling for robustness

---

## Technology Stack

* Python
* Pandas
* OpenPyXL
* PyWhatKit or Selenium
* WhatsApp Web

---

## Project Structure

```
whatsapp-automation/
│
├── WhatsApp Automation.py
├── contacts.xlsx
├── requirements.txt
└── README.md
```

---

## Input File Format

The Excel file should follow this structure:

| Name | Phone Number |
| ---- | ------------ | 
| Jane | 91XXXXXXXXXX |

Use the provided `contacts.xlsx` file as a reference.
---



## How It Works

The script reads contact data from the Excel file using Pandas, opens WhatsApp Web in a browser session, and sends messages sequentially to each contact. A delay is introduced between messages to reduce the likelihood of triggering automated activity detection.

---

## Important Notes

* This project uses WhatsApp Web automation and is not an official messaging solution.
* Excessive or rapid messaging may result in temporary or permanent restrictions on your account.
* Use responsibly and avoid sending unsolicited messages.

---

## Use Cases

* Customer communication and updates
* Lead follow-ups
* Event notifications
* Internal team coordination

---

## Future Enhancements

* Graphical user interface
* Message scheduling functionality
* Support for media attachments
* Logging and reporting features

---

---

## Author

Parikshit Sharma
BTech Student | Developer |
