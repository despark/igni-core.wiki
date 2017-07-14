# Commands
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-new-resource">Create new resource</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-pages-resource">Create Pages resource</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-contacts-page-resource">Create Contacts resource</a>
# Features info
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#image-styles-rebuilding">Image styles rebuilding</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#resetting-passwords">Resetting passwords</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#change-company-logo">Change company logo<a/>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#brute-force-protection">Brute force protection<a/>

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

# Features info
## Image styles rebuilding
You can rebuild image styles using `php artisan igni:images:rebuild` . If you want you can specify which resources to rebuil with `--resources=*` switch.
You can exclude some resources with `--without=*`

## Resetting passwords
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

## Change company logo
You can change the company logo from `config/ignicms.php`.
  ```php
   ...
    // For best performance the image must be with width 234px
    'logo' => 'images/logo.png',
   ...
  ```

## Brute force protection
If someone tries to login with a certain email and makes 5 wrong attempts, this email will be blocked for 15 minutes.