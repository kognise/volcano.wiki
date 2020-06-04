One of the coolest features of Obsidian's plugin API is how easy it is to make settings panels! All you have to do is extend the `SettingTab` class and implement the `display` method.

Unfortunately, do to obfuscation and scoping `SettingTab` isn't exposed to us. Volcano does expose it through the function your plugin exports, but the downside is that you'll have to put everything inside a giant function.

Below is a simple example of a settings panel. We'll go over how to how to hook it up with your plugin later.

```js
class TestSettings extends SettingTab {
	display() {
		super.display()
		this.containerEl.empty()
		
		const exampleSetting = this.addTextSetting(
			'Example setting',
			'This has literally no purpose.',
			'Example: 'foobar'
		)
	}
}
```

As far as I know, only text settings are currently supported. The `addTextSetting` method takes the title, description, and placeholder for the setting and adds it to the GUI.

You have to manually store the data and load it in, but that's easy as well:

```js
class TestSettings extends SettingTab {
	constructor(app, instance, plugin) {
		super(app, instance)
		this.plugin = plugin
	}
	
	display() {
		/* -- SNIP -- */
		
		// Set the field if there's a value already stored
		if (this.plugin.options.example) testSetting.setValue(this.plugin.options.example)
		
		testSetting.onChange(() => {
			this.plugin.options.example = testSetting.getValue().trim()
			this.pluginInstance.saveData(this.plugin.options) // Save the new data
		})
	}
}
```

You can add as many settings as you want and they'll all show up in the GUI in the order you added them.

## Plugin Integration

Now that you know how to make a basic settings page, the final step is linking it up to your app and loading in the info.

First of all, you'll have you wrap everything the exported function to get `SettingTab`:

```js
module.exports = ({ SettingTab }) => {
	class TestSettings extends SettingTab {
		/* -- SNIP -- */
	}
	
	class TestPlugin {
		constructor() {
			/* -- SNIP -- */
			this.options = {}
		}
		
		init(app, instance) {
			this.app = app
			this.instance = instance
			
			this.instance.registerSettingTab(new TestSettings(app, instance, this))
		}
		
		async onEnable(app, instance) {
			const options = await this.instance.loadData()
			this.options = options || {}
		}
	}
}
```

The main things to look out for here are `registerSettingTab` which is pretty self-explanatory, and the async `onEnable` function. When the plugin is enabled, it'll load the saved config asyncronously and use it to populate the stored options object which is later accessed by the settings UI.

## Constomizing Widgets

WIP