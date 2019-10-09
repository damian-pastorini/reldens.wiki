Alright! 

Here are the steps to run the project with the new NPM-ready branch:

https://github.com/damian-pastorini/reldens/tree/v4.0.0-npm-setup-v1

The steps will be:

1. Clone the project and checkout the `v4.0.0.0-npm-setup-v1` branch.
2. Get into the project folder and run `$ npm link`, this command will make the project available as if it was really installed using NPM.
3. Get out of the cloned project folder and create a new folder anywhere outside (I've called it "my-first-npm-test"), so in my case my test structure ended up like:
```
/my-first-reldens-test
/my-first-reldens-test/reldens-cloned > this is the repository cloned folder
/my-first-reldens-test/my-first-npm-test
```

4. Get into the `my-first-npm-test` folder, and run `$ npm link reldens`, which will put reldens available.
5. Create a simple index.js file, and put the following:
```
// required the module:
const ReldensServer = require('reldens');
// create a server instance passing the current root:
let appServer = new ReldensServer({projectRoot: __dirname, installSkeleton: true});
// setup as you need:
appServer.events.on('serverConfigFeaturesReady', (serverManager, configProcessor) => {
    console.log('INFO - Events test serverConfigFeaturesReady success!');
    // console.log(serverManager, configProcessor);
});
// run the server!
console.log('Server starting...');
appServer.start().then(() => {
    console.log('INFO - SERVER UP AND RUNNING!');
}).catch((err) => {
    console.log('ERROR - Server error:', err);
});
```

6. Create a package.json file like:
```
{
    "name": "reldens-test",
    "version": "0.1.0",
    "description": "Reldens - Test",
    "main": "index.js",
    "scripts": {
        "start": "node ."
    },
    "engines": {
        "node": "10.15.1"
    },
    "author": "XXXXXX",
    "license": "MIT",
    "dependencies": {
        "reldens": "^4.0.0"
    }
}
```

7. You need to prepare the database, so you can get the full SQL file from:

`node_modules/reldens/migrations/production/reldens-install-v4.0.0.sql`

Or you can give it a try to Knex migrations `IMPORTANT: I've been having some issues trying the following using knex so if you can just deploy the SQL install file that will be easier for you`:

Copy the `knexfile.js.sample` from `node_modules/reldens/knexfile.js.sample` into your project root folder as `/knexfile.js`, and run `$ npm install knex && npm install mysql` and after install Knex then run `$ knex migrate:up --env production`

8. Setup your `.env` file, you can copy the sample one from `./node_modules/reldens/.env.sample`.

9. Run `$ npm start`

FINALLY! That should be all! I'm just realizing what a mess I did because NPM, in any case most of these steps can be really simplified by using some scripts, but for now, this is what I've got.