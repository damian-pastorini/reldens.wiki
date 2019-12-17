Since v4.x we migrated all the storage management to be done by [Objection JS](https://vincit.github.io/objection.js/) which is based on [Knex JS](http://knexjs.org).

Because of that we were able to replace the old `db-migrate` implementation by [Knex Migrations](http://knexjs.org/#Migrations).

In order to install the database now you have two options:

1 - Import the installation SQL file directly in your database (using any client or 3rd party app). You will find the installation file in the project root /migrations/production/reldens-install-v4.0.0.sql.

2 - Use Knex:

Make sure you have it globally:

`$ npm install knex -g`

And then run the migration command: 

`$ npm run install-db`

### IMPORTANT:
If you have any issues with this version please ping me on Discord, it could be related to missing configurations in the database for which I can provide a new dump, or it could be related to the Parcel-Babel fixes (since async/await is been used now in the client side classes and we need Pollyfill to make it work).
