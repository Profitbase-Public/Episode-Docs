# Form Schemas

[Form Schemas](../../forms/formschemas.md) consists of multipe [controls](../../forms/formschemas/controls.md) that are data bound to models which are loaded and saved in a single batch. Form Schemas have their own built-in layout and styling system, validation, event and programming API, but are hosted in [Workbooks](../../workbooks.md) just like any other component.

<br/>

## Actions
<br/>

### Load Data
Use this action to load or refresh the data in the Form Schema. The first time it runs, it also loads the form's layout. The form's **DataLoaded** event handler runs when the data is loaded, and **Init** runs after the form is shown.

<br/>

### Unload Data
Clears the data in the Form Schema, for example when the item it shows has been deleted. The form stays on the page: fields bound to Models are empty, and controls bound to Set Models show no rows. Dropdowns keep their options, because Lists and Dimensions are not cleared.

The form's **Unload** event handler runs first. **Init** and **DataLoaded** do not run, so changes they make are not applied to the empty form. The next **Load Data** loads the data again.

<br/>

### Save Data
Use this action to save the changes in the Form Schema to the database. Only Models and Set Models that have changed are saved.

Nothing is saved while a control in the form is invalid, or while the workbook is read-only.

<br/>

### Execute Function
Use this action to run a function defined in the Form Schema, for example from a button in another component. In the Instructions, call `Execute(...)` with the name of the function and, optionally, an argument. Read more in [Calling Functions](../../forms/formschemas/functions/callingfunctions.md).

<br/>

## See Also

* [Using the XML Editor](../../forms/formschemas/usingXMLedit.md)
* [Styling and Layout](../../forms/formschemas/stylinglayout.md)
* [Data](../../forms/formschemas/data.md)
* [Functions](../../forms/formschemas/functions.md)
* [Event Handlers](../../forms/formschemas/eventhandlers.md)
* [Controls](../../forms/formschemas/controls.md)
* [Form Runtime](../../forms/formschemas/apis/formruntime.md)



<br/>

## Videos

* [Form Schemas](../../../videos/formschemas.md)
