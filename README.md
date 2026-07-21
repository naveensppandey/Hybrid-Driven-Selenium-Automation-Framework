# Hybrid Selenium Automation Framework

## 📌 Project Overview

This project is a **Hybrid Selenium Automation Framework** developed using **Java**, **Selenium WebDriver**, **TestNG**, and the **Page Object Model (POM)** design pattern.

The framework combines multiple automation testing techniques including:

- Page Object Model (POM)
- Data-Driven Testing using Excel
- Configuration Management using Properties File
- Browser Factory Design
- Screenshot Capture on Test Failure
- TestNG Lifecycle Management
- Cross Browser Testing

The framework is modular, reusable, maintainable, and suitable for scalable automation projects.

---

# 🚀 Technologies Used

- Java
- Selenium WebDriver
- TestNG
- Apache POI
- Maven
- Page Object Model (POM)
- PageFactory
- Properties File
- Apache Commons IO

---

# 📂 Project Structure

```
Hybrid-Selenium-Automation-Framework
│
├── Configuration
│      └── config.properties
│
├── TestData
│      └── TestData.xlsx
│
├── ScreenShots
│
├── src/test/java
│
│   ├── com.Framework.Pages
│   │      ├── BaseClass.java
│   │      └── LoginPage.java
│   │
│   ├── com.Framework.TestCase
│   │      └── LoginEasyCalculation.java
│   │
│   └── utility
│          ├── BrowserFactory.java
│          ├── ConfigDataProvider.java
│          ├── ExcelDataReader.java
│          └── Helper.java
│
├── pom.xml
├── testng.xml
└── README.md
```

---

# 🏗 Framework Architecture

```
                  TestNG
                     │
                     ▼
               BaseClass
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
BrowserFactory  ConfigReader   ExcelReader
      │              │              │
      └──────────────┼──────────────┘
                     ▼
                 LoginPage
                     │
                     ▼
             Test Case Execution
                     │
                     ▼
           Screenshot on Failure
```

---

# ✨ Framework Features

- Hybrid Automation Framework
- Page Object Model (POM)
- PageFactory Implementation
- Excel Data-Driven Testing
- Configuration File Support
- Cross Browser Testing
- Browser Factory Design Pattern
- Screenshot Capture on Failure
- Reusable Utility Classes
- TestNG Annotations
- Maven Project Structure

---

# 📚 Framework Components

## BaseClass

Responsible for

- Framework Initialization
- Loading Configuration
- Loading Excel Data
- Browser Launch
- Browser Closure
- Screenshot Capture

---

## BrowserFactory

Responsible for

- Chrome Browser
- Firefox Browser
- Edge Browser
- Browser Maximization
- URL Navigation

---

## ConfigDataProvider

Reads data from

```
config.properties
```

Used for

- Browser Name
- Application URL

---

## ExcelDataReader

Reads test data from

```
TestData.xlsx
```

Supports

- String Data
- Numeric Data

---

## LoginPage

Implements

- Page Object Model
- PageFactory
- Login Functionality

---

## Helper

Provides

- Screenshot Capture
- Date-Time Utility
- Screenshot Naming

---

# 📋 Test Scenario

### Verify Login Functionality

### Test Steps

1. Launch Browser
2. Read Browser from Properties File
3. Read URL from Properties File
4. Read Username from Excel
5. Read Password from Excel
6. Login to Application
7. Capture Screenshot on Failure
8. Close Browser

---

# 📄 Configuration File

Example

```properties
Browser=Chrome
AppUrl=https://www.login.hiox.com/login?referer=easycalculation.com
```

---

# 📊 Excel Test Data

Example

| Username | Password |
|-----------|----------|
| user@example.com | password123 |

---

# 📸 Screenshot Feature

Screenshots are automatically captured whenever a test fails.

```
ScreenShots/

EasyCalculation_MM_dd_yyyy_HH_mm_ss.png
```

---

# ▶️ How to Run

## Clone Repository

```bash
git clone https://github.com/your-username/Hybrid-Selenium-Automation-Framework.git
```

---

## Import Project

Import as a Maven Project in Eclipse or IntelliJ IDEA.

---

## Install Dependencies

```bash
mvn clean install
```

---

## Execute Test

Run

```
LoginEasyCalculation.java
```

or

```
testng.xml
```

---

# 📈 Browser Support

| Browser | Supported |
|----------|-----------|
| Chrome | ✅ |
| Firefox | ✅ |
| Edge | ✅ |

---

# 📁 Output

```
ScreenShots/
```

Example

```
EasyCalculation_07_21_2026_15_40_12.png
```

---

# 💡 Design Patterns Used

- Page Object Model (POM)
- Factory Design Pattern
- Utility Pattern
- Data-Driven Testing

---

# 🔧 Future Enhancements

- Allure Reports
- Extent Reports
- Log4j Logging
- Jenkins CI/CD Integration
- GitHub Actions
- Docker Support
- Selenium Grid
- Parallel Execution
- Retry Analyzer
- DataProvider Support
- Cucumber BDD Integration

---

# 👨‍💻 Author

**Naveen Pandey**

Automation Test Engineer

### Skills

- Java
- Selenium WebDriver
- TestNG
- Apache POI
- Maven
- Automation Testing
- Page Object Model (POM)
- Hybrid Framework Development

---
