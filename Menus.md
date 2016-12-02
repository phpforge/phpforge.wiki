# Menus

Menu items are inherited from all modules with method menus() using reflection.

Any module can implement menus() for other modules.

```php
  public function menus() {
    $menu = new Menu('Menu', array(
      'menus' => new Menu('Help', array(),  $this->getBaseUri() . '/help', '/main/help'),
    ));
    return array('navbar' => array('help' => $menu));
  }
```

The application framework will filter out menu items based off ACL rules prior to passing the final menu as an array to the theme.

At the current point in time the theme itself has to iterate the menu hierarchy itself.

Ultimately you can assign multiple menu structures, for example the default theme thats comes with the following

```phtml
<ul class="nav navbar-nav ">
  <?php echo key_exists('navbar', $menus) ? getMenu($menus['navbar']) : ''; ?>
</ul>
<ul class="nav navbar-nav navbar-right">
  <?php echo key_exists('navbarRight', $menus) ? getMenu($menus['navbarRight']) : ''; ?>
</ul>
```