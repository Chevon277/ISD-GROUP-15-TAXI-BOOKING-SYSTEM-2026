# ISD-GROUP-15-TAXI-BOOKING-SYSTEM-2026
1. REQUIREMENTS
--------------
-Windows or MacOS with Python 3.13
-MySQL Server running on local host
-Python packages:
pip install PyQt6 mysql-connector-python

2. FILES
--------------
run.py
login.py
signup.py
common.py
admin.py
driver.py
database.py
test_db.py
Login.ui
SignUp.ui
admin-home.ui
admin-assigndriver.ui
customer-home.ui
customer-booking.ui
customer-viewbooking.ui
driver-home.ui
driver-assignedtrips.ui
Man track taxi driver cab on tablet map.jpg
Shef-Cab Taxi App Badge.png
shef-cab.qss

3. SETUP
Step 1. Create the database
Open "taxi_booking_db.sql" using your MySQL tool for example MySQL Workbench or DBX Home and run the whole script.

Step 2. Check the connection settings
Open database.py and check these below matches:

    "host": "localhost",
    "database": "taxi_booking_db",
    "user": "root",
    "password": "mysql"
Change these if your MySQL setup is different.

Step 3. Once completed the previous steps you are free to run the app with run.py

5. Login Credentials
| Role          | Username      | Password      |
| ------------- | ------------- | ------------- |
| Admin         | admin1        | 1234          |
| Driver        | driver1       | 1234          |
| Driver        | travis_driver1| 1234          |
| Driver        | shingo_driver2| 1234          |
| Customer      | jason_brody   | 1234          |
| Customer      | stephon_singh | 1234          |
| Customer      | david_straker | 1234          |
| Customer      | jd            | test1234      |

Customer can create a new account from login screen.
