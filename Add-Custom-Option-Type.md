This will go over how to add a custom option type. 
This is currently experimental and will change as the process goes along. 

## Step 1 Create An Option Class
Create a PHP file in the 'optiontypes' folder and name it the name of the class. You can name the class whatever you would like just make sure to add to extend the Option class. You will have to implement four methods shown below. 

```php
class CustomOptionType extends Option 
{

 public function get_value_structure($type,$args,$mode = null) : array {
  return array();
}

 public function get_data_strcutre($type,$args,$mode = null) : array {
 return array();
}

 public function get_html($type,$option,$value) : string {
  return <<<HTML
HTML;
}

 public function is_type($type) : bool {
 return false;
}

}
```
After that, you will need to add your option to the Options class and add your new class file to the optionsetup.php file which is in the optiontypes folder. 
```php
<?php
require_once('Option.php');
require_once('Content.php');
require_once('SimpleTypes.php');
require_once('Images.php');
require_once('Generic.php');
require_once('Options.php');
/*Add Custom Types Below*/
require_once('CustomOptionType.php');

/*Adding The Custom Option Type*/
$this->dsof = new DivineStarOptionsForm();
$this->dsof->add_option_type('CustomOptionType');
```
Here is a basic example of an implementation. 
```php
<?php
class CustomOptionType extends Option 
{
 public function get_value_structure($type,$args,$mode = null) : array {
  return array();
}
 public function get_data_strcutre($type,$args,$mode = null) : array {
	return  array(
					'value' => $args,
					'type' => $type 
				); 
}
 public function get_html($type,$option,$value) : string {
		$name = $option->name;
		$label = $option->label;
		$description = $option->description;
		$id = $option->name . '-id';
		$did = $option->name . '-description';
		return <<<HTML
<tr>
<th scope="row">
<label for="{$id}">$label</label>
</th>
<td>
<input name="divinestaroptions[customtype][{$name}]" type="text" id="{$id}" aria-describedby="{$did}" value="{$value}" class="regular-text">
<p class="description" id="{$did}">$description</p>
</td>
</tr>
HTML;
}
 public function is_type($type) : bool {
	$types = array(
		'customtype1',
		'customtype2'
	);

	 return array_search($type, $types ) !== false;
}
}
```
And finally, this is how you add your option to the form. You must add it to the form XML file. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dsoptions>
  <section for='generaloptions' name="mainoptins" title="Main Options" icon="dashicons-dashboard">
    <option type="customtype1">
      <label>Text Option 1</label>
      <name>text1</name>
      <value>text</value>
      <description>This is the first test option.</description>
    </option>
  </section>
</dsoptions>
```




