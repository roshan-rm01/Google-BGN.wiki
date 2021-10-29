Welcome to the Google-BGN wiki!


For the backend application structure, we are going to:

- Setup the application and the database.
- Build models for bio data and other information we'll be storing into the database
- Build the routes for Job Seekers and Organisation registrations and sign-in.
- Build the routes for adding biodata for both organizations and job seekers.
- Build routes that interact with the database:
  We can use any of the following:
  - Firebase
  - MongoDB (@Youngestdev is familiar with this and uses it a lot )
  - MySQL/Postgres 
- Build a route to retrieve a job info
- Build a route to retrieve jobs based on a selected skillset
- Build a route to show jobs based on the job seeker's skills: probably on the homepage after the user has signed in.
- Secure routes.


## Development Process

Clone the repository and create a branch to work on your features. These changes will be subjected to peer review ( PR ) before merging into main.


In the backend folder, create your own virtual environment:

```console
$ pythom3 -m venv venv
```

Run the application:

```console
$ python main.py
```

The command above starts the application and it reloads automatically so your changes are refreshed immediately.

## Application Folder Structure

Backend
  + Routes
    + Applicant
       - route.py
    + Organisation
       - route.py
    + router.py
  + Models
    + Applicant
      - model.py
    + Organisation
      - model.py
  + Database
    + Applicant
      - database.py
    + Organisation
      - database.py
    + connector.py
    + database_methods.py
  + Utilities
    - ...
  + main.py
  + requirements.txt
  + .gitignore
