Below you will find a current list of supported option types and how to use them. 
## Custom Function
This will call a function with the name given that is created in the DivineStarOptionsCustomFunctions class. 
Create your function in there and set the parameter to be an option. The function will be passed the XML object so you can add any attributes
you want and pass them as parameters. You can also get the values of options within the class. 
Anything your function returns will be echoed into the form. 

Example custom function:
```php 


class DivineStarOptionsCustomFunctions
{
	function first_function($option) {
		return <<<HTML
<tr><td><tr><td><button id='imagebuttontest'>upload image</button><div id='putimagehere'></div></td></tr></td></tr>
HTML;		
	}
}
```
```xml
<option type='custom_function'>
 <function>first_function</function>
</option>
```
> Attributes
* function
    + The name of the function in the DivineStarOptionsCustomFunctions class you would like to call. 


## Content Types

### Form HTML
Add custom HTML to the form. 
```xml
<option type='formhtml'>
 <value>
<![CDATA[		
]]>
 </value>
</option>
``` 
> Attributes
* value
    + The HTML you would like to add to the form. 
    + Must be wrapped in `<![CDATA[ ]]>`

## Drag And Drop

### Sortable List
Allows you to create a sortable list. The values will be stores as a comma separated list in order. 
```xml
<option type="selectdropdown" mode="searchable">
 <label></label>
 <name></name>
 <value></value>
 <description></description>
 <so>
  <o></o>				
 </so>
</option>
```
> Attributes
* mode 
    + The mode to create the sortable list in.
* label
    + The form label.
* name
    + The form id.
* value
    + Comma separated list of values to define a default order or leave blank to use the 'so' group as default order.
* description
    + Description for 
* so
    + This is the set of options for the list.
* o
    + This is an option. The inside will be the value and text shown. 


> Modes

More coming soon. 

## Generic
This will create a generic option. It will not show up in the form. 
```xml
<option type='generic'>
 <name></name>
 <value></value>
</option>
```
> Attributes
* name
    + The id of the generic option.
* value
    + The default value of the generic option. 
## Images

### Single Image From WordPress
Allow the user to select a single image from WordPress. When they press the add button the WordPress Media Uploaded will open and allow them to select an image. 
```xml
<option type="singleimage" mode="wp" >
 <name></name>
 <label></label>
 <value></value>
 <size></size>
</option>
```
> Attributes
* name
    + The name attribute of the input.
    + This will be the ID of the option. 
    + Must be unique. 
* label
    + The form label.
* value
    + The default image id.
* size
    + The WordPress image size. 
> Returns

```javascript
{
    "id":"",          
    "orgsrc":"",    
    "size":"",     
    "src":"",         
    "alt":"",         
    "title":"",       
    "caption":"",    
    "description":"", 
    "orgwidth":"",    
    "orgheight":""   
}
```
| Name        | Value           | 
| :------------- |:------------- | 
| id      | The WP image ID. |
| orgsrc      | The original image source. |   
| size | The WP image size. |  
| src | The WP image source from the WP image size. |  
| alt | The image alt. | 
| title | The image title. |  
| caption | The image caption. |  
| description | The image description. |  
| orgwidth | The original image width. |  
| orgheight | The original image height.  |   
  
## Simple Types
Simple types are just an option with one value. 

### Checkbox
This will generate an input with a type of checkbox.
```xml
<option type="checkbox">
 <title></title>
 <label></label>
 <name></name>
 <value></value>
 <description></description>
</option>
```

> Attributes
* title
    + The text to show on the left-hand side of the checkbox.
* label
    + Same as an option type of text. 
* name
    + Same as an option type of text. 
* value
    + Same as an option type of text. 
    + Leave blank for it to be unchecked otherwise if anything is put here it will be marked as checked.
* description
    + Same as an option type of text.
### Number
This will generate an input with a type of number.
```xml
<option type="number">
 <label></label>
 <name></name>
 <value></value>
 <description></description>
</option>
```

> Attributes
* label
    + Same as an option type of text. 
* name
    + Same as an option type of text. 
* value
    + Same as an option type of text. 
* description
    + Same as an option type of text. 


### Select Dropdown
```xml
<option type="selectdropdown" mode="">
 <label></label>
 <name></name>
 <value></value>
 <description></description>
 <so>
  <sog label=''>
   <o value=''></o>
  </sog>
  <o value=''></o>
 </so>
</option> 
```

> Attributes
* mode 
    + The mode to create the select drop down in.
* label
    + Same as an option type of text. 
* name
    + Same as an option type of text. 
* value
    + Same as an option type of text. 
    + Leave blank for it to be unchecked otherwise if anything is put here it will be marked as checked.
* description
    + Same as an option type of text.
* so
    + This is the set of options for the dropdown.
* sog
    + This is an option group. This is not mandatory. You can place the options just inside the so tag.
* o
    + This is an option. Set value to the value of the option.
    + This text inside the tag will be displayed on the dropdown. 

> Modes

**normal**
```xml
<option type="selectdropdown" mode="">
```

You can leave the mode blank and the selectdropdown will output as a HTML select input. 

**searchable**
```xml
<option type="selectdropdown" mode="searchable">
```

This will create a searchable dropdown. 

[Example HTML output on CodePen](https://codepen.io/lucasdamianjohnson/pen/vYLaPoa?editors=1111)

### Text
This will generate an input with a type of text.
```xml
<option type="text">
 <label></label>
 <name></name>
 <value></value>
 <description></description>
</option>
```

> Attributes
* label
    + The text for the label of the text HTML input.
* name
    + The name attribute of the input.
    + This will be the ID of the option. 
    + Must be unique. 
* value
    + The default value of the option.
* description
    + If set this will put a description under the HTML input.
    + This will also add an 'aria-describedby' to the HTML input.
    + The ID for the aria will be created from the name of the option plus "-description"

## Text Styles
Various option types and groups for fonts. 

### Font
```xml
<option type="font" mode="">
 <label></label>
 <name></name>
 <value></value>
</option>
```
> Attributes

* label
    + The text for the label of the text HTML input.
* name
    + The name attribute of the input.
    + This will be the ID of the option. 
* value
    + The default value of the option.
* description
    + If set this will put a description under the HTML input.
    + This will also add an 'aria-describedby' to the HTML input.
    + The ID for the aria will be created from the name of the option plus "-description"

> Modes

**font-family**

Will output a search dropdown for the user to select a font. 





