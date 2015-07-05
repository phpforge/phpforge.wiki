## Themes

Themes can be created inside web/themes consisting of a layout.phtml template and any local js/css/img.

The layout inherits the following:

* $config - Full configuration from the application
* $request - The current request which includes the route and module
* $application - The full application (list of all modules, all routes)
* $view - Current rendered view
* $menus - array of menu's inherited from hook function menu
* $themeDir - Theme directory
* $themeUrl - Theme url
* $headers - Array of string to be applied to the header
* $footers - Array of string to be applied to the footer

Please note the $request contains the current route

The route contains additional information about the matching route, including the module, it's method and any key value pairs from the url

    Forge\Application\Request Object
    (
        [route:protected] => Forge\Application\Route Object
            (
                [class:protected] => Main
                [method:protected] => Main
                [urls:protected] => Array
                    (
                        [0] => /
                        [1] => /main
                        [2] => /main/main
                    )
                [module:protected] => 
            )
        [url:protected] => /main/key1/value1/key2/value2
        [routeUrl:protected] => /main
        [params:protected] => Array
            (
                [key1] => value1
                [key2] => value2
            )
    )