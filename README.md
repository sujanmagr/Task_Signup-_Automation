Automated Registration Flow – Selenium + PyTest
📌 Project Overview

This project automates the multi-step user registration process for the Authorized Partner web application using Selenium WebDriver, PyTest, and the Page Object Model (POM) design pattern.

The automation covers:

User setup and registration

OTP verification using Guerrilla Mail

Detail, experience, and verification steps

Dynamic test data generation

🛠 Tech Stack

Python 3

Selenium WebDriver

PyTest

webdriver-manager

Page Object Model (POM)

Guerrilla Mail API (for OTP handling)

📂 Project Structure
project-root/
│
├── pom/
│   └── page/
│       ├── setup_page.py
│       ├── detail_page.py
│       ├── experience_page.py
│       └── verification_page.py
│
├── data/
│   └── data_generator.py
│
├── tests/
│   └── test_registration.py
│
├── requirements.txt
└── README.md

⚙️ Features

Automated ChromeDriver setup using webdriver-manager

OTP retrieval from Guerrilla Mail inbox

Randomized test data generation for realistic testing

Modular and reusable POM-based architecture

End-to-end registration workflow validation

🧪 Test Flow

The automation script performs the following steps:

Launch Browser

Opens Chrome

Navigates to the registration URL

Setup Page

Fills first name, last name, email, phone, and password

Submits the form

OTP Verification

Waits for OTP delivery

Fetches OTP from Guerrilla Mail

Enters OTP and submits

Detail Page

Fills full name, role, email, website, and address

Experience Page

Enters experience-related information

Verification Page

Uploads documents

Completes registration

📧 OTP Handling

Uses Guerrilla Mail temporary email service

OTP is fetched automatically using:

get_otp_from_guerrillamail("email_prefix")


Ensures minimal manual intervention during testing

▶️ How to Run the Test
1️⃣ Install Dependencies
pip install -r requirements.txt

2️⃣ Run Test with PyTest
pytest tests/test_registration.py

📌 Prerequisites

Python installed and added to PATH

Google Chrome browser

Internet connection (for Guerrilla Mail & ChromeDriver)

⚠️ Notes

File upload path in the verification step must exist on your local system

OTP email prefix must match the Guerrilla Mail inbox

Hard waits (time.sleep) are used; explicit waits are recommended for scalability

🚀 Future Improvements

Replace static waits with WebDriverWait

Add logging and reporting (Allure / HTML reports)

Cross-browser testing

CI/CD integration (GitHub Actions)