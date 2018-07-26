Angular with JQuery Library

 * First download the JQuery form the NPM. So, that it will be available in `node-modules` folder.
 * Add this entery in `package.json` file as a dependencie
	```
	// package.json
	"private": true,
	"dependencies": { "jquery": "^3.3.1", }
	```
 * Make sure that it is available for the UI side of an application. Edit your **`angular-cli.json`** file.
	```
	// angular-cli.json
	"scripts": [
	    "../node_modules/jquery/dist/jquery.min.js"
	],
	```