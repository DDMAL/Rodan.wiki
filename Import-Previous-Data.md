When you want to import old Rodan data, you will have to update the old databases to use the current models. Meaning, you will have to:

- Take down Rodan
- Run `git pull` to the same version you wish to import data into. 
- Run `python manage.py migrate` and fix all errors, hopefully without deleting anything.
- Once you Rodan working again, you can finally dump the database, and load it in the new rodan instance. 
