# ACL

Access controls are inherited from each individual module.

### Assigning roles to a user

To accomplish this globally across all modules you can either use a base class or events

```php
protected function __construct() {
  if ($this->hasAccount()) {
    $this->addRole('user');
  } else {
    $this->addRole('anonymous');
  }
}
```

### Attaching ACL to a module

ACL's are very basic and just assign groups to each individual methods.

```php
public function acl() {
  return array(
    'loginGet' => array('anonymous'),
    'logoutGet' => array('user')
  );
}
```