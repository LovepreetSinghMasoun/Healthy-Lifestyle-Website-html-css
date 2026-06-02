🌿 Healthy Lifestyle Website🌿 
<br><br>
A simple multi-page static website promoting healthy living through nutrition tips, exercise guidance, and a contact/feedback form(Without backend).
Project Structure
├── index.html       # Home page
├── food.html        # Nutrition Tips page
├── Exercise.html    # Fitness & Exercises page
├── contact.html     # Contact / Feedback form page
├── style.css        # Shared stylesheet
├── mainbanner.png   # Banner image for Home page
├── food.png         # Banner image for Nutrition page
├── exercise.png     # Banner image for Exercise page
└── contact.png      # Banner image for Contact page

Pages Overview
index.html — Home

Welcome message introducing the "Healthier You!" concept
Overview of healthy lifestyle benefits (mood, energy, disease risk, mental clarity)
Navigation buttons to all other pages
External link to CNN Health

food.html — Nutrition Tips

Overview paragraph on balanced eating
Sample daily meal plan (ordered list)
Nutrition table showing calories, protein, carbs, and fat for common foods (Apple, Chicken Breast, Oats)
External link to Healthline

Exercise.html — Fitness & Exercises

Overview paragraph on the benefits of physical activity
Bullet list of exercise categories: Cardio, Strength Training, Flexibility, Balance
External link to Harvard Health

contact.html — Contact / Feedback

Contact form with fields for:

Name and Email
Gender (radio buttons)
Interests (checkboxes: Nutrition, Fitness/Exercise)
Favourite Meal
Message/feedback textarea
Star rating dropdown (Worst → Very Nice)


Submit and Reset buttons


Styling (style.css)
ElementStylebodyBackground: warm cream rgba(249, 238, 210), Font: Gill Sans / Trebuchet MSimgFixed size: 540×350pxbuttonGreen rgba(134, 177, 2), bold, 130×30pxh1, h2Green color, relative positioningaLarge, oblique font style
Additional inline styles are used on food.html (table styling) and contact.html (select sizing, gold highlight).

How to Run
This is a plain HTML/CSS website — no build tools or dependencies required.

Download or clone all files into the same folder.
Make sure the image files (mainbanner.png, food.png, exercise.png, contact.png) are in the same directory.
Open index.html in any modern web browser.


Known Issues / Improvements to Consider

Form has no backend — the contact form does not actually submit data anywhere. A backend or service like Formspree would be needed.
Images are missing from repo — the .png image files are referenced but not included; they need to be added manually.
contact.html has a typo — <textarea placeholder="Feedback or comments""> has a double quote.
Exercise.html is missing </body> closing tag.
"Protein" is misspelled as "Protien" in the table header of food.html.
Navigation is repetitive — the nav buttons are copy-pasted across all pages; a shared component or <nav> element would improve maintainability.
No mobile responsiveness — fixed image widths and absolute positioning may not display well on small screens.


Built With

HTML5
CSS3 (inline + external stylesheet)
No JavaScript frameworks or libraries
