This will go over how to create the options form in the XML. 

Below is an example of a simple form XML file. 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<divinestaroptions>
	<section for='generaloptions' name="mainoptins" title="Main Options" icon="">
		<option type="text">
			<label>Test 1</label>
			<name>test1</name>
			<value>#1a1a1a</value>
			<description> This is the first test option. </description>
		</option>
		<subsection for='generaloptions' name="subsection1" title="Sub Section Options" icon="">
			<option type="text">
				<label>Sub test 1</label>
				<name>subtest1</name>
				<value>sub test 1</value>
				<description> This is the sub section test option. </description>
		    </option>
		</subsection>
	</section>
</divinestaroptions>
```

***

## XML Tags and Attributes

### Section
This specifies a section for options. This will create a menu option that will appear on the right sidebar.

```xml
<section for='' name="" title="" icon=""></section>
```

> Attributes
* For => The name of the file where the option values are stored. 
* Name => The name of the section. This must be unique. 
* Title => The title of the section. This will appear above the options form.
* Icon => The icon to use for the menu button. 

### Option
This specifies an option. Each option may have different attributes stored in the form of xml tags. Please check out the list of available option types.
[View List](https://github.com/lucasdamianjohnson/divinestaroptions/wiki/Option-Types)

```xml
<option type=""></option>
```

> Attributes
* Type => The type of option.

### Subsection
This specifies a subsection for options. This will create a submenu under the section that the subsection tag is in. 

```xml
<subsection for='' name="" title="" icon=""></subsection>
```

> Attributes
* For => The name of the file where the option values are stored. 
* Name => The name of the section. This must be unique. 
* Title => The title of the section. This will appear above the options form.
* Icon => The icon to use for the menu button. 





