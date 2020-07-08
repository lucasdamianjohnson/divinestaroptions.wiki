This will go over how to create the options form in the XML. 

Below is an example of a simple form XML file. 
```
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

`<section for='' name="" title="" icon=""></section>`

> Attributes
* For => The name of the file where the option values are stored. 
* Name => The name of the section. This must be unique. 
* Title => The title of the section. This will appear above the options form.
* Icon => The icon to use for the menu button. 

### Option
This specifies an option.

```
	<option type="">
			<label></label>
			<name></name>
			<value></value>
			<description></description>
	</option>
```

> Attributes
* Type => The type of option.
* Label => The label the option will have. 
* Value => The default value for the option. 
* Description => An extra description for the option. 

### Subsection
This specifies a subsection for options. This will create a submenu under the section that the subsection tag is in. 

`<subsection for='' name="" title="" icon=""></subsection>`

> Attributes
* For => The name of the file where the option values are stored. 
* Name => The name of the section. This must be unique. 
* Title => The title of the section. This will appear above the options form.
* Icon => The icon to use for the menu button. 

## Option Types
Below you will find a current list of supported option types and how to use them. 
### Text

`<option type="text"></option>`

If the option type is set to text it will output a HTML input type of text. 



