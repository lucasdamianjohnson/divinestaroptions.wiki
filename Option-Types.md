## Option Types
Below you will find a current list of supported option types and how to use them. 
### Text
This will generate an input with a type of text.
```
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
```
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
```
<option type="checkbox">
 <title>Check box test</title>
 <label>Sub test 3</label>
 <name>checkboxtest1</name>
 <value>true</value>
 <description> This is a description for a checkbox.</description>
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


 
