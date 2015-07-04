## Events

Application events will be triggered to the requested module

All event methods precede with /^event/

The first character after event must be an uppercase, followed by all lower case, Example:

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

These can only be executed by the module class from the current route

To create a hook function it only needs to exist within the class, with the name matching /^hook/

The first character after hook must be an uppercase, followed by all lower case, Example:

    public function hookAuthenticate() {

    }

To execute a hook function call it without the preceding hook, Example:

    $this->callHook('Authenticate');