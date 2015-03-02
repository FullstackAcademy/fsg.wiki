# Express application

The code generated for the server application is fairly lean. You will find the meat of it exists to implement the Mongoose User model or handling different authentication strategies. Otherwise, it is comprised of few things.

The Express application begins its definition in the file `/server/app/index.js`. It uses the following third-party middleware:

## [serve-favicon](https://github.com/expressjs/serve-favicon)

If the request URL is /favicon.ico, serve up the favicon.

## [cookie-parser](https://github.com/expressjs/cookie-parser)

Parses the cookie string included in requests and places an object on `req.cookies`.

## [body-parser](https://github.com/expressjs/body-parser)

Parses any request body attached to a `POST` or `PUT` request and places it on `req.body`.

## [express-session](https://github.com/expressjs/session)

Creates and reads session cookies for user identification between requests. Places information on `req.session`. It uses [connect-mongo](https://github.com/kcbanner/connect-mongo) to persist session information.

## [passport](https://github.com/jaredhanson/passport)

Used for authenticating and controlling authorization in routing. Also used are the [passport-twitter](https://github.com/jaredhanson/passport-twitter), [passport-facebook](https://github.com/jaredhanson/passport-facebook), [passport-google-oauth](https://github.com/jaredhanson/passport-google-oauth) authentication strategies.


# MongoDB and Mongoose

In the program's database initialization ([server/db/index.js](https://github.com/FullstackAcademy/fsg/blob/master/generated/server/db/index.js)), a connection is established to a MongoDB database running on port 27017. The database URI comes from the environment configuration.

Generated also is a simple `User` model that has an `email` field and other fields for basic authentication (`password`/`salt`, `google.id`, `facebook.id`, etc). This model is registered in ([server/db/index.js](https://github.com/FullstackAcademy/fsg/blob/master/generated/server/db/index.js)) and used throughout the server application by referencing the registered model (`mongoose.model('User')`). This is the recommended way of working with Mongoose models, as opposed to `require`ing the file itself by location.

# Socket.io

A very simple [socket.io](https://github.com/Automattic/socket.io/) integration is established in [server/io/index.js](https://github.com/FullstackAcademy/fsg/blob/master/generated/server/io/index.js). This gets attached to our http server created in [server/start.js](https://github.com/FullstackAcademy/fsg/blob/master/generated/server/start.js). In later pages, we will quickly go over how the browser application connects to the websocket.