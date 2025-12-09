## REGISTRATION:
<img width="1371" height="584" alt="Screenshot 2025-12-08 195927" src="https://github.com/user-attachments/assets/a481c77c-a131-4697-b518-0fd19bf967ac" />
<img width="813" height="706" alt="Screenshot 2025-12-08 195905" src="https://github.com/user-attachments/assets/c223da9f-bfc6-44e2-8540-627fbdc5fc11" />
<img width="750" height="668" alt="Screenshot 2025-12-08 195844" src="https://github.com/user-attachments/assets/19e3bab2-5077-462c-bf31-c89bdfccf5e3" />
***
This is our registration code from api.py in the app folder under website.

Starting between lines 462 - 470, these are our requests from the website that we use to fill in our table when a user registers. Lines 473, 474 and 475 ensure that everything is properly filled out prior to sign up. Lines 478 - 501 are dedicated to our "shelterOwner" option, where a user fills out more information, such as "Shelter Name", "Shelter Email" and so on. Lines 504 - 554 are used if the account type is "owner", and each request we asked for prior in our "shelterOwner" option are now added to the Shelter table.  Lines 556 - 577 create the individual's login and account tables by taking the rest of the information we had asked for before and implementing them into the required fields. 

_____________________________________________________________________________________________________________

## LOGIN:
<img width="621" height="448" alt="Screenshot 2025-12-08 201549" src="https://github.com/user-attachments/assets/35f25f72-5dce-4645-b018-ceb8ea06f43a" />
<img width="708" height="611" alt="Screenshot 2025-12-08 201513" src="https://github.com/user-attachments/assets/5ceff507-bf1a-4980-a58e-9c6d19957d76" />
***
This is our login code from api.py in the app folder under website.

Continuing on with our login, lines 587 - 620 gets the requested username and password, searches for each in the table, logs the user in if the information matches, and finally redirects them to either the shelter section or the owner section. Lines 632 - 647 are the shelter's account, where they are directed to their shelter page. Lines 650 - 657 are the owner's account redirect, where it also takes them to their shelter's home page. 

_____________________________________________________________________________________________________________

## AUTO LOGOUT:
<img width="628" height="332" alt="Screenshot 2025-12-08 202247" src="https://github.com/user-attachments/assets/95b24a33-6e87-48ce-8885-d05b78cdc343" />
***
This is our logout code from api.py in the app folder under website.

Finally, we have our auto logout feature. Lines 663 and 664 ensures the user is logged in before attempting to begin the process. Lines 667 - 674 keep the last and current times correct by updating the timestamp when the user is active. Lines 677 - 680 are used if the current time minus the last activity time is more than a certain amount of seconds, then redirects them to the login page, where they have to log back in to access their account.  

