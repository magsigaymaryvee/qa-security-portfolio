# Week 1: Sauce Demo login test cases

Site: https://www.saucedemo.com (practice site, made for testing)
Test usernames and the shared password are listed on the login page itself.

Fill in "Actual result" and "Status" yourself after you run each test.
Status: Pass / Fail. If Fail, write a bug report (title, steps, expected, actual, severity).

## Example (done for you, copy this format)

|Field|Value|
|-|-|
|ID|TC-001|
|Title|Valid user can log in|
|Precondition|Login page is open|
|Steps|1. Enter a valid username. 2. Enter the valid password. 3. Click Login.|
|Expected result|User lands on the Products page|
|Actual result|I landed on the products page|
|Status|Pass|

## Your 5 test cases (write the steps and expected result yourself)

Hint for each is the idea only. Try it on the site first, then write what you saw.

|ID|Title|Hint|
|-|-|-|
|TC-002|Wrong password|Valid username, wrong password. What message appears?|
|TC-003|Empty username|Leave username blank, click Login.|
|TC-004|Empty password|Fill username only, click Login.|
|TC-005|Locked-out user|Use the locked-out username listed on the page.|
|TC-006|Logout|Log in, open the menu, click Logout. Where do you land?|

## Bonus (only if you have time)

* Does the password field hide the characters?
* What happens if you press Enter instead of clicking Login?
* What if you add spaces before or after the username?

