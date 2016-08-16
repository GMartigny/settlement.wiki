# First steps

To work on this project, you need :
* [Node with NPM](https://docs.npmjs.com/getting-started/installing-node)
* [Grunt-cli](http://gruntjs.com/getting-started)

Then just run `npm install` to be up to date.


# Grunt tasks

Grunt let you run differents tasks.

Just run `grunt taskname` on your terminal inside the project folder.

## Tasks

* `grunt check` : Check all js files for lint with [jscs](http://jscs.info/)
* `grunt css` : Build less files into one css file
* `grunt js` : Build js files into one file
* `grunt default` (or just `grunt`) : Build js and css, then wait for change on files to rebuild.