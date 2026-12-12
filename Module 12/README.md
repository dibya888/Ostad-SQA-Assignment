## Answer to the Question No: 1

**a. Smoke Testing:**

- Whether the application launches successfully.
- Whether the login page loads correctly.
- Whether users can log in.
- Whether the product search page is accessible.
- Whether the payment section opens.
- Whether the password reset functionality is accessible.

This test is done to ensure that the build is stable enough for further testing.

**b. Sanity Testing:**

- Whether the updated login page UI displays correctly.
- Whether users can reset their passwords successfully.
- Whether the newly added payment gateway processes payments correctly.
- Whether the modified product search returns relevant results.
- Whether search filters and sorting work correctly, if affected by the changes.

This test is done to confirm that the recent changes work correctly before spending time on extensive testing.

**c. Regression Testing:**

- Whether existing login functionality still works.
- Whether users can log out successfully.
- Whether existing password reset scenarios still work.
- Whether existing payment methods continue to function.
- Whether products can still be searched using different keywords.
- Whether adding products to the cart works correctly.
- Whether checkout and order confirmation work correctly.
- Whether user account information remains unaffected.

This test is done to ensure that previously working functionalities continue to work after new changes are introduced.

**d. Execution Order:** Smoke Testing > Sanity Testing > Regression Testing

**Justification:** Smoke testing is performed first because there is no point in conducting detailed testing if the application build is unstable. After the build passes smoke testing, sanity testing is performed to verify the recently modified features. Finally, regression testing is performed to ensure that the new changes have not introduced unexpected defects into existing functionalities.

## Answer to the Question No: 2

**a. Claude Prompt:**

Act as an experienced Senior Software QA Engineer with expertise in manual testing and exploratory testing.

I want you to perform an exploratory testing analysis of a web application with the following functionalities:

1. User Registration
2. User Login
3. Profile Picture Upload
4. Personal Information Update

Your task is to generate comprehensive exploratory testing ideas for this application.

Please follow these instructions:

**1. Understand the Application**

- Identify the main functionalities and possible user workflows.
- Identify potential risks and vulnerable areas.
- Consider both positive and negative testing scenarios.

**2. Generate Exploratory Testing Ideas**

- Generate at least 15 exploratory testing ideas.
- Include normal user behavior, unusual user behavior, and unexpected interactions.
- Consider boundary values, invalid inputs, empty fields, special characters, and duplicate information.
- Explore browser behavior, session handling, and navigation.
- Consider file upload restrictions, file formats, file sizes, and corrupted files.

**3. Identify Unusual User Behaviors and Edge Cases**\
Think like a careless, impatient, or inexperienced user.\
Consider scenarios such as:

- Clicking buttons multiple times.
- Refreshing pages during important operations.
- Navigating backward and forward.
- Opening the same account in multiple browser tabs.
- Uploading unsupported or unusually large files.
- Losing internet connectivity during an operation.
- Entering unexpected characters in input fields.

**4. Security and Data Integrity**

- Check whether users can access another user's profile.
- Check whether unauthorized users can update profile information.
- Explore session expiration and logout behavior.
- Check whether uploaded files are handled safely.
- Check whether user information is saved correctly.

**5. Output Format**

Present the results in a table with these columns:

- Test Idea ID
- Feature
- Exploratory Testing Idea
- Steps / Actions
- Expected Result
- Testing Category (Functional, Negative, Boundary, Security, Usability, etc.)

**6. Final Review**

- Highlight the five most important risks.
- Identify at least three unusual scenarios that a manual tester might overlook.
- Explain why those scenarios are important.

Important: Do not assume that any functionality is defective without evidence. Clearly distinguish potential defects from confirmed defects.

Keep the output practical, easy to understand, and suitable for a beginner SQA engineer.

Do not modify application code or execute destructive actions. Focus on exploratory testing ideas and analysis.

**b. Unusual behaviour:**

- User submits the registration form multiple times by clicking the button repeatedly.
- User registers with an email address that already exists.
- User enters spaces instead of valid information.
- User enters special characters or extremely long text in input fields.
- User enters incorrect credentials repeatedly.
- User refreshes the page immediately after clicking Login.
- User opens the same account in multiple browser tabs.
- User uploads an unsupported file format such as .exe.
- User uploads a very large image file.
- User uploads an image and immediately disconnects the internet.
- User selects an image and cancels the upload.
- User clears a required field and attempts to save changes.
- User enters emojis or special characters in personal information fields.
- User updates information in two browser tabs simultaneously.
- User tries to update profile information after the session expires.

**c. Ten Exploratory Test:**

| **ID** | **Feature** | **Exploratory Testing Idea** | **Expected Result** |
| --- | --- | --- | --- |
| TC-01 | Registration | Register using valid information. | Account should be created successfully. |
| TC-02 | Registration | Register using an already registered email address. | Application should prevent duplicate registration and display an appropriate message. |
| TC-03 | Registration | Click the Register button multiple times quickly. | Only one account should be created. |
| TC-04 | Login | Log in using valid credentials. | User should successfully access their account. |
| TC-05 | Login | Log in using an incorrect password. | Application should reject the login and display an appropriate error message. |
| TC-06 | Login | Open the same account in multiple browser tabs and log out from one tab. | Session behavior should remain consistent across tabs according to the application's design. |
| TC-07 | Profile Picture | Upload a valid JPG or PNG image. | Profile picture should upload and display correctly. |
| TC-08 | Profile Picture | Upload an image larger than the allowed file size. | Application should reject the file and display an appropriate message. |
| TC-09 | Personal Information | Update personal information with valid data. | Updated information should be saved and displayed correctly. |
| TC-10 | Personal Information | Open the same profile in two tabs and update different information in each tab. | Application should handle conflicting updates consistently without silently losing data. |

**d. Three scenarios Manual Tester Overlook:**

**Scenario 1: Multiple Browser Tabs and Conflicting Profile Updates**

**Action:** Open the same user's profile in two different browser tabs. Change the user's phone number in the first tab and save it. Then change the address in the second tab using its older profile data and save it.

**Expected Result:** The application should handle concurrent updates properly. Saving one field should not unexpectedly overwrite unrelated information updated in the other tab.

**Scenario 2: Uploading a Profile Picture While Losing Internet Connectivity**

**Action:** Select a profile picture and start uploading it. Disconnect the internet connection before the upload finishes. Reconnect the internet and check the profile picture.

**Expected Result:** The application should display an appropriate error or retry option. It should not show a failed upload as successful or leave the profile in an inconsistent state.

**Scenario 3: Session Expiration During Profile Update**

**Action:** Log in to the application, open the profile editing page, and allow the session to expire. Then attempt to update and save personal information.

**Expected Result:** The application should prevent unauthorized updates and redirect the user to log in again or display an appropriate session-expiration message. Previously saved information should remain intact.
