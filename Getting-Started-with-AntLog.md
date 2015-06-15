## Admin Account ##
AntLog ships with a default administrator (event organiser) account.  
Username: _admin_  
Password: _admin_  

The password can be changed by clicking the _reset password_ link on the login page. Since AntLog is designed to be run on a local server without the ability to send email the password reset link is stored in a file. The file will be stored in `C:\xampp\antlog\runtime\username-password-reset.txt` (where "username" is replaced by the name of the user requesting the password reset).

## User Accounts ##
User accounts are teams in the context of an AWS. Each team (user) can be created by a straightforward sign-up form. Robots can only be added to an existing team, so it's important that all teams are created. To ease future integration with the RobotWars101 forum it is suggested that the username selected is the same as the user's forum name. Each user account includes a separate team name.

## Robots ##
Robots can be created by the administrator or by teams themselves. The administrator can create robots for any team but each team can only create their own robots. 