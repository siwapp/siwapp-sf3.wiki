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
On Debian/Ubuntu-based systems you can install it using the following:

    $ sudo apt-get install wkhtmltopdf

Although the above should work, sometimes the alpha version of wkhtmltopdf
produces better results. You can [download](http://wkhtmltopdf.org/downloads.html)
and try it.

If you are on a shared host you can require the binaries locally [using composer](https://github.com/KnpLabs/snappy#wkhtmltopdf-binary-as-composer-dependencies),
change the `knp_snappy.pdf.binary` path in `app/config/config.yml` to

    "%kernel.root_dir%/../vendor/bin/wkhtmltopdf-amd64"

if you required the 64bit one, or

    "%kernel.root_dir%/../vendor/bin/wkhtmltopdf-i386"

for the 32bit and then upload siwapp to your host.


Thats it!
The siwapp installation should be reachable and working now.
Check `/config.php` or `/web/config.php` to make sure that everything in your
enviroment is ok.
