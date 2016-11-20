This section enumerates all the available blade directive to generate forms related HTML.

## Input (text):

`@field((str)name, (str)label, (array)options)`

## Checkbox:

`@checkbox((str)name, (str)label)`

## Hidden:

`@hidden((str)name, (str)value, (array)options)`

## Select box:

`@dropdown((str)name, (str)label, (array)options)`

Options is an associative array. The available keys are:
* options - An associative array with the options to fill in the select box.  Should be in the form [ value => text];
* value - The selected option. Should be the same type as the options values.

**Note:** this list is not complete.

### Usage example:

`@dropdown('car', 'Cars', ['options' => ['1 => 'Honda', 2 => 'Toyota', 3 => 'Ford'], 'value' => 2]);`


## Clumsy Eminem Mediabox:

`@mediaBox((str)slot)`

