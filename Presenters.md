If you extend your models (i. e. entities and value objects) by

* `ProAI\Datamapper\Support\AggregateRoot`,
* `ProAI\Datamapper\Support\Entity` or
* `ProAI\Datamapper\Support\ValueObject`

your model is presentable and you can use the built-in presenter.

You can use the `$hidden` and `$visible` variables to hide or show attributes from presentation (same as in Eloquent, see example).

All presentable models are automatically converted to presenters for views. If you want to get the presenter of a model manually you can use `$model->getPresenter()`.

Also you can define methods in a presenter to define or update attributes only for presentation. So if you define a method `fullName()` for a `User` model, you can access this method in a view via $user->fullName().

### Serialization

Presentable models can also be converted to an array or to json. Use `$model->toArray()` or `$model->toJson()` to do this. The attributes are converted to snake case in arrays/json, so you can access for example `$model->firstName` as `$model['first_name']` after array conversion.

For AJAX responses the models will be converted automatically to json.

### Commands

* Use `presenter:register` to register all presenters that have the `@Presenter` annotation.
* Use `presenter:clear` to clear the registered presenters file.

### Example

```php
<?php

namespace Acme\Presenters;

use ProAI\Datamapper\Annotations as DM;
use ProAI\Datamapper\Support\Presenter;
use Illuminate\Contracts\Auth\Guard;

/**
 * @DM\Presenter(class="Acme\Models\User")
 */
class UserPresenter extends Presenter
{
    public function __construct(Guard $auth)
    {
        $this->hidden = ['password'];

        $this->auth = $auth;
    }

    public function fullName()
    {
        return $this->model->firstName() . ' ' . $this->model->lastName();
    }

    public function isLoggedInUser()
    {
        return $this->model->id() == $this->auth->user()->id();
    }
}
```