## Requirements List
### General Site Requirements
* Location for each item (city,state)
* Login/Logout
* Staff Registration
* Admin rights
* Show add dates for items
* Basic Search, Advanced Search
* Sorting searches
### User Right
* Admin Rights
1. Create/Delete Staff accounts
2. Same right of employees
3. Employee change notifications
* Employee Rights
1. Add/Edit/Remove items (Notify s admin?)
2. Password reset 
* Customer Rights
1. View rights only, NO WRITE
2. Notifications??? (Watch list, Item bought, etc...) 

### Models
* User Attributes
1. Devise defaults (email, password)

* Employee
1. Username (admin defined, uniform)

* Admin
1. Username (self-defined)

* Items Attributes
1. Name
2. Item Description
3. Quality (New, Like New, Very Good, Acceptable, Poor)
4. Quality in-depth description
5. Price, Price range
6. Location (of store where item is)
7. Picture(s) (own tables?)
8. Category (Ask unc?)
9. Sub-Category (Come up with after we ask unc?)
10. Timestamps