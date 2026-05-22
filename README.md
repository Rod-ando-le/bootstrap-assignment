📦 Bootstrap Assignment — Responsive Web Page
A fully responsive web page built with HTML5, CSS3, and Bootstrap 5 as part of a web development assignment. No frameworks like React or Vue — pure HTML and CSS with Bootstrap loaded via CDN.

🚀 Live Preview
Open index.html directly in your browser — no server required.

📁 Project Structure
bootstrap-assignment/
├── index.html # Main HTML file (all 4 parts)
├── styles.css # Custom CSS overrides
└── README.md # Project documentation

✅ Features / Assignment Parts
Part 1 — Registration Form

Fields: First Name, Last Name, Email, Password, Terms checkbox
First Name & Last Name displayed side-by-side using Bootstrap grid (col-sm-6)
Email and Password marked as required with Bootstrap validation feedback
Submit button styled with btn-success

Part 2 — Data Table

Bootstrap table with striped (table-striped) and hoverable (table-hover) rows
Hard-coded sample user data (5 users)
Wrapped in table-responsive div for horizontal scrolling on small screens
Status column uses Bootstrap badges (Active / Pending / Inactive)

Part 3 — Images & Buttons

Hero image using img-fluid inside container-fluid — stretches full width
Circular profile image using rounded-circle
Button 1 — visible on all screen sizes (btn btn-primary)
Button 2 — hidden on small screens, visible on md+ (d-none d-md-block)

Part 4 — Responsive Navbar

Links to Home, About, and Contact sections (smooth scroll)
Collapses into a hamburger menu on screens smaller than md (768px)
Styled with navbar-dark, bg-dark, sticky-top, and shadow

🛠️ Technologies Used
TechnologyVersionPurposeHTML5—Page structureCSS3—Custom stylesBootstrap5.3.3UI components & layout
Bootstrap is loaded via CDN — no installation needed.

🖥️ How to Run

Clone or download this repository
Make sure index.html and styles.css are in the same folder
Open index.html in any modern browser

bash# If you have Git installed:
git clone https://github.com/YOUR_USERNAME/bootstrap-assignment.git
cd bootstrap-assignment

# Then open index.html in your browser

📱 Responsive Behavior
Screen SizeNavbarName FieldsHidden Buttonxs / sm (< 768px)☰ HamburgerStackedHiddenmd+ (≥ 768px)Full linksSide-by-sideVisible

📸 Screenshot

![Responsive](image.png)
![Live Server](image-1.png)
