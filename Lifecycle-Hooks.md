Every plugin goes through multiple states, and you can trigger code for each one:

- Initializing: when the plugin is first loaded but before it's actually enabled
- Enabled: when the user turns on the plugin in settings - if `defaultOn` is true plugins enable after initializing
- Disabled: when the user turns off the plugin in settings, or something else causes it to unload

You've already seen `init` used in the earlier example, but Obsidian's plugin API also exposes `onEnable` and `onDisable` like in the below example. These methods are great places to call side effects and create GUIs.

```js
class TestPlugin {
	constructor() {
		this.id = 'test'
    	this.name = 'Test plugin'
    	this.description = 'Test plugin to demo Volcano.'
    	this.defaultOn = false
	}
	
	init(app, instance) {
		console.log('Plugin is initializing!')
		this.app = app
		this.instance = instance
	}
	
	onEnable(app, instance) {
		console.log('Hello, world!')
	}
  
	onDisable(app, instance) {
		console.log('Bye bye :(')
	}
}

module.exports = () => new TestPlugin()
```

Load up this code sample and look at the console - you'll see that `Plugin is initializing!` prints right away. Then go into settings and turn the plugin on and off to see the other messages.