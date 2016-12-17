Make sure you have [composer](https://getcomposer.org/) installed.
Then run the following (it will ask you for database info, so make sure you have one ready):

    $ composer create-project --stability=dev siwapp/siwapp-sf3 my_siwapp; cd my_siwapp

Then you can dump the assets:

    $ php bin/console assetic:dump --env=prod

Creating the database schema:

    $ php bin/console doctrine:schema:create

Creating the first (admin) user:

    $ php bin/console fos:user:create admin mail@example.com 1234 --super-admin

Make sure that the `var/` and `web/uploads` folders are writable by the webserver:

    $ sudo chown www-data:www-data -R var/
    $ sudo chown www-data:www-data -R web/uploads

or check [this](https://symfony.com/doc/current/book/installation.html#book-installation-permissions).

Finally, you need [wkhtmltopdf](http://wkhtmltopdf.org/) installed for PDF generation
to work.
See [here](https://github.com/siwapp/siwapp-sf3/wiki/wkhtmltopdf) for installation instructions.


Thats it!
The siwapp installation should be reachable and working now.
Check `/config.php` or `/web/config.php` to make sure that everything in your
enviroment is ok.
