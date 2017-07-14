# 1. Commands
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-new-resource">Create new resource</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-pages-resource">Create Pages resource</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-contacts-page-resource">Create Contacts resource</a>
# 2. Image styles rebuilding
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#how-to">How to</a>
# 3. Resetting passwords
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#how-to-1">How to</a>

***


# Commands
## Create new resource
Use the command `php artisan igni:make:resource` to create all necessary files for manipulating resources. You should specify the resource name (in title case).

**Example**

  ```
    php artisan igni:make:resource "Blog Post"
  ```
## Create Pages resource
Use the command `php artisan igni:make:pages` to create all necessary files for manipulating a Pages resource. With this command only, you can start building your pages for the new awesome site!

**Example**

  ```
    php artisan igni:make:pages
  ```
## Create Contacts page resource
If you want a command for creating a Contacts page resource, you should add our extension to IgniCMS. You can find full information about it <a href="https://github.com/despark/igni-contact-us">here</a>.

# Image styles rebuilding
## How to
You can rebuild image styles using `php artisan igni:images:rebuild` . If you want you can specify which resources to rebuil with `--resources=*` switch.
You can exclude some resources with `--without=*`

# Resetting passwords
## How to
In order to use the reset password function, you must fill up the MAIL and APP settings in your `.env` file or modify your default ones in `config/app.php` and `config/mail.php`.

```
    ...
    APP_NAME=IgniCMS
    APP_URL=http://my-site-url.com
    ...
    MAIL_DRIVER=smtp
    MAIL_HOST=smtp.mailtrap.io
    MAIL_PORT=2525
    MAIL_USERNAME=
    MAIL_PASSWORD=
    MAIL_FROM_ADDRESS=no-reply@ignicms.com
    MAIL_FROM_NAME=IgniCMS
```
By modifying your APP_URL, the email sent to the user will be working as expecred!
If you want to change your email's template, you can find out how at <a href="https://laravel.com/docs/5.4/mail#customizing-the-components">Laravel's website</a>.