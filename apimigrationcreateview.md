# createView()

## Usage
Creates a view definition object

## Function Syntax
```coldfusion
t = createView(name,);
```

## Parameters
<table>
  <tr>
    <td>Parameters</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>yes</td>
    <td>&nbsp;</td>
    <td>The name of the view you wish to create</td>
  </tr>
</table>


## Notes
Note that the view will not be created in the database until you call the [create](apitabledefinitioncreate) function on the view definition object.

## Examples
```coldfusion
// basic create ciew
t = createView('vUsers');
