Below you will find a current list of supported option types and how to use them. 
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

### Select Dropdown
```xml
<option type="selectdropdown">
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

### Generic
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

