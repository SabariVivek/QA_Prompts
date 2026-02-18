# 🎯 COMPREHENSIVE TEST GAP ANALYSIS & COVERAGE REPORT - UNIVERSAL PROMPT

**For analyzing test gaps and coverage improvements across ANY feature**

---

## 📋 HOW TO USE THIS PROMPT

### **Step 1:** Identify your feature file
```
Feature File Name: credco_login.feature
```

### **Step 2:** List existing scenarios
```
Current Scenarios:
1. Scenario A
2. Scenario B
3. Scenario C
```

### **Step 3:** Copy the prompt template below
**Fill in the [BRACKETS]** and provide to QA analyst or AI tool

### **Step 4:** Get comprehensive report
- Missing test cases in table format
- Coverage analysis before & after
- Bug detection improvements
- ROI metrics

---

## 🚀 PROMPT TEMPLATE

### **Copy everything below and fill in the [BRACKETS]**

```
═══════════════════════════════════════════════════════════════════════════════
REQUEST: TEST GAP ANALYSIS & COVERAGE REPORT
═══════════════════════════════════════════════════════════════════════════════

You are a QA expert specializing in test gap analysis and coverage assessment.

TASK:
Analyze the provided feature file and generate EXACTLY 2 outputs:
1. Missing Test Cases in TABLE format (detailed)
2. Coverage Analysis & Improvement Report with metrics

═══════════════════════════════════════════════════════════════════════════════

INPUT INFORMATION:

Feature File Name: [FEATURE_FILE_NAME]
Feature Area: [login/order/myinfo/admin/search/etc]
Current Scenarios Count: [NUMBER]

Existing Scenarios (List all):
1. [Scenario Name - Description]
2. [Scenario Name - Description]
3. [Scenario Name - Description]
[Add more as needed]

Exclusions (if any): [password testing / role-based testing / etc - if any areas to skip]

═══════════════════════════════════════════════════════════════════════════════

OUTPUT REQUIREMENT 1: MISSING TEST CASES - DETAILED TABLE

Create a comprehensive table with EXACT columns below.
Include ALL missing high-priority scenarios (P0 + P1).

| # | Scenario Name | What It Should Cover | Impact (User/Business) | Risk if Not Covered | Priority |
|---|---|---|---|---|---|
| 1 | [Scenario Name] | [What to test] | [User impact] | [Production risk] | P0/P1 |

DETAILED INSTRUCTIONS FOR EACH COLUMN:

**Scenario Name:**
- Clear, industry-standard naming
- Should be a complete, testable scenario

**What It Should Cover:**
- 3-4 specific test steps/validations
- Include preconditions and edge cases
- Be SPECIFIC to this feature (not generic)
- Example: "User selects 5 records → Save → Logout → Login → Verify still shows 5 records"

**Impact (User/Business):**
- 1-2 sentences max
- Focus on: User experience, compliance, security, revenue impact, data loss
- Business consequence: "User preferences lost → Poor UX → Support tickets"

**Risk if Not Covered:**
- What specific bug/defect could hide?
- What breaks in production?
- Be concrete, not vague
- Example: "Email preference is cosmetic; emails sent despite unchecked setting (GDPR violation)"

**Priority:**
- **P0** = Critical (compliance, security, data loss, account takeover, major feature broken)
- **P1** = High (core functionality, UX impact, data integrity, session management)
- **P2** = Medium (edge cases, nice-to-have features, minor UX issues)
- Always justify the priority in a comment

═══════════════════════════════════════════════════════════════════════════════

OUTPUT REQUIREMENT 2: COVERAGE ANALYSIS & IMPROVEMENT REPORT

Generate a structured report with ALL sections below.
Use specific numbers based on feature complexity.

---

## SECTION 1: CURRENT COVERAGE ASSESSMENT

**Current Test Coverage:** [X]%

**What's Currently Covered:**

| Feature/Function | Coverage % | Evidence (What's Tested) |
|---|---|---|
| [Feature] | [0-100%] | ✅ [Specific test case or step] |
| [Feature] | [0-100%] | ❌ [What's missing] |

**What's NOT Covered:**

| Feature/Function | Gap/Missing | Risk Level |
|---|---|---|
| [Feature] | [Specific gap] | Low/Medium/High |

**Overall Current Strength:**
[Brief assessment of current test suite quality and confidence level]

---

## SECTION 2: AFTER ADDING MISSING SCENARIOS

**Expected New Coverage:** [Y]%

**Coverage Improvement by Aspect:**

| Coverage Area | Current | After | Change | Status |
|---|---|---|---|---|
| Overall Coverage | [X]% | [Y]% | +[Z]% | ⬆️ Improvement |
| Happy Path / Positive Flow | [X]% | [Y]% | +[Z]% | ⬆️ |
| Error Handling | [X]% | [Y]% | +[Z]% | ⬆️ |
| Edge Cases & Boundary Conditions | [X]% | [Y]% | +[Z]% | ⬆️ |
| Data Persistence & Validation | [X]% | [Y]% | +[Z]% | ⬆️ |
| Security & Session Management | [X]% | [Y]% | +[Z]% | ⬆️ |
| Integration Testing | [X]% | [Y]% | +[Z]% | ⬆️ |
| Concurrency & Multi-User Scenarios | [X]% | [Y]% | +[Z]% | ⬆️ |

---

## SECTION 3: CRITICAL GAPS THAT WILL BE CLOSED

**P0 Issues (Must-Fix) - Currently Uncaught → Will Be Caught:**

| Issue | Current Status | After Fix | Business Impact |
|---|---|---|---|
| [Issue Name] | ❌ UNCAUGHT | ✅ CAUGHT | [Compliance risk/Security breach/Data loss prevented] |
| [Issue Name] | ❌ UNCAUGHT | ✅ CAUGHT | [Impact] |

**P1 Issues (High-Priority) - Currently Uncaught → Will Be Caught:**

| Issue | Count | Business Impact |
|---|---|---|
| [Issue Type] | [X] issues | [Impact] |

---

## SECTION 4: SPECIFIC BUGS/DEFECTS YOU'LL NOW CATCH

List the top 3-5 concrete bugs that the new test scenarios will detect:

### **Bug 1: [Bug Name/Title]**
```
What It Is: [Detailed description of the bug]
How Test Will Catch It: [Specific test step that reveals this]
Why It Matters: [User impact / business impact]
Severity: P0 / P1
Status: NOW CAUGHT ✅
```

### **Bug 2: [Bug Name/Title]**
[Same format as Bug 1]

### **Bug 3: [Bug Name/Title]**
[Same format as Bug 1]

[Add Bug 4 & 5 if applicable]

---

## SECTION 5: VISUAL COVERAGE COMPARISON

**BEFORE (Current State):**
```
Feature 1       ████░░░░░░░░░░░░░░░░  40%
Feature 2       ███████░░░░░░░░░░░░░  60%
Feature 3       ██░░░░░░░░░░░░░░░░░░  20%
Feature 4       ░░░░░░░░░░░░░░░░░░░░   0%
Feature 5       ███░░░░░░░░░░░░░░░░░  15%
                ─────────────────────────
OVERALL:        ███░░░░░░░░░░░░░░░░░  40%
CONFIDENCE:     LOW ⚠️
```

**AFTER (With New Scenarios):**
```
Feature 1       ██████████░░░░░░░░░░  95%
Feature 2       ██████████░░░░░░░░░░  95%
Feature 3       ████████░░░░░░░░░░░░  80%
Feature 4       ██████████░░░░░░░░░░  90%
Feature 5       █████████░░░░░░░░░░░  85%
                ─────────────────────────
OVERALL:        █████████░░░░░░░░░░░  87%
CONFIDENCE:     HIGH ✅
```

---

## SECTION 6: ROI & IMPACT SUMMARY

**Test Execution & Maintenance:**

| Metric | Before | After | Change | Impact |
|---|---|---|---|---|
| Overall Coverage | [X]% | [Y]% | +[Z]% | [Major/Good/Acceptable improvement] |
| Defect Detection Rate | [X]% | [Y]% | +[Z]% | [Improvement in bug catching] |
| Production Bug Risk | [High/Medium/Low] | [High/Medium/Low] | -[X] risk | [Reduction in production issues] |
| Test Execution Time | [X min] | [Y min] | +[Z] min | [Acceptable/Worth it] |
| Test Maintenance Overhead | [Low/Medium] | [Low/Medium] | +[X]% | [Effort increase] |
| Critical Issues Caught | [X]/[Total] | [Y]/[Total] | +[Z] issues | [Improvement] |

---

## SECTION 7: FINAL VERDICT & RECOMMENDATION

**Summary:**
- Coverage improves from [X]% to [Y]% (+[Z] percentage points)
- [Number] P0 critical issues will now be caught
- [Number] P1 high-priority issues will now be caught  
- Test execution increases by [X] minutes (acceptable/manageable)
- [Key strength]: [Most important gap being closed]

**Overall Assessment:**
[Current state confidence level] → [Future state confidence level]
Example: "LOW confidence (40% coverage)" → "HIGH confidence (87% coverage)"

**Recommendation:** ✅ **HIGHLY RECOMMENDED** / ⚠️ **RECOMMENDED WITH CAUTION** / ❌ **NOT RECOMMENDED**

**Justification:**
[2-3 sentences explaining why you should/shouldn't add these scenarios]

Examples:
- ✅ "These scenarios close critical P0 gaps (compliance, security). ROI is excellent: 47% coverage improvement for manageable effort increase. HIGHLY RECOMMENDED."
- ⚠️ "Good coverage improvement (+30%) but test execution time increases significantly. Recommend phasing in scenarios by priority (P0 first, P1 later)."

---

## SECTION 8: NEXT STEPS

1. **Immediate Actions:**
   - [Priority 1 action based on P0 gaps]
   - [Priority 2 action]

2. **Implementation Plan:**
   - Estimate: [Number] new scenarios to implement
   - Effort: [Est. time to implement]
   - Timeline: [Recommended timeline]

3. **Future Enhancements:**
   - [P2 scenarios to consider later]
   - [Performance/load testing opportunities]

═══════════════════════════════════════════════════════════════════════════════
```

---

## 📊 EXAMPLE: FILLED-IN PROMPT

### **Input:**
```
Feature File Name: myinfo.feature
Feature Area: myinfo
Current Scenarios Count: 3

Existing Scenarios:
1. Personal Information Settings and Confirmation Email Preference Behavior
2. Contact-Us Page is Accessible from My Information Page
3. Change Password Functionality from My Information Page

Exclusions: Password testing (separate feature), Role-based testing
```

### **Output (Section 1 Example):**
```
| # | Scenario Name | What It Should Cover | Impact | Risk if Not Covered | Priority |
|---|---|---|---|---|---|
| 1 | Records Per Page Persistence | Select 5 records → Save → Logout → Login → Verify still 5 | User preference lost = poor UX | Settings reset on logout; repeated clicks | P1 |
| 2 | Email Preference Integration | Uncheck email → Create order → No email sent; Check → Email sent | User control (privacy/compliance) | Emails sent despite unchecked (GDPR violation) | P0 |
| 3 | Records Dropdown Filtering | Select 5 → Only 5 visible; Select 100 → 100 visible | Page usability | Dropdown cosmetic; all records fetched (performance + confusion) | P1 |
```

---

## 🎯 TIPS FOR BEST RESULTS

✅ **DO:**
- Be SPECIFIC (reference actual feature functionality)
- List ALL P0 + P1 gaps (don't skip any)
- Estimate coverage numbers realistically
- Focus on business impact, not just "nice to have"
- Include concrete bug examples

❌ **DON'T:**
- Be vague (e.g., "improve test coverage")
- Include only happy path scenarios
- Ignore security/compliance gaps
- Underestimate P0 risks
- Skip the ROI analysis

---

## 📁 FILE LOCATION & USAGE

**Save this file at:** `TEST_COVERAGE_ANALYSIS_PROMPT.md`

**Use it whenever you need to:**
- Analyze gaps in ANY feature file
- Get coverage improvement metrics
- Justify new test scenarios to stakeholders
- Plan test automation priorities
- Create comprehensive test reports

**Works for:**
✅ Order features  
✅ Login features  
✅ User management features  
✅ Admin features  
✅ Search features  
✅ Any feature!

---

## 🚀 QUICK START

1. Copy the PROMPT TEMPLATE above
2. Fill in the [BRACKETS] with your feature details
3. Paste to AI tool or provide to QA analyst
4. Get comprehensive analysis report in minutes

**That's it!** No need to write analysis manually anymore. 📊

---

**Created:** January 28, 2026  
**Version:** 1.0  
**Status:** ✅ Ready to Use
