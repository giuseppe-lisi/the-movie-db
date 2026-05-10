# The Movie DB

A simple express+React WebApp made to learn how to leverage these two technologies to make REST APIs integrate with a frontend application. Complete with movie list navigation and the ability to add a user made review

<img width="1362" height="619" alt="Screenshot 2026-05-10 at 19 50 58" src="https://github.com/user-attachments/assets/234fb4e8-99cb-41c4-a1bb-2bac4a84d367" />


## Installation instructions

1. Clone the repo

```
git clone https://github.com/giuseppe-lisi/the-movie-db
```

2. In the express-backend folder, create a .env file, following the directives in the .env.example file to create the specifics of the connection to your database
```
APP_PORT = 3000

DB_HOST="localhost"
DB_PORT=3000
DB_USER="utente-db"
DB_PASS="pw-db"
DB_NAME="schema-db"

FE_URL = "http://localhost:5173"
```

The FE_URL has to match the URL that node will assign you when running the frontend.

2. Navigate to the express-backend folder `cd the-movie-db/express-backend` and install necessary dependencies `npm i`

3. Populate the db with the SQL query in the movies.sql file (you can do this directly within the sql workbench client)

4. cd to the frontend directory `cd ../react-frontend` and run `npm i` to install dependencies and then `npm run dev` to run the frontend

5. Connect to the localhost URL shown in console when running the npm run command to navigate the webapp
