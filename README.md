# Campus Stationery
## Week 3 Review

1. Which type of vulnerability is the hardest to discover, and why?

The hardest to discover are "workflow gap" vulnerabilities, such as when a user adds an item to the cart but the page doesn't clearly indicate what to do next. Individual functions appear to work correctly, and the issue only surfaces when going through the complete user workflow. Additionally, edge cases—like submitting empty input fields or entering 0/negative quantities—are often missed because they don't occur during normal operation.

2. Why is it important to define expected outcomes before testing?

Defining expected outcomes beforehand helps avoid confirmation bias (the tendency to accept what you see as correct). If you observe the actual result first and then judge it, you might unconsciously accept a bug as normal behavior. By specifying expectations in advance, testing becomes an objective comparison, making inconsistencies immediately apparent and easier for others to reproduce and verify.

3. Which "crazy" idea did you choose for Chen Pin, and why?

I chose the "Self-service Print Reservation" idea. Since Chen Pin runs a stationery shop, students frequently need to print course materials, but the shop has a limited number of printers, leading to queues during peak hours. Allowing users to upload files and reserve a print time in advance enables them to simply pick up their documents upon arrival. This saves waiting time and effectively integrates the printing service with online orders.

## Week 4 Reflection

1. Which part of the page was the most difficult to write? How did you find and fix the errors?

The form section was the most difficult to write, especially ensuring that the `for` attribute of the `<label>` exactly matched the `id` of the `<input>`. I noticed that clicking the label didn't move the cursor into the input field. I used DevTools to inspect the elements, found a spelling mismatch, and fixed it.

2. Why is it important to use semantic tags (such as header, main, footer, nav)?

Semantic tags make the code structure clearer. They not only make the code easier for us to read and maintain, but also help assistive technologies like screen readers better understand the page content, which improves web accessibility.

3. Why must some class names and ID names be typed exactly as instructed in the lab?

Because the subsequent CSS styles and JavaScript interactions (like in Lab 6 and Lab 7) will directly use these specific IDs and class names to find and manipulate the elements. If the names don't match, the scripts won't be able to find the targets, causing the features to fail.