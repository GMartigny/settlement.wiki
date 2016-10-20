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
 * `grunt check` Check all js files for lint with [jscs](http://jscs.info/)
 * `grunt images` Combine all images
 * `grunt build` Build from source files (js, css, images). Can be run with options
   * `grunt build:dev` (default) Build project with readable results.
   * `grunt build:prod` Build project for production environment. (compressed, mangled and enclosed)


# Tips

## Globales
A couple of globals are defined by grunt at build.

 * `VERSION` hold the current game version
 * `IS_DEV` is true when using developpement build

