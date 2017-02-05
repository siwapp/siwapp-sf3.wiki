### From v0.4.x to v1.0.*

Replace the DB_* values with the one of your old database and then run:

    $ php bin/console siwapp:upgrade-db:0.4-1.0 DB_DRIVER DB_USER DB_PASSWORD DB_NAME
### From v1.0.* to v1.0.*

Download the new release, extract its content, then replace the old `/src` folder in your server, with the new one.