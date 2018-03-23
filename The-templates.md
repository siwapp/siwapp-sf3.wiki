All siwapp templates can be overriden.
For example, to override the invoice print one, copy
`src/Siwapp/InvoiceBundle/Resources/views/Invoice/print.html.twig` to `app/Resources/SiwappInvoiceBundle/views/Invoice/print.html.twig` and then clear the
cache:

    $ php bin/console cache:clear --env=prod

The above applies to [any template](https://symfony.com/doc/3.4/templating.html),
(probably the print and email ones are those that you are more insterested to).