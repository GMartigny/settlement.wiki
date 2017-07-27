# First steps

To work on this project, you need :
 * [Node with NPM](https://docs.npmjs.com/getting-started/installing-node)
 * [Grunt-cli](http://gruntjs.com/getting-started)

Then just run `npm install` inside the project folder and you're ready.


# Grunt tasks

Grunt let you run differents tasks.

Just run `grunt taskname` on your terminal inside the project folder.

## Tasks

 * `grunt` (without task name) Build for developpement, then wait for change on files to rebuild.
 * `grunt check` Check all js files for lint with [eslint](http://eslint.org/)
 * `grunt images` Combine all images
 * `grunt build` Build from source files (js, css, images). Can be run with options
   * `grunt build:dev` (default) Build project with human readable results.
   * `grunt build:prod` Build project for production environment. (compressed, mangled and enclosed)


# Tips

## Globales
A couple of globals are defined by grunt at build.

 * `VERSION` hold the current game version
 * `IS_DEV` is true when using developpement build

## Framework
Lots of useful functions are declared in the `utils` folder.

### OOP
Classes can extends one another.

It add acces to parent constructor (with this.parent) and parent prototype functions. If a function is overridden, it can still be called with a leading "_".

example :

    function Parent () {
        console.log("parent constructor");
    }
    Parent.prototype = {
        aFunc: function () {
            console.log("parent function");
        },
        anotherFunc: function () {
            console.log("another parent function");
        },
    };
    
    function Child () {
        this.super(); // Will log "parent constructor"
    }
    Child.extends(Parent, "Child", {
        aFunc: function () {
            this._aFunc(); // Will log "parent function"
            this.anotherFunc(); // Will log "another parent function"
        }
    });