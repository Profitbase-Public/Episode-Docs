# Form Schemas

[Form Schemas](../../forms/formschemas.md) consists of multipe [controls](../../forms/formschemas/controls.md) that are data bound to models which are loaded and saved in a single batch. Form Schemas have their own built-in layout and styling system, validation, event and programming API, but are hosted in [Workbooks](../../workbooks.md) just like any other component.

<br/>

## Actions
<br/>

### Unload Data
Clears the data in the Form Schema, for example when the item it shows has been deleted. The form stays on the page: fields bound to Models are empty, and controls bound to Set Models show no rows. Dropdowns keep their options, because Lists and Dimensions are not cleared.

The form's **Unload** event handler runs first. **Init** and **DataLoaded** do not run, so changes they make are not applied to the empty form. The next **Load Data** loads the data again.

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
