# Convert a Word file to PDF

Converts a Word file to PDF or PDF/A.  
PDF/A is an ISO-standardized subset of PDF (ISO 19005) designed for long-term archiving. Its main use cases are:  
- **Long-term preservation**: documents must look the same and remain readable decades from now, regardless of software, operating system, or vendor.
- **Self-containment**: everything needed to render the document must be embedded, including fonts, color profiles, and metadata. The document cannot depend on external resources.

Converts a Word file to PDF or PDF/A. The following output formats are supported:  
- PDF
- PDF/A-1b
- PDF/A-2b
- PDF/A-3b
- PDF/A-4

![img](/images/flow/word-convert-to-pdf.png)

<br/>

## Properties

| Name                 | Required | Description    |
| -------------------- | -------- | ------------------------------------------------------------------- |
| Title                | No       | The title of the action.                    |
| File data            | Yes      | Specifies the source Word file, which can either be a Stream or a Byte Array. |
| Output format        | No       | The PDF format to convert to. Supported values are PDF, PDF/A-1b, PDF/A-2b, PDF/A-3b, PDF/A-4 |
| Result variable name | Yes      | The name of the variable in which the result will be stored. |
| Description          | No       | Additional notes or comments about the action or configuration. |

<br/>

## Returns
This action returns a `ConversionResult` object. The ConversionResult object has the following properties:  

| Name        | Data type   |  Description                     |
|-------------|-------------|----------------------------------|
| Data        | byte[]      | The PDF file.   |
| MediaType   | string      | The media type of the file returned. Always `application/pdf` for this action. |