# Commands
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-new-resource">Create new resource</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-pages-resource">Create Pages resource</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#create-contacts-page-resource">Create Contacts resource</a>
# Features info
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#image-styles-rebuilding">Image styles rebuilding</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#resetting-passwords">Resetting passwords</a>
* <a href="https://github.com/despark/igni-core/wiki/IgniCMS-Wiki#localization">Localization</a>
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

## Localization
IgniCMS comes out of the box with localization. Here is how to set it up:

**Example**
> config/ignicms.php
```php
   ...
    'languages' => [
        // Add languages that you will use in your app.
        [
            'locale' => 'en',
            'name' => 'English',
        ],
        [
            'locale' => 'de',
            'name' => 'Deutsche',
        ],
        [
            'locale' => 'fr',
            'name' => 'Français',
        ],
    ],
   ...
  ```
> database/migrations/create_articles_table.php

  ```php
   ...
    /**
     * Run the migrations.
     *
     * @return void
     */    
    public function up()
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->increments('id');
            $table->string('url');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('articles');
    }
   ...
  ```
> database/migrations/create_articles_i18n_table.php

  ```php
   ...
    /**
     * Run the migrations.
     *
     * @return void
     */    
    public function up()
    {
        Schema::create('articles_i18n', function (Blueprint $table) {
            $table->increments('id');
            $table->unsignedInteger('parent_id');
            $table->string('locale');
            $table->string('title');
            $table->text('content')->nullable();
            $table->timestamps();

            $table->foreign('parent_id')
                   ->references('id')
                   ->on('articles')
                   ->onDelete('cascade')
                   ->onUpdate('cascade');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('articles_i18n');
    }
   ...
  ```
> App\Models\Article.php

  ```php
   ...    
    use Despark\Cms\Models\AdminModel;
    use Despark\LaravelDbLocalization\Contracts\Translatable;
    use Despark\LaravelDbLocalization\Traits\HasTranslation;

    class Article extends AdminModel implements Translatable
    {
        use HasTranslation;

        protected $table = 'articles';

        protected $translatable = [
            'title',
            'content',
        ];

        protected $fillable = [
            'title',
            'content',
            'url',
        ];

        protected $rules = [
            'title' => 'required',
            'content' => 'required',
            'url' => 'required',
        ];

        protected $identifier = 'articles';
     }
   ...
  ```

> App\Http\Controllers\Admin\ArticlesController.php

   ```php
   ...    
    use Despark\Cms\Http\Controllers\AdminController;

    class ArticlesController extends AdminController
    {
    }
   ...
  ```
> config\entities\articles.php
```php
   return [
        'name' => 'Articles',
        'description' => 'Articles resource',
        'model' => App\Models\Article::class,
        'controller' => App\Http\Controllers\Admin\ArticlesController::class,
        'adminColumns' => [
            'title' => 'translation.title',
            'created at' => 'created_at',
        ],
        'actions' => ['edit', 'create', 'destroy'],
        'adminFormFields' => [
            'title' => [
                'type' => 'text',
                'label' => 'Title',
            ],
            'content' => [
                'type' => 'textarea',
                'label' => 'Content',
            ],
            'url' => [
                'type' => 'text',
                'label' => 'Url',
            ],
        ],
        'adminMenu' => [
            'articles' => [
                'name' => 'Articles',
                'iconClass' => 'fa-newspaper-o',
                'link' => 'articles.index',
            ],
        ],
    ];
  ```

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