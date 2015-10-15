## Global Events

Global events are triggered to all loaded modules whether it's the requested module or not

This allows bootstrapping, giving a module the ability change base configuration such as default module or to change the default theme.

All global event methods precede with /^global/

The first character after global must be an uppercase, Example:

    public function globalInit() {

    }

List of application global events

* config - Used to bootstrap default configuration (Example, Change default module or theme)
* init - Can be used to call global hook functions even if this module was not the requested module

## Events

Application events will be triggered to the requested module only

All event methods precede with /^event/

The first character after event must be an uppercase, Example:

    public function hookInit() {

    }

List of application events

* init
* request
* route
* preMethod
* postMethod
* preView
* postView
* preLayout
* postLayout
* preRender
* postRender

## Custom Events

Modules have the flexibility to interact with each other using hook functions

These can only be executed by the module class from the current route or from global events (Excluding global event config)

To create a hook function it only needs to exist within the class, with the name matching /^hook/

The first character after hook must be an uppercase, Example:

    public function hookAuthenticate() {

    }

To execute a hook function call it without the preceding hook, Example:

    $this->callHook('Authenticate');