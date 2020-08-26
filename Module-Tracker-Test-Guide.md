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


After cloning the repository and running odoo-bin with the path directory
Example: 
**$python3 odoo-bin --addons-path=addons,TestModule/**
Setup a database and install the module tracker app with demo data.

Unique module name test
* Step 1: Open up Module Tracker app and click on create.
* Step 2: Enter a module name and save. 
* Step 3: Create another record with the same name and you should be prompted with The Module Name must be unique.

