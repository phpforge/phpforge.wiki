## Modules

Modules can be any class loaded by either composers autoloader or added locally to the classmap

They must contain a composer.json file with a psr-0 autoloader assigned (Have not patched psr-4 yet)

Each class in the modules hierarchy needs to extend from Forge\Application\Module else it's not considered a module, and wont be added to the routemap.

Modules and their methods relate to this routemap.

The following would have a routemap for /help/me/test

    namespace Help;
    use Forge\Application\Module;
    class Me extends Module {
        public function Test() {
        }
    }
