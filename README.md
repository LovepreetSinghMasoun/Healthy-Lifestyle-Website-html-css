🌿 Healthy Lifestyle Website🌿 
<br><br>
A simple multi-page static website promoting healthy living through nutrition tips, exercise guidance, and a contact/feedback form(Without backend).
<br><br>
Project Structure
<br>
├── index.html       # Home page
<br>
├── food.html        # Nutrition Tips page
<br>
├── Exercise.html    # Fitness & Exercises page
<br>
├── contact.html     # Contact / Feedback form page
<br>
├── style.css        # Shared stylesheet
<br>
├── mainbanner.png   # Banner image for Home page
<br>
├── food.png         # Banner image for Nutrition page
<br>
├── exercise.png     # Banner image for Exercise page
<br>
└── contact.png      # Banner image for Contact page
<br><br>

Pages Overview
<br>
index.html — Home
<br>

Welcome message introducing the "Healthier You!" concept
Overview of healthy lifestyle benefits (mood, energy, disease risk, mental clarity)
Navigation buttons to all other pages
External link to CNN Health
<br><br>
food.html — Nutrition Tips
<br><br>
Overview paragraph on balanced eating
Sample daily meal plan (ordered list)
Nutrition table showing calories, protein, carbs, and fat for common foods (Apple, Chicken Breast, Oats)
External link to Healthline
<br><br>
Exercise.html — Fitness & Exercises
<br><br>
Overview paragraph on the benefits of physical activity
Bullet list of exercise categories: Cardio, Strength Training, Flexibility, Balance
External link to Harvard Health
<br><br>
contact.html — Contact / Feedback
<br><br>
Contact form with fields for:
<br><br>
Name and Email
Gender (radio buttons)
Interests (checkboxes: Nutrition, Fitness/Exercise)
Favourite Meal
Message/feedback textarea
Star rating dropdown (Worst → Very Nice)
<br><br>

Submit and Reset buttons
<br><br>

Styling (style.css)
ElementStylebodyBackground: warm cream rgba(249, 238, 210), Font: Gill Sans / Trebuchet MSimgFixed size: 540×350pxbuttonGreen rgba(134, 177, 2), bold, 130×30pxh1, h2Green color, relative positioningaLarge, oblique font style
Additional inline styles are used on food.html (table styling) and contact.html (select sizing, gold highlight).
<br><br>
How to Run
This is a plain HTML/CSS website — no build tools or dependencies required.
<br><br>
Download or clone all files into the same folder.
Make sure the image files (mainbanner.png, food.png, exercise.png, contact.png) are in the same directory.
Open index.html in any modern web browser.
<br><br>

Known Issues / Improvements to Consider
<br><br>
Form has no backend — the contact form does not actually submit data anywhere. A backend or service like Formspree would be needed.
Images are missing from repo — the .png image files are referenced but not included; they need to be added manually.
contact.html has a typo — <textarea placeholder="Feedback or comments""> has a double quote.
Exercise.html is missing </body> closing tag.
"Protein" is misspelled as "Protien" in the table header of food.html.
Navigation is repetitive — the nav buttons are copy-pasted across all pages; a shared component or <nav> element would improve maintainability.
<br><br>
No mobile responsiveness — fixed image widths and absolute positioning may not display well on small screens.
<br><br>

Built With

HTML5
CSS3 (inline + external stylesheet)
No JavaScript frameworks or libraries
