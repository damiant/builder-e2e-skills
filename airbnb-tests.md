# How to Run Tests
- `playwright-cli video-start test1.webm` before first test step
Write the results of each step of the test to a folder test1, test2 etc:
-  index.html with the description of the test below the screenshot
-  take a screenshot after every step saved as test-1.1, test-1.2 etc
- Make sure to create a playwright test in the folder that follows the test (without hardcoded values)
- `playwright-cli video-stop` after last test step 

# Test 1
- Open airbnb.com
- Click the calendar to go the next month
- Select the 1st of next month for the check in date
- Select the 5th of next month for the check out date
- Click Search
- If there is a dialog with a button `Got it` press the button
- Click the first entry
- Verify that the listing shows a number of bedrooms
