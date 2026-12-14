# How to Use Custom Cell Renderer in Table View"

### Link to the video

Under [this link](https://profitbasedocs.blob.core.windows.net/videos/Table%20View%20-%20Custom%20Cell%20Renderer.mp4) you will find a video that shows how to use Custom Cell Renderer in Table View. 
<br/>

### Step by step


1. Go to the Data Grid tab and choose a column that you want to apply a custom renderer to:

![pic](https://profitbasedocs.blob.core.windows.net/images/HTccr%20(1).png)

2. Click the three dots to open the editor: 

![pic](https://profitbasedocs.blob.core.windows.net/images/HTccr%20(2).png)

3. Define the renderer as a JavaScript function:
   

```javascript
function(eventArgs, services){
    // eventArgs.value - The value of the cell    
    // eventArgs.rowData - The data row
    // eventArgs.prop - The name of the cell. Usually the column name
    // eventArgs.rowNum - The visual row index
    // eventArgs.element - them cell HTML element (div)
    // services.eventDispatcher.raiseCustomEvent({prop: value}) - raises the Custom event on the component        
    // services.lib.html.sanitizeHtml(eventArgs.value) - removes usafe HTML content from the input string to protect against XSS attacks.  
    // services.localization.translate('TXT_MyText') - the translated text (undefined when there is none)
    // services.appVariables.MyVariable - reads an app variable (a copy: changes are not saved)

	const btn = document.createElement('button');
    btn.style.width = '100%';
    btn.style.height = '100%';
    btn.onclick = () => services.eventDispatcher.raiseCustomEvent({prop: eventArgs.prop, value: eventArgs.value});

    // Note! 
    // If rendering data directly to the DOM, for example setting element.innerText of element.innerHTML, 
    // always sanitize the input first using the services.lib.html.sanitizeHtml(...) function.
    // Also, prefer using element.innerText over element.innerHTML to minimize risks of XSS attacks.
    // Example:
    // element.innerText = services.lib.html.sanitizeHtml(eventArgs.value);
    btn.innerText = eventArgs.value;
    return btn;    
}
```

