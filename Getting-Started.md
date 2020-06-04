Make sure you've installed an injected Volcano. Then, create a JavaScript file in `~/volcano/plugins/`. Every time you update your plugin you'll have to reload Obsidian.

The most basic plugin is a class that exposes some information about the plugin, and has an `init` method. Your plugin file should export a function that returns a new instance of your plugin.

Here's an example of a really basic plugin:

```js
class TestPlugin {
	constructor() {
		this.id = 'test'
    	this.name = 'Test plugin'
    	this.description = 'Test plugin to demo Volcano.'
    	this.defaultOn = true // Whether or not to enable the plugin on load
	}
	
	init(app, instance) {
		console.log('Plugin is initializing!')
	}
}

module.exports = () => new TestPlugin()
```

If you look at the JS console, you should see the following output:

```
Plugin is initializing!
```

As you may have picked up, `init` is called when the plugin is loaded but before it's enabled.

It's a common pattern to store the app and instance in the object for later use like this:

```js
init(app, instance) {
	this.app = app
	this.instance = instance
}
```