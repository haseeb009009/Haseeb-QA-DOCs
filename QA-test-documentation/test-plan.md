# Test Plan: eSIM Web Portal
**Author:** Haseeb Ur Rehman
**Date:** 10 Dec 2026
**Version:** 1.0

## 1. Objective
Verify that the main user modules work correctly and show clear error messages: login, signup, forgot password, eSIM package browsing, payout methods and profile update.

## 2. Scope
**In scope:** login, signup, forgot password, eSIM package browsing, payout method screens and field validation, profile update

**Out of scope:** performance testing, security testing, actual payment or payout processing

## 3. Test approach
- Manual functional, UI, negative and compatibility testing
- Browsers: Chrome Version 158.0.8127.108 and Edge Version 158.0.4370.61 ; desktop and mobile view
- Write test cases first, execute them, then log bugs in the bug-reports folder

## 4. Test environment
Windows 10 Pro, Chrome Version 158.0.8127.108
and Edge Version 158.0.4370.61 , web portal, test date: 10 Dec 2026, build/version: [1.0]

## 5. Entry criteria
- Portal is accessible
- Test accounts are available
- Test cases are written and reviewed

## 6. Exit criteria
- At least 95% of planned test cases executed
- No open critical or high-severity bugs
- Test summary report completed

## 7. Risks and mitigation

| No. | Risk                         | Mitigation                                         |
|-----|------------------------------|----------------------------------------------------|
| 1   | Requirements are unclear     | Note assumptions in the test cases                 |
| 2   | Network issues               | Use a backup connection; retest before logging bug |
| 3   | Test account not accessible  | Keep a backup account                              |
| 4   | Build changes during testing | Record the version; retest on the latest build     |
| 5   | Limited time (one tester)    | Test high-risk modules first                       |

## 8. Deliverables
Test cases, bug reports, test summary report