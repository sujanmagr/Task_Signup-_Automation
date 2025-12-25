# Automated Registration Flow  
### Selenium WebDriver + PyTest | Page Object Model (POM)

---

## 📌 Project Overview

This project automates the **end-to-end multi-step user registration workflow** for the **Authorized Partner** web application using **Selenium WebDriver**, **PyTest**, and the **Page Object Model (POM)** design pattern.

The automation validates the complete registration journey, including **user setup**, **OTP verification**, **profile details**, **experience submission**, and **final document verification**, ensuring a stable and scalable test framework.

---

## 🎯 Objectives

- Automate the full registration process with minimal manual effort  
- Validate multi-page navigation and form submissions  
- Handle OTP-based verification dynamically  
- Generate realistic and randomized test data  
- Follow industry-standard automation architecture  

---

## 🛠 Technology Stack

- **Language:** Python 3  
- **Automation:** Selenium WebDriver  
- **Test Framework:** PyTest  
- **Driver Management:** webdriver-manager  
- **Design Pattern:** Page Object Model (POM)  
- **Email OTP Service:** Guerrilla Mail API  

---

## 📂 Project Structure
project-root/
│
├── pom/
│ └── page/
│ ├── setup_page.py
│ ├── detail_page.py
│ ├── experience_page.py
│ └── verification_page.py
│
├── data/
│ └── data_generator.py
│
├── tests/
│ └── test_registration.py
│
├── requirements.txt
└── README.md


---

## ⚙️ Key Features

- Automated ChromeDriver setup using `webdriver-manager`
- OTP retrieval from Guerrilla Mail inbox
- Dynamic test data generation for realistic execution
- Modular and reusable POM-based architecture
- End-to-end registration flow validation

---

## 🧪 Test Flow

1. **Browser Launch**
   - Opens Google Chrome
   - Navigates to the registration URL

2. **Setup Page**
   - Enters first name, last name, email, phone number, and password
   - Submits the registration form

3. **OTP Verification**
   - Waits for OTP delivery
   - Fetches OTP from Guerrilla Mail
   - Submits OTP for verification

4. **Detail Page**
   - Fills personal and professional information

5. **Experience Page**
   - Enters experience-related details

6. **Verification Page**
   - Uploads required documents
   - Completes the registration process

---

## 📧 OTP Handling

- Uses **Guerrilla Mail** temporary email service
- OTP is fetched automatically using:
  ```python
  get_otp_from_guerrillamail("email_prefix")
