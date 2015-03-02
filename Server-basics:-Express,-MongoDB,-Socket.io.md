The code generated for the server application is fairly lean. You will find the meat of it exists to implement the Mongoose User model or handling different authentication strategies. Otherwise, it is comprised of few things.

The Express application begins its definition in the file `/server/app/index.js`. It uses the following third-party middleware:

## [serve-favicon](https://github.com/expressjs/serve-favicon)

If the request URL is /favicon.ico, serve up the favicon. [Reference](https://github.com/FullstackAcademy/fsg/blob/master/generated/server/app/configure/static-middleware.js#L13)

[cookie-parser](https://github.com/expressjs/cookie-parser)
[body-parser](https://github.com/expressjs/body-parser)
[express-session](https://github.com/expressjs/session)

