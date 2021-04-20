# Environment variables
* `NODE_ENV`: environment the application will be run in. When developing, you probably want `development`. When deploying, you probably want `production`. However, this is automatically set when using the Docker compose file of the front-end.
* `PORT`: the port the backend will be reachable on.
* `TYPEORM_CONNECTION`: MySQL server type TypeORM should use. ParelPracht supports `postgres`, `mariadb` and `mysql`. Other databases might work, but first check that all queries in src/helpers/RawQueries.ts can be executed without issues.
* `TYPEORM_HOST`: the host of the database.
* `TYPEORM_PORT`: the port of the database.
* `TYPEORM_DATABASE`: the database name.
* `TYPEORM_USERNAME`: the username to access the database with.
* `TYPEORM_PASSWORD`: the password to access the database with.
* `TYPEORM_SYNCHRONIZE`: whether the tables defined in the backend should be synchronized with the database. You probably want to set this to `true`, but you can do whatever you want!
* `TYPEORM_LOGGING`: whether TypeORM should excessively log to the console. You probably want to set this to `false`.
* `TYPEORM_ENTITIES`: location on disk where all entity definitions are located. The default value works if you do not change everything.
* `TYPEORM_MIGRATIONS`: location on disk where all migrations are located. The default value works if you do not change everything.
* `TYPEORM_SUBSCRIBERS`: location on disk where all subscribers are located. The default value works if you do not change everything.

* `SESSION_SECRET`: used by Express to hash user sessions. Give it a nice, long and maybe a random string.

* `MAIL_HOST`: the host of the mail server.
* `MAIL_HOST`: the port of the mail server.
* `MAIL_HOST`: the username to authenticate with.
* `MAIL_HOST`: the password to authenticate with.
* `MAIL_HOST`: the string that should be put in the "FROM" clause of an email. You can set this to for example `ParelPracht <parelpracht@example.com>`.

* `SERVER_HOST`: the URL of ParelPracht. This URL will be used in all emails with clickable links that ParelPracht will send.

* `DIRECTMAIL_URL`: the location of the DirectMail endpoint.
* `DIRECTMAIL_USERNAME`: basicAuth username for the DirectMail endpoint.
* `DIRECTMAIL_PASSWORD`: basicAuth password for the DirectMail endpoint.
* `DIRECTMAIL_PRODUCT_ID`: product ID of the DirectMail product, e.g. where the pricing table should be applied to. You can find a product's URL by looking it up in the database, or by simply looking at the ID in the URL when opening the product in the front-end.