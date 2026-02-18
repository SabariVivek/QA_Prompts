# TEST CASE GENERATION PROCEDURE - Master Workflow
**One Single File to Generate Complete Test Scripts**

---

## ⚡ FRAMEWORK OVERVIEW (What You're Working With)

### Technology Stack
```
Framework: Serenity BDD 4.1.0
BDD Language: Cucumber/Gherkin
Build Tool: Maven
Java Version: 11
Test Pattern: Page Object Model (POM)
Database: Supports multiple databases
Reporting: HTML reports with screenshots
Parallel Execution: Yes (Maven Failsafe)
```

### Project Structure
```
credcoRegression/
├── src/test/resources/
│   ├── features/                    ← Gherkin feature files (.feature)
│   │   └── credcoModernization/
│   │       ├── loginFeature/
│   │       ├── order/
│   │       ├── myInfo/
│   │       └── [feature_area]/
│   ├── data/                        ← Test data (CSV, JSON, etc.)
│   └── environments/                ← Environment configurations
│       ├── qa/
│       ├── uat/
│       └── prod/
│
└── src/test/java/
    ├── dealerPortal/                ← Page Objects & Step Definitions
    │   ├── login/
    │   │   ├── LoginPage.java       ← UI Elements
    │   │   ├── LoginDefinitions.java ← Step implementations
    │   │   └── LoginSteps.java      ← Reusable steps
    │   ├── order/
    │   ├── myinfo/
    │   └── [feature_area]/
    │
    ├── credcoRegression/
    │   ├── com/
    │   │   ├── entities/            ← Data models (User, Order, etc.)
    │   │   └── pages_with_steps_definitions/
    │   └── ...
    │
    └── utils/                        ← Reusable utilities
        ├── UserManager.java         ← Manage test users
        ├── DataLoader.java          ← Load test data
        ├── EnvironmentUtils.java    ← Get config values
        ├── DBQueries.java           ← Database operations
        └── UtilityFunctions.java
```

### Key Framework Features
```
✅ Reflection-Based Steps    → Can execute steps generically without specific implementation
✅ User Management           → UserManager handles different user roles (admin, user, dealer)
✅ Environment Config        → Different properties for QA, UAT, PROD
✅ Data Loader               → Load test data from CSV/JSON files
✅ Database Integration      → Execute queries and validate database state
✅ Multi-Tab/Window Support  → Handle new browser windows/tabs
✅ Screenshots & Videos      → Automatic capture on failure
✅ HTML Reports              → Beautiful, detailed test reports
✅ Parallel Execution        → Run multiple tests simultaneously
✅ Tag-Based Filtering       → Run tests by tags (@ModSmoke, @ModRegression, @ModProd)
```

---

## 📌 QUICK START - 3 Steps to Generate a Test Case

```
STEP 1: Provide Requirement
        ↓
STEP 2: I Search & Confirm
        ↓
STEP 3: Complete Test Case Generated
```

**That's it! Below is the full procedure.**

---

## 📋 FRAMEWORK CONVENTIONS & PATTERNS

### Naming Conventions
```
Feature Files:
  Format: feature_description.feature
  Example: user_login.feature, order_creation.feature
  Location: src/test/resources/features/credcoModernization/[area]/

Page Objects:
  Format: [FeatureName]Page.java
  Example: LoginPage.java, OrderPage.java
  Location: src/test/java/dealerPortal/[area]/

Step Definitions:
  Format: [FeatureName]Definitions.java
  Example: LoginDefinitions.java, OrderDefinitions.java
  Location: src/test/java/dealerPortal/[area]/

Utilities:
  Format: [FunctionName]Utils.java or [Name]Manager.java
  Example: UserManager.java, DataLoader.java
  Location: src/test/java/utils/
```

### Tags for Test Categorization
```
@ModSmoke          → Smoke test suite (quick tests)
@ModRegression     → Full regression suite
@ModProd           → Approved for PROD environment
@CSIA-XXXXX        → Link to JIRA ticket
@YourName          → Personal/ownership tag
```

### Test Data Sources (What to Reuse)
```
UserManager:
  Use: User login credentials
  How: User user = UserManager.initializeUserByType("user");
  Available Types: user, admin, dealer, enduser, etc.

DataLoader:
  Use: Structured test data from CSV/JSON files
  How: String data = DataLoader.loadTestData("key");
  Location: src/test/resources/data/

EnvironmentUtils:
  Use: Environment-specific configuration values
  How: String url = EnvironmentUtils.getEnvironmentDependentValue("baseUrl");
  Location: src/test/resources/environments/[env]/environment.properties
```

---

## 💻 PRACTICAL CODE EXAMPLES

### EXAMPLE 1: Complete Feature File
```gherkin
Feature: User Login
  As an end user
  I want to log in to the Credco portal
  So that I can access my applications

  @CSIA-45067 @ModSmoke @ModRegression @ModProd
  Scenario: User successfully logs in with valid credentials
    Given The Credco login page is opened
    When I enter my 'user' User name
    And I enter my 'user' password
    And I click on the 'Login' button
    Then The 'Credco Mod' page is loaded

  @CSIA-45068 @ModRegression
  Scenario: User sees error message for invalid credentials
    Given The Credco login page is opened
    When I enter my 'invalidUser' User name
    And I enter my 'invalidPassword' password
    And I click on the 'Login' button
    Then User sees message that contains 'Your login attempt was not successful.'
```

**File Location**: `src/test/resources/features/credcoModernization/loginFeature/credco_login.feature`

---

### EXAMPLE 2: Page Object (UI Elements)
```java
package dealerPortal.login;

import core.utils.reflection.annotations.*;
import csm_pfm.com.stepdefinitions.core.BasePage;
import org.openqa.selenium.WebDriver;
import java.util.concurrent.TimeUnit;

@PageName("ModCredcoLogin")  // ← Must match feature file reference
public class LoginPage extends BasePage {

    // Text Input Fields
    @TextField(USER_NAME)
    String userNameField = "//input[contains(@id,'phB_Username')] | " +
                          "//input[contains(@id,'phB_UserLogin_Username')]";

    @TextField(PASSWORD)
    String passwordField = "//input[contains(@id,'phB_Password')] | " +
                          "//input[contains(@id,'phB_UserLogin_Password')]";

    // Buttons
    @ButtonLink(LOGIN_BUTTON)
    String loginBtn = "//input[contains(@id,'phB_LoginButton')] | " +
                     "//input[contains(@id,'phB_UserLogin_LoginButton')]";

    // Links
    @ButtonLink(PRIVACY_POLICY_LINK)
    String privacyLink = "//a[contains(text(),'Privacy')] | " +
                        "//a[@href='/privacy']";

    public LoginPage(WebDriver driver) {
        super(driver);
    }

    @Override
    public void verify() {
        // Verify page loaded correctly
        core.utils.driver.DriverUtils.waitForPageLoad(getDriver());
        $(userNameField, 15, TimeUnit.SECONDS);  // Wait for username field
    }

    public class Controls {
        public static final String USER_NAME = "User name";
        public static final String PASSWORD = "Password";
        public static final String LOGIN_BUTTON = "Login";
        public static final String PRIVACY_POLICY_LINK = "Privacy Policy";
        public static final String CURRENT_PAGE_NAME = "ModCredcoLogin";
    }
}
```

**File Location**: `src/test/java/dealerPortal/login/LoginPage.java`

**Key Points**:
- `@PageName` must match feature file reference
- Multiple XPath locators with `|` (OR operator)
- `@TextField` for input fields
- `@ButtonLink` for buttons and links
- `Controls` class with string constants

---

### EXAMPLE 3: Step Definitions (Implementation)
```java
package dealerPortal.login;

import io.cucumber.java.en.Given;
import io.cucumber.java.en.When;
import io.cucumber.java.en.Then;
import net.serenitybdd.annotations.Steps;
import core.utils.EnvironmentUtils;
import credcoRegression.com.entities.user.User;
import dealerPortal.user.UserManager;
import csm_pfm.com.stepdefinitions.core.BaseSteps;
import csm_pfm.com.stepdefinitions.core.ReflectionSteps;

public class LoginDefinitions {

    @Steps
    LoginPage loginPage;

    @Steps
    BaseSteps baseSteps;

    @Steps
    ReflectionSteps reflectionSteps;

    @Given("The Credco login page is opened")
    public void openLoginPage() {
        // Get environment-specific URL
        String baseUrl = EnvironmentUtils.getEnvironmentDependentValue("credcocomBaseUrl");
        baseSteps.navigateTo(baseUrl);
        loginPage.verify();
    }

    @When("I enter my {string} User name")
    public void enterUsername(String userType) throws Exception {
        // Load user from UserManager
        User user = UserManager.initializeUserByType(userType);
        
        // Use reflection to fill field by control name
        reflectionSteps.fillFieldByControlName(
            LoginPage.Controls.USER_NAME, 
            user.getUsername()
        );
    }

    @When("I enter my {string} password")
    public void enterPassword(String userType) throws Exception {
        User user = UserManager.initializeUserByType(userType);
        reflectionSteps.fillFieldByControlName(
            LoginPage.Controls.PASSWORD, 
            user.getPassword()
        );
    }

    @When("I click on the {string} button")
    public void clickButton(String buttonName) {
        reflectionSteps.clickElementByControlName(buttonName);
    }

    @Then("The {string} page is loaded")
    public void verifyPageLoaded(String pageName) {
        reflectionSteps.verifyOpenedPage(pageName);
    }

    @Then("User sees message that contains {string}")
    public void verifyMessage(String expectedMessage) {
        reflectionSteps.waitForTextOnPage(expectedMessage);
        assert reflectionSteps.isTextOnPageVisible(expectedMessage);
    }
}
```

**File Location**: `src/test/java/dealerPortal/login/LoginDefinitions.java`

**Key Points**:
- `@Given`, `@When`, `@Then` annotations for step types
- `@Steps` injection for reusable components
- Parameters in `{string}` format
- Reuse UserManager for user data
- Use ReflectionSteps for generic interactions

---

### EXAMPLE 4: Data-Driven Test (Multiple Scenarios)
```gherkin
Feature: Order Creation with Multiple Products

  @ModRegression
  Scenario Outline: Create order with different products
    Given The user 'user' is logged in
    When I click on the 'New Order' button
    And I select '<productType>' from product dropdown
    And I enter order amount '<amount>'
    And I click on the 'Create Order' button
    Then Order is created with product '<productType>'
    
    Examples:
      | productType  | amount  |
      | InstantMerge | 250000  |
      | PreQual      | 300000  |
      | HomeEquity   | 400000  |
```

---

### EXAMPLE 5: Environment Configuration
```properties
# File: src/test/resources/environments/qa/environment.properties

# Base URLs
credcocomBaseUrl=https://qa.credco.com
credcocomApiUrl=https://api-qa.credco.com

# External Links
envKey_privacy-policy=https://privacy.credco.com
envKey_support=https://support.credco.com
envKey_legal-notice=https://legal.credco.com

# Timeouts
webdriver.timeouts.implicitlywait=5000
webdriver.wait.for.timeout=20000

# Database
database.url=jdbc:mysql://qa-db:3306/credco
database.user=testuser
database.password=testpass

# Application Config
app.timeout.short=5000
app.timeout.long=20000
```

**File Location**: `src/test/resources/environments/qa/environment.properties`

---

## 🎯 WHAT TO PROVIDE (Your Input)

When you want me to generate a new test case, provide:

```
Business Requirement:
[What feature/functionality to test?]

Test Scenarios:
1. [Scenario 1 description]
2. [Scenario 2 description]
3. [Scenario 3 description]

Feature Area:
[login / order / admin / search / etc.]

Environment:
[QA / UAT / PROD]

Test Data:
[Any specific data needs?]

Similar Tests:
[Any known similar tests to reference?]
```

---

## 🔄 WHAT I WILL DO (My Process)

### PHASE 1: ANALYZE & SEARCH (2 min)
```
1. Understand your requirement
2. Identify feature area & scenarios
3. Search existing code:
   ✅ Search for existing feature files
   ✅ Search for existing page objects
   ✅ Search for existing step definitions
   ✅ Search for existing utilities
4. Document findings
```

**Search Commands I Use**:
```bash
# Feature files
find src/test/resources/features -name "*.feature" | grep -i [keyword]

# Page objects
find src/test/java -name "*Page.java" | grep -i [feature]

# Step definitions
grep -r "@Given\|@When\|@Then" src/test/java | grep -i [keyword]

# Utilities
grep -r "UserManager\|DataLoader" src/test/java
```

### PHASE 2: CONFIRM CODE (1 min)
```
✅ Found existing code?
   → Use it! (No need to create new)
   
❌ Code not found?
   → ASK FOR CONFIRMATION
   
⚠️ Partial match?
   → ASK: Extend existing or create new?
```

**Example Confirmation Request**:
```
❌ NOT FOUND: Page Object for Order Creation
Feature Area: Order Management
Component: OrderCreationPage.java

OPTIONS:
1. ☐ Create new OrderCreationPage.java
2. ☐ Extend existing OrderPage.java
3. ☐ Use alternative approach

YOUR CHOICE? → [I wait for your input]
```

### PHASE 3: GENERATE TEST CASE (5 min)
```
✅ CREATE: Feature File (Gherkin)
   Location: src/test/resources/features/[area]/
   Format: .feature file with Given-When-Then
   
✅ CREATE/REUSE: Page Object
   Location: src/test/java/dealerPortal/[area]/
   Format: Java with @PageName, @TextField, @ButtonLink
   
✅ CREATE/REUSE: Step Definitions
   Location: src/test/java/dealerPortal/[area]/
   Format: Java with @Given, @When, @Then
   
✅ SETUP: Test Data
   Source: UserManager, DataLoader, or EnvironmentUtils
   
✅ CONFIGURE: Environment
   Location: src/test/resources/environments/[env]/
   Format: Key-value properties
```

### PHASE 4: DELIVER (1 min)
```
✅ Show all files created
✅ Explain what each file does
✅ Provide execution command
✅ Explain how to validate
✅ Reference relevant documentation
```

---

## 📋 COMPLETE PROCEDURE - Step by Step

### STEP 1: YOU PROVIDE REQUIREMENT

**What I need from you**:
```
Feature: [Feature Name]
Requirement: [Clear business requirement]

Scenarios:
□ Scenario 1: [Description]
  - Given: [Precondition]
  - When: [Action]
  - Then: [Expected result]

□ Scenario 2: [Description]
  ...

Feature Area: [login/order/admin/search/myinfo/etc]
Environment: [qa/uat/prod]
Related Tests: [Any similar tests?]
```

**Example Input**:
```
Feature: User Registration
Requirement: New users should be able to register and receive confirmation

Scenarios:
□ Scenario 1: User successfully registers with valid email
  - Given: User is on registration page
  - When: User enters valid email, password, confirms password
  - Then: User receives confirmation email

Feature Area: authentication
Environment: QA
Related Tests: user_login.feature (uses similar page object)
```

---

### STEP 2: I SEARCH FOR EXISTING CODE

**What I search for**:

```
✅ SEARCH 1: Existing Feature File
   Command: find src/test/resources/features -name "*.feature"
   Look for: Similar scenarios already written
   
✅ SEARCH 2: Existing Page Object
   Command: find src/test/java -name "*Page.java"
   Look for: LoginPage, UserPage, etc.
   
✅ SEARCH 3: Existing Step Definitions
   Command: grep -r "@Given\|@When\|@Then" src/test/java
   Look for: "The user is logged in", "I click on button", etc.
   
✅ SEARCH 4: Existing Utilities
   Command: grep -r "UserManager\|DataLoader" src/test/java
   Look for: User management, data loading utilities
```

**What I report**:
```
SEARCH RESULTS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ FOUND: LoginPage.java (Reusable)
   Location: src/test/java/dealerPortal/login/LoginPage.java
   Can Use: Yes - has username, password fields
   
✅ FOUND: LoginSteps (Reusable)
   Location: src/test/java/dealerPortal/login/LoginSteps.java
   Can Use: "The user is logged in"
   
❌ NOT FOUND: RegistrationPage.java
   Decision: Need to create new
   
✅ FOUND: UserManager utility
   Location: src/test/java/dealerPortal/user/UserManager.java
   Can Use: For test user management

SUMMARY:
• Reusable: 60% of functionality
• Need to Create: 40% (RegistrationPage)
• Confirmation: Required for RegistrationPage creation
```

---

### STEP 3: I ASK FOR CONFIRMATION (If Needed)

**When I ask for confirmation**:
```
❌ Component NOT found
⚠️ Existing component NOT suitable
🤔 Multiple options available
```

**Confirmation Template**:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ MISSING COMPONENT: Registration Page Object

Component Name: RegistrationPage.java
Type: Page Object
Location: src/test/java/dealerPortal/auth/
Needed For: Handle registration form elements

UI Elements Required:
  • Email input field
  • Password input field
  • Confirm password field
  • Accept Terms checkbox
  • Register button

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT TO DO?

☐ OPTION 1: Create RegistrationPage.java
  Action: I'll create new page object with all elements
  
☐ OPTION 2: Use LoginPage for similar fields
  Action: I'll modify scenario to use existing page object
  
☐ OPTION 3: Skip this test for now
  Action: Test case marked as blocked, wait for implementation

YOUR CHOICE? [Enter option number: 1, 2, or 3]
```

**You respond with**:
```
Option 1

Additional Info (if needed):
- Email field XPath: //input[@id='email']
- Password field XPath: //input[@id='password']
- [etc.]
```

**I proceed with your choice** ✅

---

### STEP 4: I GENERATE COMPLETE TEST CASE

**Files I create**:

```
📁 Generated Files:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📄 1. Feature File
   File: user_registration.feature
   Path: src/test/resources/features/credcoModernization/auth/
   Content: Gherkin scenarios
   
📄 2. Page Object (if new)
   File: RegistrationPage.java
   Path: src/test/java/dealerPortal/auth/
   Content: UI elements with annotations
   
📄 3. Step Definitions (if new)
   File: RegistrationDefinitions.java
   Path: src/test/java/dealerPortal/auth/
   Content: Step implementations
   
📄 4. Test Data (if needed)
   File: users.csv or registration_data.csv
   Path: src/test/resources/data/
   Content: Test data for registration
   
📄 5. Environment Config (if needed)
   File: environment.properties
   Path: src/test/resources/environments/[env]/
   Content: Environment-specific values

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REUSED COMPONENTS:
  ✅ UserManager.java (existing)
  ✅ BaseSteps (existing)
  ✅ ReflectionSteps (existing)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Each file shows**:
- Full source code
- Line-by-line explanation
- Where it belongs in project
- What patterns were followed
- References to documentation

---

### STEP 5: I VALIDATE & DELIVER

**Validation I perform**:
```
✅ Feature file syntax validated
✅ Page object follows conventions
✅ Step definitions match feature steps
✅ Test data properly configured
✅ Environment properties set
✅ Reused components identified
✅ No hardcoded values
✅ Naming conventions followed
✅ No existing code modified
```

**What I provide you**:
```
1. ✅ All source code (ready to copy)
2. ✅ File paths (exact locations)
3. ✅ Explanation (what each part does)
4. ✅ Execution command (how to run)
5. ✅ Validation steps (how to verify)
6. ✅ Documentation links (for reference)
```

**Example Delivery**:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ TEST CASE COMPLETE: User Registration

FILES GENERATED:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FILE 1: user_registration.feature
PATH: src/test/resources/features/credcoModernization/auth/
SIZE: 60 lines
CONTENT:
  [Complete feature file code shown]

FILE 2: RegistrationPage.java
PATH: src/test/java/dealerPortal/auth/
SIZE: 120 lines
CONTENT:
  [Complete page object code shown]

FILE 3: RegistrationDefinitions.java
PATH: src/test/java/dealerPortal/auth/
SIZE: 150 lines
CONTENT:
  [Complete step definitions code shown]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RUN YOUR TEST:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Command: mvn clean verify -Dcucumber.filter.tags="@ModSmoke"

Expected Output: 2 scenarios passed
Report: target/site/serenity/index.html

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REFERENCE DOCUMENTATION:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

See TEMPLATES_AND_EXAMPLES.md → Template 1 for feature file patterns
See TEMPLATES_AND_EXAMPLES.md → Template 2 for page object patterns
See QUICK_REFERENCE.md for naming conventions
See TEST_CASE_FRAMEWORK_GUIDE.md for framework details

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 🎯 COMMON GENERATION SCENARIOS

### Scenario A: Simple Feature (All Components Exist)

```
YOUR INPUT:
  Feature: Login page error message
  Scenarios: Show error for invalid password
  
MY SEARCH RESULT:
  ✅ LoginPage.java exists
  ✅ LoginDefinitions.java exists
  ✅ Step definitions exist
  
MY ACTION:
  → Create only feature file
  → Reuse all other components
  
CONFIRMATION NEEDED: NO
  
RESULT: Only 1 file created (feature file)
TIME: 2-3 minutes
```

### Scenario B: Feature Needing New Page Object

```
YOUR INPUT:
  Feature: Create new order
  Scenarios: Fill order form
  
MY SEARCH RESULT:
  ✅ OrderSteps.java exists
  ❌ OrderCreationPage.java NOT found
  ✅ Step definitions pattern available
  
MY ACTION:
  → Ask for confirmation to create OrderCreationPage
  
CONFIRMATION NEEDED: YES
  → Waiting for your decision...
  
RESULT: 2 files created (feature + page object)
TIME: 5-7 minutes
```

### Scenario C: Complex Feature (Mostly New)

```
YOUR INPUT:
  Feature: Database integration test
  Scenarios: Save and retrieve data
  
MY SEARCH RESULT:
  ❌ No similar feature found
  ❌ No page object for this feature
  ✅ DBQueries utility exists
  ❌ Step definitions need creation
  
MY ACTION:
  → Ask for confirmation for multiple components
  
CONFIRMATION NEEDED: YES
  → Page object creation?
  → Step definitions?
  → Test data setup?
  
RESULT: 3-4 files created
TIME: 10-15 minutes
```

---

## 📋 CONFIRMATION DECISION GUIDE

### When I Ask for Confirmation

```
I ask for confirmation when:

1. ❌ Code component NOT found
   "RegistrationPage.java doesn't exist"
   
2. ⚠️ Existing code NOT suitable
   "LoginPage has 'Password' but not 'Confirm Password'"
   
3. 🤔 Multiple approaches possible
   "Should I create new or extend existing?"
   
4. 📊 Test data format unclear
   "What format for registration data - CSV or JSON?"
   
5. 🔧 Element locators needed
   "What are XPath locators for registration form?"
```

### How to Respond to Confirmation

```
WHEN I ASK:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ MISSING: RegistrationPage.java

OPTIONS:
1. ☐ Create new
2. ☐ Extend LoginPage
3. ☐ Use different approach

YOUR CHOICE? [1, 2, or 3]

YOU RESPOND:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Option 1: Create new

Additional details:
- Email field XPath: //input[@id='email']
- Password field XPath: //input[@id='password']
- Confirm pass XPath: //input[@id='confirmPass']
- Register button XPath: //button[@id='register']
```

---

## � CRITICAL RULE: FEATURE FILE CREATION

### ⚠️ ALWAYS ADD TO EXISTING FEATURE FILE - NEVER CREATE NEW

```
SCENARIO CREATION PRIORITY:

STEP 1: Search for existing feature file in the feature area
        ↓
STEP 2a: IF FOUND → ADD NEW SCENARIO to EXISTING feature file ✅
         (Keep related tests together in one file)
         
STEP 2b: IF NOT FOUND → Create NEW feature file only
         (Only create if no related feature exists)

EXAMPLES:

✅ CORRECT:
   • Login tests → Add to credco_login.feature (existing)
   • Order tests → Add to order_creation.feature (existing)
   • User mgmt → Add to user_management.feature (existing)

❌ WRONG:
   • login_with_tab_navigation.feature (NEW)
   • order_search.feature (NEW when order.feature exists)
   • user_profile_update.feature (NEW when user.feature exists)

REMEMBER: Keep all related scenarios in ONE feature file!
This makes maintenance easier and tests more organized.
```

---

## �🔑 KEY PRINCIPLES (ALWAYS FOLLOWED)

### Principle 1: SEARCH FIRST ✅
```
BEFORE creating anything, I:
✅ Search for existing feature files
✅ Search for existing page objects
✅ Search for existing step definitions
✅ Search for existing utilities
✅ Check for similar patterns
```

### Principle 2: REUSE CODE ♻️
```
IF FOUND:
✅ Use existing page object
✅ Use existing step definitions
✅ Use existing utilities
✅ No new code created
✅ No existing code modified
```

### Principle 3: REQUEST CONFIRMATION ❓
```
IF NOT FOUND:
✅ Ask for confirmation before creating
✅ Provide options (create/extend/alternative)
✅ Request additional details if needed
✅ Wait for your input
✅ Proceed only after you confirm
```

### Principle 4: FOLLOW CONVENTIONS 📐
```
ALWAYS:
✅ Follow naming conventions
✅ Follow package structure
✅ Follow feature file format
✅ Follow page object pattern
✅ Follow step definition pattern
```

### Principle 5: NO MODIFICATIONS ⛔
```
NEVER:
❌ Modify existing page object elements
❌ Modify existing step definitions
❌ Modify existing utilities
❌ Hardcode test data
❌ Change framework code
```

---

## � COMMON ISSUES & QUICK SOLUTIONS

### Issue 1: "Step definition not found"
```
Error: Step 'Given the user is logged in' is not defined

Solution:
1. Check spelling and case (case-sensitive!)
2. Search for existing step:
   grep -r "@Given.*logged" src/test/java/
3. If not found, I'll ask for confirmation to create it
4. Ensure @Given/@When/@Then annotation is correct
```

### Issue 2: "Element not found / Timeout"
```
Error: Timeout waiting for element

Solution:
1. Verify XPath locator is correct
2. Use Chrome DevTools to test:
   $x("//your/xpath/here")
3. Add alternate locators with | (OR)
4. Ensure element visibility (not hidden)
5. Increase timeout if needed
```

### Issue 3: "Wrong test data being used"
```
Error: Assertion failed - expected 'admin' but got 'user'

Solution:
1. Never hardcode test data
2. Use UserManager:
   User user = UserManager.initializeUserByType("user");
3. Use DataLoader for CSV data:
   String data = DataLoader.loadTestData("key");
4. Use EnvironmentUtils for config:
   String url = EnvironmentUtils.getEnvironmentDependentValue("baseUrl");
```

### Issue 4: "Page name mismatch"
```
Error: Expected page 'ModCredcoLogin' but got 'LoginPage'

Solution:
1. Feature file must match @PageName value:
   Feature reference: Then The 'ModCredcoLogin' page is loaded
   Page object: @PageName("ModCredcoLogin")
2. Check both are exactly the same (case-sensitive!)
3. Update whichever is wrong
```

### Issue 5: "Modified existing code - broke other tests"
```
Error: Other tests using LoginPage now fail

Solution:
1. NEVER modify existing element locators
2. NEVER remove elements from page object
3. Instead, ADD new elements or CREATE new page object
4. Keep alternate locators (use |) for backward compatibility
5. Revert changes if needed:
   git checkout -- src/test/java/dealerPortal/login/LoginPage.java
```

### Issue 6: "Test works locally but fails in Jenkins"
```
Error: Test passed in IDE, failed in CI/CD

Solution:
1. Check Java version (should be Java 11):
   java -version
2. Check Maven version (should be 3.6+):
   mvn -version
3. Ensure environment properties are set
4. Verify browser drivers are available
5. Check network connectivity to test environment
```

### Issue 7: "Tests are flaky (sometimes pass, sometimes fail)"
```
Error: Test passes 8/10 times, intermittent failures

Solution:
1. Add explicit waits BEFORE interacting:
   reflectionSteps.waitForElementByControlName("Element", 15);
   reflectionSteps.clickElementByControlName("Element");
2. Wait for expected state, not time:
   Don't use: Thread.sleep(2000);
   Do use: reflectionSteps.waitForElementByControlName("Element", 15);
3. Use stable test data (same every run)
4. Handle async operations properly
```

### Issue 8: "Report generation failed"
```
Error: Serenity report not generated

Solution:
1. Verify tests actually ran:
   mvn clean verify -Dtest=LoginIT
2. Check for test results in target/:
   ls -la target/failsafe-reports/
3. Manually aggregate reports:
   mvn serenity:aggregate
4. Open report: target/site/serenity/index.html
```

---

## ✅ FRAMEWORK BEST PRACTICES

### DO's ✅
```
✅ Search for existing code BEFORE creating new
✅ Reuse existing page objects
✅ Reuse existing step definitions
✅ Reuse existing utilities (UserManager, DataLoader)
✅ Use parameterized test data ('user', 'validPassword')
✅ Follow naming conventions strictly
✅ Use @PageName matching feature file references
✅ Provide multiple XPath locators with |
✅ Use explicit waits before interactions
✅ Request confirmation when code not found
✅ Keep existing code unchanged
✅ Add new elements, don't modify existing
✅ Document purpose of new components
✅ Test locally before committing
✅ Check reports after running tests
```

### DON'Ts ❌
```
❌ Modify existing page object elements
❌ Modify existing step definitions
❌ Hardcode test data in code
❌ Duplicate code from other tests
❌ Create utilities without checking existing
❌ Ignore framework conventions
❌ Remove elements from page objects
❌ Use hardcoded URLs/config values
❌ Skip explicit waits (use implicit only)
❌ Modify framework core code
❌ Test only with one browser/environment
❌ Ignore test failures
❌ Skip report validation
❌ Create infinite loops in steps
❌ Use deprecated patterns
```

---

## 🚀 COMMON COMMANDS

### Run Tests by Tag
```bash
# Smoke tests only
mvn clean verify -Dcucumber.filter.tags="@ModSmoke"

# Regression tests
mvn clean verify -Dcucumber.filter.tags="@ModRegression"

# Production approved tests
mvn clean verify -Dcucumber.filter.tags="@ModProd"

# Specific feature
mvn clean verify -Dtest=LoginIT

# Multiple tags (AND condition)
mvn clean verify -Dcucumber.filter.tags="@ModRegression and @qa"
```

### With Specific Configuration
```bash
# Use QA environment
mvn clean verify -Denv=qa

# Use UAT environment
mvn clean verify -Denv=uat

# Use PROD environment
mvn clean verify -Denv=prod

# Run in headless mode (no browser window)
mvn clean verify -Dwebdriver.driver=chrome

# Run with Firefox
mvn clean verify -Dwebdriver.driver=firefox

# Generate HTML report
mvn serenity:aggregate

# Open report
open target/site/serenity/index.html
```

### Useful Search Commands
```bash
# Find all feature files
find src/test/resources/features -name "*.feature"

# Find specific feature
find src/test/resources/features -name "*login*.feature"

# Find page objects
find src/test/java -name "*Page.java"

# Find specific page object
find src/test/java -name "*LoginPage.java"

# Search for step definition
grep -r "@Given.*logged" src/test/java/

# Search for utility
grep -r "class UserManager" src/test/java/

# Find all feature files in an area
find src/test/resources/features -path "*login*" -name "*.feature"
```

---

## 📋 REUSABLE COMPONENTS (Don't Create New!)

### Page Objects (Existing)
```
LoginPage.java
OrderPage.java
SearchPage.java
NavigationPage.java
AdminPage.java
MyInfoPage.java
[Check if exists before creating new]
```

### Step Definitions (Existing Patterns)
```
@Given("The user {string} is logged in")
@Given("The {string} page is opened")
@When("I click on the {string} button")
@When("I enter my {string} {string}")
@Then("The {string} page is loaded")
@Then("I verify {string} opened without error")
@Then("User sees message that contains {string}")
```

### Utilities (Always Available)
```
UserManager.initializeUserByType("user")
DataLoader.loadTestData("key")
EnvironmentUtils.getEnvironmentDependentValue("key")
DBQueries.executeQuery(sql)
UtilityFunctions.getCurrentDate()
```

### Reflection Steps (Generic Interactions)
```
reflectionSteps.fillFieldByControlName(fieldName, value)
reflectionSteps.clickElementByControlName(elementName)
reflectionSteps.selectFromDropdown(dropdownName, value)
reflectionSteps.verifyOpenedPage(pageName)
reflectionSteps.waitForElementByControlName(elementName, seconds)
reflectionSteps.isElementVisibleByControlName(elementName)
reflectionSteps.getElementValueByControlName(elementName)
```

---

## 📊 FRAMEWORK CONFIGURATION FILES

### Key Configuration Files
```
serenity.properties
  Purpose: Serenity framework configuration
  Location: credcoRegression/serenity.properties
  Contains: Timeouts, logging, screenshot settings, browser config
  
pom.xml
  Purpose: Maven dependencies and build configuration
  Location: credcoRegression/pom.xml
  Contains: Serenity version, plugins, dependencies

environment.properties
  Purpose: Environment-specific configuration
  Location: src/test/resources/environments/[env]/
  Contains: URLs, database connections, timeout values

Feature Files
  Purpose: Gherkin test scenarios
  Location: src/test/resources/features/credcoModernization/[area]/
  Format: Feature, Scenarios, Given-When-Then
```

---

## ⏱️ EXPECTED EXECUTION TIME

### For Different Test Complexities
```
Simple Test (Reuse All):
  Search: 1-2 min
  Confirmation: 0 min
  Generation: 2-3 min
  TOTAL: 3-5 minutes ✅

Standard Test (Some New):
  Search: 1-2 min
  Confirmation: 2-3 min
  Generation: 3-5 min
  TOTAL: 6-10 minutes ✅

Complex Test (Multiple New):
  Search: 2-3 min
  Confirmation: 5-10 min
  Generation: 5-10 min
  TOTAL: 12-20 minutes ✅
```

---

## �📞 HOW TO ASK FOR NEW TEST CASE

### Format 1: Simple Request

```
GENERATE TEST CASE:

Feature: [Feature Name]
Requirement: [What to test]
Scenarios: [List scenarios]
Feature Area: [Area name]
Environment: [QA/UAT/PROD]
```

### Format 2: Detailed Request

```
GENERATE TEST CASE:

Feature: User Login
Requirement: Users should be able to log in with valid credentials
  and get appropriate error messages for invalid ones

Scenarios:
1. Successful login with valid username and password
   - Precondition: User has valid credentials
   - Expected: User is taken to dashboard
   
2. Failed login with invalid credentials
   - Precondition: User enters wrong password
   - Expected: Error message displayed

Feature Area: login
Environment: QA
Test Data Source: UserManager (existing)
Related Tests: credco_login.feature (reference)
Additional Info: Use existing LoginPage if available
```

### Format 3: Complex Request

```
GENERATE TEST CASE:

Feature: Order Creation
Requirement: Dealers should be able to create loan orders
  with different product types and save them to database

Scenarios:
1. Create InstantMerge order with valid data
   - Precondition: User is logged in as dealer
   - Actions: Click New Order, select InstantMerge, fill form
   - Expected: Order created with ID, saved to DB
   
2. Create PreQual order with different amount
   [...]

Feature Area: order
Environment: QA
Test Data Source: CSV file with order test data
Database: Save to credco_orders table
Related Tests: order_summary.feature (uses OrderPage)
Additional Info: Need new OrderCreationPage
Element Locators: [Provide XPaths if known]
```

---

## ⏱️ TIMING EXPECTATIONS

```
Simple Test (Reuse All):
  Search: 1-2 min
  Confirmation: 0 min
  Generation: 2-3 min
  Total: 3-5 minutes ✅

Standard Test (Some New):
  Search: 1-2 min
  Confirmation: 2-3 min
  Generation: 3-5 min
  Total: 6-10 minutes ✅

Complex Test (Multiple New):
  Search: 2-3 min
  Confirmation: 5-10 min
  Generation: 5-10 min
  Total: 12-20 minutes ✅

BLOCKING FACTORS (Add time):
  - Waiting for confirmation: +2-5 min
  - Additional details needed: +1-3 min
  - XPath locators needed: +2-5 min
```

---

## 📚 REFERENCE DOCUMENTS (Linked)

```
DETAILED INFORMATION:

Feature File Patterns
  → See: TEMPLATES_AND_EXAMPLES.md (Template 1)
  
Page Object Patterns
  → See: TEMPLATES_AND_EXAMPLES.md (Template 2)
  
Step Definition Patterns
  → See: TEMPLATES_AND_EXAMPLES.md (Template 3)
  
Framework Architecture
  → See: TEST_CASE_FRAMEWORK_GUIDE.md
  
Step-by-Step Process
  → See: TEST_CASE_WRITING_PROCESS.md
  
Quick Lookup
  → See: QUICK_REFERENCE.md
  
Troubleshooting
  → See: TROUBLESHOOTING_GUIDE.md
  
Getting Started
  → See: README_FRAMEWORK_GUIDE.md
```

---

## ✅ WHAT YOU GET

### When You Request a Test Case

```
✅ Feature File (Gherkin)
   - Clear, business-readable scenarios
   - Proper Given-When-Then structure
   - Parameterized test data
   - Appropriate tags for test categories

✅ Page Object (If New)
   - All UI elements defined
   - Proper annotations
   - XPath locators with alternatives
   - Control definitions
   - verify() method

✅ Step Definitions (If New)
   - Linked to feature file steps
   - Reusing existing utilities
   - Proper exception handling
   - Clear comments
   - No hardcoded values

✅ Test Data Setup
   - Using existing utilities (UserManager, DataLoader)
   - Or new test data files if needed
   - Environment-specific values

✅ Environment Configuration
   - Properties added if needed
   - All required values set
   - References documented

✅ Execution Ready
   - Copy-paste ready code
   - Exact file paths
   - Maven command to run
   - Expected results
   - Report location
```

---

## 🚀 READY TO GENERATE?

### Just Provide:

```
1. Feature name
2. What to test (requirement)
3. Test scenarios
4. Feature area
5. Environment
6. Any additional details
```

### I Will:

```
1. ✅ Search existing code
2. ✅ Ask confirmation if needed
3. ✅ Generate complete test case
4. ✅ Provide all source code
5. ✅ Explain what each part does
6. ✅ Give you run command
7. ✅ Provide validation steps
```

### You Will Have:

```
✅ Complete, working test case
✅ All files ready to copy
✅ Full understanding of the code
✅ Working example to follow
✅ Clear documentation
✅ Run command to execute
```

---

## 📝 EXAMPLE - End to End

### YOUR REQUEST:

```
GENERATE TEST CASE:

Feature: User Profile Update
Requirement: Users should be able to update their profile information

Scenarios:
1. User successfully updates email address
2. User sees validation error for invalid email format

Feature Area: myinfo
Environment: QA
```

### MY PROCESS:

```
STEP 1: SEARCH (2 min)
════════════════════════════════════════════
✅ Search results:
   • myinfo.feature exists (REUSABLE)
   • MyInfoPage.java exists (REUSABLE)
   • Step definitions exist (REUSABLE)
   • All components found!
   
CONFIRMATION: NOT NEEDED
════════════════════════════════════════════

STEP 2: GENERATE (3 min)
════════════════════════════════════════════
✅ Create: user_profile_update.feature
   Reuse: MyInfoPage.java
   Reuse: MyInfoSteps.java
   Reuse: ReflectionSteps for validation
════════════════════════════════════════════

STEP 3: DELIVER (1 min)
════════════════════════════════════════════
✅ Show complete feature file
✅ Explain how it reuses MyInfoPage
✅ Explain step implementations
✅ Provide Maven run command
✅ Show expected results
════════════════════════════════════════════

TOTAL TIME: 6 minutes ✅
```

### MY DELIVERY:

```
✅ COMPLETE TEST CASE

File: user_profile_update.feature
Path: src/test/resources/features/credcoModernization/myInfo/

[Complete feature file code shown here]

Execution:
$ mvn clean verify -Dcucumber.filter.tags="@ModRegression"

Expected: 2 scenarios passed
Report: target/site/serenity/index.html
```

---

## 🎯 SUMMARY

This single file is your complete guide to:

✅ **WHAT to provide** (your input format)  
✅ **WHAT I will do** (my complete process)  
✅ **WHEN I ask for confirmation** (and how)  
✅ **WHAT you get** (deliverables)  
✅ **HOW to request** (proper format)  
✅ **HOW to validate** (run and test)  

**No need to jump between 6 documents!**

Just:
1. Provide your requirement below ↓
2. I search & confirm
3. You get complete test case

**That's it!** 🚀

---

## 📞 TO GENERATE A TEST CASE NOW

Just paste your requirement in this format:

```
GENERATE TEST CASE:

Feature: [Feature Name]
Requirement: [What to test]
Scenarios:
1. [Scenario 1]
2. [Scenario 2]
3. [Scenario 3]

Feature Area: [login/order/admin/myinfo/search/etc]
Environment: [QA/UAT/PROD]
Additional Info: [Any other details]
```

**Hit Enter and I'll start the process!** ✅

---

**Procedure Version**: 1.0  
**Framework**: Serenity 4.1.0 + Cucumber  
**Updated**: January 28, 2026  
**Status**: ✅ Ready to Use
