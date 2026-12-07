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

4. Login Credentials
| Role          |    Username    |    Password   |
| ------------- | -------------- | ------------- |
| Admin         | admin1         | 1234          |
| Driver        | driver1        | 1234          |
| Driver        | travis_driver1 | 1234          |
| Driver        | shingo_driver2 | 1234          |
| Customer      | jason_brody    | 1234          |
| Customer      | stephon_singh  | 1234          |
| Customer      | david_straker  | 1234          |
| Customer      | jd             | test1234      |

Customer can create a new account from login screen.

5. HOW TO USE SHEF CAB TAXI BOOKING SYSTEM
-------------------------------------------
Customer
1. Click Create New Account and fill the fields with required information and then you can proceed to login with the new credentials or the credentials we provided in #4.
2. Navigate to Book Ride tab by clicking the button and enter pickup and drop-off location, date and time and proceed to click confirm booking.
3. Navigate to View tab by clicking the button to see your status.
4. Forget your password? Click the Forget Password button on the login screen and enter the required information to set a new one.

Admin
1. Login using credentials in #4
2. Open Assign Drivers to see bookings that are still pending.
3. Double-click a booking, choose a driver and confrim. The booking status changes to confrimed.

Driver
1. Login as a driver account.
2. Open the Assigned trips screen to see your trips and update them.

6. KNOWN LIMITS
Passwords are not hashed.
Only customers can create account
