# Routing

The modularity of phpforge is designed heavily around the concept of reflection.

Because of this we can iterate each module class hierarchy, mapping and executing methods without having to instantiate the object and it's constructor.

This may seem like overkill, however reflection is also a key concept for event and hook functions.

Note: It's a requirement that all modules outside composers ./vendor contain an autoload_classmap.php, for composer based modules this can be built from ``composer dump-autoload -o``


## Default routing

By default routing is built from module class structures and their action methods.

* Note: Action methods prepend the requested HTTP method (Get, Post, Update, Delete) that relate to them.

### Module example

```php
class Main extends Forge\Application\Module {
  public function mainGet() {

  }
}
```

Will match the following routes

* Note: The default module will assign / to the default action method (method named after the class using the HTTP method Get), so in the above class / would default to \Main::mainGet()


## Custom routing

Custom routes are mapped from a routes() method within a module class to an already existing default route

* Note: Custom routes can include regular expressions with named groups being mapped to a request parameter.

### Custom routing example

```php
class Main extends Forge\Application\Module {
  public function routes() {
    return array(
      'get' => array(
        '/uuid/(?[a-z0-9]{8}-[a-z0-9]{4}-[a-z0-9]{4}-[a-z0-9]{4}-[a-z0-9]{12})' => '/main/uuid',
      ),
    );
  }

  public function uuidGet() {
    $uuid = $this->getRequest()->getParam('uuid');
  }

  public function mainGet() {

  }
}
```

* Note: You are not required to append your base URI.


## Menu routing

Menu's also include an ability to append a custom route to a default route, which will modify the menu item to link to the custom URL instead of the default route.

* Note: Menu routes can include regular expressions with named groups being mapped to a request parameter.

### Menu routing example pointing /help to /main/help

```php
class Main extends Forge\Application\Module {

  public function menus() {
    $menu = new Menu('Menu', array(
      'menus' => new Menu('Help', array(),  $this->getBaseUri() . '/help', '/main/help'),
    ));
    return array('top' => array('help' => $menu));
  }

  public function helpGet() {

  }

  public function mainGet() {

  }
}
```

* Note: This will route requests to ``/help`` to route ``/main/help`` which is represented by ``\Main::helpGet()``