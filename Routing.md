## Routing

Routing works by creating a routemap based on module hierarchy and their methods using reflection.

The following would have routemaps for /main/help

    use Forge\Application\Module;
    class Main extends Module {
      public function Help() {

      }
    }

URL /main/help/key1/value1/key2/value2 for the above will generate the below request which includes the matching route and module

Anything beyond the routemap is split up into key/value pairs

    Forge\Application\Request Object
    (
        [route:protected] => Forge\Application\Route Object
            (
                [class:protected] => Main
                [method:protected] => Help
                [urls:protected] => Array
                    (
                        [0] => /main/help
                    )

                [module:protected] => 
            )

        [url:protected] => /main/help/key1/value1/key2/value2
        [routeUrl:protected] => /main/help
        [params:protected] => Array
            (
                [key1] => value1
                [key2] => value2
            )
    )
