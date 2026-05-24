# SMS Gateway – Africa’s Talking Integration

A simple and secure SMS gateway built with the Africa’s Talking API for sending and managing SMS notifications programmatically in Python applications.

This project demonstrates how to integrate SMS services into backend systems for automation, alerts, OTP delivery, and communication workflows.

---

## GitHub Repository Description

SMS gateway integration using Africa’s Talking API for sending and managing SMS notifications programmatically in Python applications.

---

## Features

- Send SMS messages using Africa’s Talking API.
- Simple and lightweight Python integration.
- Environment-based configuration for security.
- Easy to extend for Django, Flask, or REST APIs.
- Suitable for automation and notification systems.
- Supports both single and bulk messaging workflows.

---

## Tech Stack

- Python.
- Africa’s Talking API.
- REST-based SMS delivery.
- Environment variables with `.env`.
- `python-dotenv` for configuration management.

Using `.env` files for configuration is a common way to keep secrets out of source code, and Africa’s Talking supports API-based authentication through a username and API key [web:6][web:52].

---

## Project Structure

```text
project-root/
├── app.py
├── sms_service.py
├── .env
├── requirements.txt
└── README.md
```

You can also extend this structure into Django or Flask later if you want to expose the SMS service through an API.

---

## Prerequisites

Before you begin, make sure you have:

- Python installed.
- An Africa’s Talking account.
- A valid API key.
- A sender ID, if required by your account or region.
- Access to the Africa’s Talking sandbox or live environment [web:45][web:46][web:52].

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Briankiboi/SMS-Gateway-Africastalking-.git
cd SMS-Gateway-Africastalking-
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If you are adding environment file support, install `python-dotenv` as well [web:6][web:47].

---

## Configuration

Create a `.env` file in the root directory:

```env
USERNAME=your_africastalking_username
API_KEY=your_africastalking_api_key
SENDER_ID=your_sender_id
```

Africa’s Talking authentication uses a username and API key, and environment variables help keep those values secure [web:52][web:6].

---

## Usage

### Basic SMS sending example

```python
import os
from dotenv import load_dotenv
from africastalking import SMS

load_dotenv()

USERNAME = os.getenv("USERNAME")
API_KEY = os.getenv("API_KEY")

sms = SMS(USERNAME, API_KEY)

def send_sms(phone_number, message):
    try:
        response = sms.send(message, [phone_number])
        return response
    except Exception as e:
        print(f"Error sending SMS: {e}")
        return None
```

### Example call

```python
send_sms(
    "+254700000000",
    "Hello! This is a test message from SMS Gateway 🚀"
)
```

### Bulk SMS example

```python
def send_bulk_sms(phone_numbers, message):
    try:
        response = sms.send(message, phone_numbers)
        return response
    except Exception as e:
        print(f"Error sending bulk SMS: {e}")
        return None
```

Africa’s Talking also supports bulk SMS workflows, which makes this project easy to expand for real notification systems [web:53].

---

## Use Cases

- OTP verification systems.
- Order confirmations.
- Appointment reminders.
- System alerts and notifications.
- Marketing messages.
- Bulk communication campaigns.

---

## Security Best Practices

- Never hardcode API keys.
- Always use `.env` files.
- Do not expose credentials in GitHub.
- Add `.env` to `.gitignore`.
- Rotate API keys if leaked.

Keeping credentials in environment variables is a standard security practice, especially for API-based integrations [web:6][web:50].

---

## Testing

Use Africa’s Talking sandbox or simulator for testing before switching to production [web:46].

Testing tips:
- Use approved test numbers.
- Check API response logs.
- Verify delivery status in the dashboard.
- Confirm your credentials are correct.

---

## Example Error Handling

```python
def send_sms(phone_number, message):
    try:
        response = sms.send(message, [phone_number])
        print("SMS sent successfully")
        return response
    except Exception as e:
        print(f"Error sending SMS: {e}")
        return None
```

Strong error handling helps make SMS delivery more reliable and easier to debug.

---

## Future Improvements

- Add a Django REST API wrapper.
- Add Celery for background sending.
- Add delivery report tracking.
- Add bulk SMS dashboard support.
- Add retry handling for failed messages.
- Add contact management and templates.

---

## Author

Built as a lightweight SMS integration system using Africa’s Talking API for backend automation and notification workflows.

---

## License

MIT License
