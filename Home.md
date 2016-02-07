Welcome to the collective.redirect wiki!

collective.redirect is used to redirect links on Plone websites to a specific page on the same domain or another domain. This packages can redirect both internal and external links on the Plone websites.

## Installation

Install collective.redirect by adding it to your buildout::

    [buildout]

    ...

    eggs =
        collective.redirect


and then running ``bin/buildout``

## Creating a redirection page.

Visit your Plone website and click on ***Add New / Redirect Page***:
![Add new Redirect Page](http://osoobe.com/images/add-new-menu.PNG)

This will take you to an edit form whereby you can enter the following information:
- The ***title*** of the redirect page.
- The ***body*** of the redirect page.
- The list of ***URLs*** to redirect from.
- The ***submit title*** page.

![Add redirect page](http://osoobe.com/images/add-redirect-page.PNG)

Once you've added the requested information and enabled the redirection. You'll need to publish the redirect page to allow it to work.