# 🧪 Form Validation Testing (Registration Page)

## 📌 Project Overview  
This project demonstrates **manual testing of a Registration Page**.  
The goal was to validate **mandatory fields, email format, password strength, and error messages** to ensure user data is captured correctly and securely.  

---

## 🎯 Objectives  
- Verify all **mandatory fields** are validated.  
- Validate **email format and uniqueness**.  
- Ensure **password strength rules** (min length, uppercase, special characters).  
- Check **field-level error messages**.  
- Perform **cross-browser testing** (Chrome, Edge, Firefox).  

---

## 🔍 Scope of Testing  
- **Functional Testing** – Validate registration flow.  
- **UI Testing** – Check input fields, labels, alignment.  
- **Negative Testing** – Enter invalid inputs to trigger validation.  
- **Cross-Browser Testing** – Run tests on Chrome, Edge, Firefox.  

---

## 📝 Test Scenarios  

| **ID** | **Scenario** | **Steps** | **Expected Result** |
|--------|--------------|-----------|----------------------|
| TC01 | Register with valid details | Enter valid name, email, strong password, click Register | User should be registered successfully |
| TC02 | Mandatory field validation | Keep required fields empty & submit | Show “This field is required” error |
| TC03 | Invalid email format | Enter email without '@' or domain | Show error “Enter a valid email address” |
| TC04 | Weak password check | Enter short password (e.g., 12345) | Show error “Password must be at least 8 characters” |
| TC05 | Password strength validation | Enter password without uppercase/special char | Show error “Password must include uppercase & special character” |
| TC06 | Confirm password mismatch | Enter different values in password & confirm password | Show error “Passwords do not match” |
| TC07 | Cross-browser validation | Test registration form on Chrome, Edge, Firefox | Functionality & UI should be consistent |

---

## 🐞 Bug Tracking  
- Defects were logged and tracked using **Jira** (demo project).  
- Example bug: *Password field allows less than 8 characters without validation*.  

---

## ⚙️ Tools Used  
- **Jira / Excel** → Test case & bug tracking  
- **Browsers** → Chrome, Edge, Firefox  
- **Demo App** → [Registration Form Demo](https://demoqa.com/automation-practice-form)  

---

## 📂 Repository Structure  

