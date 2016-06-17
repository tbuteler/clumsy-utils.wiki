This section enumerates all the available blade directive to generate forms related HTML.

## Select boxes:

`@dropdown((str)name, (str)label, (array)options)`

Options is an associative array. The available keys are:
* options - An associative array with the options to fill in the select box.  Should be in the form [ value => text];
* value - The selected option. Should be the same type as the options values.

**Note:** this list is not complete.

### Usage example:

`@dropdown('car', 'Cars', ['options' => ['1 => 'Honda', 2 => 'Toyota', 3 => 'Ford'], 'value' => 2]);`

