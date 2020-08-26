***
NOTE: TestModule contains my personal add on modules. This test guide is for mod_tracker.

Description: This module will be used for keeping track of OSI's private and public modules through tracking all fields listed below. 
Note:Each record will need to be manually created.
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


* After cloning the repository and running odoo-bin with the path directory
Example: 
**$python3 odoo-bin --addons-path=addons,TestModule/**
* Setup a database and install the module tracker app with demo data.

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

