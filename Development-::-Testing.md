#### Installation
Install dependencies

    $ npm install

#### Database
Install Postgres

    https://postgresapp.com/

Create database

    $ createdb kjpa_test

#### Setup
Set environment and build database

    $ export NODE_ENV=development && npm run db-init

#### Test
    $ export NODE_ENV=development && npm run db-init && npm run test

