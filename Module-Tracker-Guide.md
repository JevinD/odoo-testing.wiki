***
### Description
This module will be used for keeping track of OSI's private and public modules through tracking all fields listed below. 
Note: Each record will need to be manually created.
* Name: **REQUIRED**
* Module type
* Customers
* Projects
* Summary
* Odoo Versions supported
* GitHub Repo URL
* Release Date. 
* Designers
* Developers/Contributors
* Dependencies
* Special Circumstances
* Primary Category
* Additional categories 

### Instructions
1.  After cloning the repository and running odoo-bin with the path directory
Example: 
**$python3 odoo-bin --addons-path=addons,TestModule/ -i mod_tracker**
1. Setup a database and install the module tracker app with demo data.

### Rules
1. SQL rule-Names must be unique for module name, categories, dependencies and versions
1. constraint rule- If project is selected the customer will automatically be selected. Changes can be made after this auto-fill is completed
1. constraint rule- Primary designer/developer can not be added to additional contributors or vice versa.
1. constrain rule- Primary category can not be added to additional categories or vice versa.
1. No create/edits to fields are allow when entered in to form view.

### Features
1. Chatter Tracks changes made to the form view.
1. Primary developer/designer/contributors are recorded under their respective employee form view notebook.
1. Customer and Project have similar form view notebook tabs which contain the module that they have been associated with.
1. There are 2 users regular access users and managers. Managers must be toggle in the user's settings by clicking the checkbox.
1. Regular users have access to all SQL options but Delete. Managers have full access rights.
1. On deletion of a configured setting the content will be wiped from the records containing them.

### Test Cases
1. Create a module record this will require a name.
1. Attempt to Delete module. (user should not be able to delete)
1. Go to user settings and toggle module manager. 
1. Refresh page and go back to module tracker and delete record( should be able to delete record with new access rights)
1. access created module record and set primary designer and contributors to the same name.( This will trigger an error on save)
1. discard and try setting the primary developer as the same name as one of the contributors(will trigger similar error)
1. Attempt same concept with primary category and additional categories.
1. go to employee page and select abigail and navigate to the module tracker page. (this will display all modules that she is apart of and what she has done for those modules (develop,design,contribute).
