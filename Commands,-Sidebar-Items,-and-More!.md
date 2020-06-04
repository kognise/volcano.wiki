## Registering Commands

Obsidian commands let you expose global actions. They can be run via the command pallette opened by <kbd>Super+P</kbd>. It's quite easy to make your own commands with the `registerGlobalCommand` method! It takes an object with `id`, `name`, and `callback` properties. The callback functions is called when the user activated the command.

Multiple commands can and are encouraged to exist.

The best place to initialize commands is in the `init` function, Obsidian will automatically load/unload them along with the plugin.

Here's an incomplete code example:

```js
class TestPlugin {
	/* -- SNIP -- */
	
	init(app, instance) {
		this.app = app
		this.instance = instance
		
		this.instance.registerGlobalCommand({
			id: 'test',
			name: 'Test lmao',
			callback: () => this.trigger()
		})
	}
	
	trigger() {
		alert('I have been called upon!')
	}
}
```

Of course, the `trigger` method is arbitrary and the callback could be anything, but often you'll have multiple actions that trigger the same code so it's useful to have a separate method.

## Adding Sidebar Items

You might find it desirable to add new icons to the left sidebar (known as the ribbon) to execute certain actions. Generally, you probably only want one sidebar item per plugin.

Note: I don't yet know how to change the position of the icons, add new icons, or add a panel. That's coming soon.

Sidebar items are registered in a similar way to commands. There's a `registerRibbonAction` method that takes a tooltip, icon, and callback. Here's an incomplete code example that registers a new ribbon action with a dice icon:

```js
class TestPlugin {
	/* -- SNIP -- */
	
	init(app, instance) {
		this.app = app
		this.instance = instance
		
		this.instance.registerRibbonAction('Test ribbon', 'dice', () => this.trigger())
	}
	
	trigger() {
		alert('I have been clicked on!')
	}
}
```

You might want to check out the [full list of icons](https://github.com/kognise/volcano/wiki/Icons) for more options.

## Status Bar Items

WIP