Visible Error-Based SQL Injection (Oracle) – PortSwigger Lab
🎯 Lab Goal
The objective of this lab was to exploit a visible error-based SQL injection vulnerability in order to retrieve the password of the administrator user and log in successfully.
The injection point was located in the TrackingId cookie.
The backend database was Oracle.
🔍 Initial Discovery
While testing the application, I noticed that the TrackingId cookie value was being used in a SQL query similar to:
SQL
SELECT * FROM tracking WHERE id = '<TrackingId>'
By inserting a single quote (') into the cookie, the application returned a database error.
This confirmed:
The input was not sanitized
Errors were being reflected in the response
The backend was likely Oracle (based on error formatting)
At this point, I knew this was exploitable.
🧠 Strategy
Since query results were not directly visible, but error messages were, I decided to use an error-based extraction method.
The idea was simple:
Close the original string.
Inject a subquery to retrieve the administrator password.
Force Oracle to convert the password (a string) into a number.
Trigger a type conversion error.
Extract the password from the error message.
💥 Final Working Payload
Http
Cookie: TrackingId=81o1AQLpZxsRRC0l' AND 1=CAST((SELECT password FROM users WHERE username='administrator') AS NUMBER)-- -; session=<session-value>
Why This Works
' closes the original string.
AND introduces a new condition.
The subquery retrieves the administrator's password.
CAST(... AS NUMBER) forces Oracle to convert the password to a number.
Since the password is not numeric, Oracle throws:

ORA-01722: invalid number: <administrator_password>
The password appears inside the error message.
Once extracted, I logged in as administrator and successfully solved the lab.

