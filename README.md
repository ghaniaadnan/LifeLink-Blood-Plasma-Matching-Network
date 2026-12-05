#LifeLink — Blood & Plasma Donor Matching Network
LifeLink is an offline, Python-based academic project that helps coordinate blood and plasma requests between donors, hospitals, and blood banks.

Problem statement
Manual donor coordination can be slow and may involve missed compatibility checks, overlooked donor eligibility rules, and unranked contact lists. LifeLink provides a structured way to evaluate and rank potential matches.

Objectives
Connect donor, hospital, and blood-bank workflows in one application.
Check red-cell and plasma blood-group compatibility.
Apply donor availability and 90-day recovery screening.
Rank eligible donors using a weighted matching score.
Track requests, donation history, inventory, and in-app notifications.
Save application data locally in JSON format.
Methodology and working
Donors, hospitals, and blood banks register through the application.
A hospital creates a request with product type, blood group, quantity, and urgency.
The matching engine checks compatibility and donor eligibility.
Eligible donors are ranked using compatibility, distance, eligibility, and reliability factors.
The application displays matches and manages request/inventory updates.
Application records are saved locally to lifelink_data.json.
The project includes an interactive Tkinter graphical interface and a command-line interface. It uses object-oriented design, custom data structures and algorithms, and local JSON persistence.

Key features
Separate red-cell and plasma compatibility rules.
90-day donor recovery screening.
Weighted donor ranking and distance calculation.
Urgency-based request handling.
Donor, hospital, and blood-bank workflows.
Donation history, inventory management, and in-app notifications.
Matplotlib charts in the desktop GUI.
Local JSON data storage.
Requirements
Python 3.10 or later recommended
Matplotlib
Tkinter is included with many standard Python installations. On some Linux systems, it may need to be installed separately through the operating system's package manager.

Run the project
Download or clone this repository, then open a terminal in the project folder.

Install the required package:

python -m pip install -r requirements.txt
Run the graphical application:

python guiii.py
Run the command-line application:

python mainnn.py
Data and privacy
The repository includes an empty lifelink_data.json file with the required data collections. The application will save records locally in this file as it is used. Do not commit real names, phone numbers, email addresses, addresses, medical information, or passwords. Use fictional test data only.

Scope
LifeLink is an academic demonstration prototype. It is not a medical device and must not be used to make real clinical transfusion decisions. Compatibility and eligibility outputs require review by qualified medical professionals in any real-world setting.
