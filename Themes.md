## Themes

Themes can be created inside web/themes consisting of a layout.phtml template and any local js/css/img.

The layout inherits the following:

* $config - Full configuration from the application
* $request - The current request which includes the route and module
* $application - The full application (list of all modules, all routes)
* $content - Current rendered view (the body)
* $theme - Theme meta data
* $headers - Array of string to be applied to the header
* $footers - Array of string to be applied to the footer

Please note the $request contains the current route

The route contains additional information about the matching route, including the module, it's method and any key value pairs from the url

	Forge\Application\Request Object
	(
		[route:protected] => Forge\Application\Route Object
			(
				[class:protected] => Main
				[method:protected] => main
				[urls:protected] => Array
					(
						[0] => /
						[1] => /main
					)

				[module:protected] => 
			)

		[theme:protected] => Forge\Application\Theme Object
			(
				[name:protected] => heroic
				[dir:protected] => /var/www/sites/devforge.io/web/themes/heroic
				[url:protected] => http://www.devforge.io/themes/heroic
				[layout:protected] => /var/www/sites/devforge.io/web/themes/heroic/layout.phtml
			)

		[url:protected] => /
		[routeUrl:protected] => /
		[params:protected] => 
	)