# Farely Documentation
**Last Updated:** 2025-08-18  

**Maintainer:** Billy  

---

## Introduction
This document outlines the functional and technical requirements for the **Farely** mobile application.  
This app is developed to provide commuters in **General Santos City** with a fair and reliable tricycle booking system.  

Key features:
- Book a tricycle in advance or find one nearby via real-time vicinity scan
- On-the-spot rides are supported
- Navigation features to help passengers travel conveniently across the city

---

## Scope
This document covers the features, technical requirements, and acceptance criteria of the mobile application.  

- Reference for developers, testers, and stakeholders  
- Ensures fair pricing, efficient booking, and reliable navigation  
- Limited to tricycle transportation within General Santos City  
- Goal: Improve commuting accessibility for all users  

---

## Functional and Technical Requirements (Layer One)

### 1. Choose Between Logging In or Registering
**User Story:**  
As a user, I want to select between logging in or registering, so that I can proceed according to my account status.  

**Technical Requirements:**
- Display two buttons: **Log In** and **Sign Up**
- Tapping **Log In** → navigate to Login screen
- Tapping **Sign Up** → navigate to Registration screen  

**Acceptance Criteria:**
- On app launch, display **Log In** and **Sign Up** buttons  
- Tap **Log In** → redirect to Login screen  
- Tap **Sign Up** → redirect to Registration screen  

---

### 2. Register as a New User
**User Story:**  
As a user, I want to create my account using email/password or social login, so that I can access the app.  

**Technical Requirements:**
- Input fields: Email, Password, Confirm Password  
- Checkbox for Terms & Conditions / Privacy Policy  
- Register button  
- Option to register via **Google** or **Facebook**  

**Acceptance Criteria:**
- Valid details → register successfully  
- Mismatched passwords → error message  
- Register via Google/Facebook → proceed with provider  
- After successful registration → direct to Email Verification  

---

### 3. Email Verification
**User Story:**  
As a user, I want to verify my email, so that I can securely activate my account.  

**Technical Requirements:**
- Input field for 6-digit verification code  
- Display registered email address  
- “Resend Code” link  
- Continue button  

**Acceptance Criteria:**
- Valid code → redirect to OTP step  
- Invalid code → show error message  
- Resend Code → send new code to email  

---

### 4. Complete Authentication with OTP
**User Story:**  
As a user, I want to enter the OTP sent to my phone/email, so that I can complete authentication securely.  

**Technical Requirements:**
- Input fields for OTP digits  
- Resend OTP option  
- Continue button  
- OTP expiration (e.g., 5 minutes)  

**Acceptance Criteria:**
- Correct OTP → proceed to dashboard  
- Incorrect OTP → error message  
- Expired OTP → prompt to request new OTP  

---

### 5. Login
**User Story:**  
As a user, I want to log in with email/password, so that I can securely access my account.  

**Technical Requirements:**
- Input fields: Email, Password  
- "Remember Me" checkbox  
- "Forgot Password" link  
- Log In button  
- Sign Up link for new users  
- Social login integration (Google, Facebook, etc.)  

**Acceptance Criteria:**
- Valid credentials → login success, redirect to home screen  
- Invalid credentials → error message  
- Tap Forgot Password → redirect to password recovery  
- Social login option → authenticate via provider  

---

### 6. Forgot Password
**User Story:**  
As a user, I want to recover my account by entering my registered email or mobile number, so that I can reset my password securely.  

**Technical Requirements:**
- Input field for the registered email address or mobile number  
- **Send Code** button to initiate password recovery  
- If email is entered:  
  - Send a verification code to the registered email  
  - Provide an input field for entering the verification code  
  - Include a **Resend Code** option  
- If mobile number is entered:  
  - Send an OTP to the registered mobile number  
  - Provide an input field for entering the OTP  
  - Include a **Resend OTP** option  
- Upon successful verification, automatically authenticate the user and redirect them to the dashboard  

**Acceptance Criteria:**
- Given a valid email → user receives a verification code and can enter it  
- Given a valid mobile number → user receives an OTP and can enter it  
- If the entered code/OTP is valid → authenticate the user and redirect to the dashboard  
- If the entered code/OTP is invalid or expired → display an error message  
- Once authenticated → user has full access to their account without needing to reset their password  

---
