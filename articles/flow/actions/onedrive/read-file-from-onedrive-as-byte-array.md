# Read file from OneDrive as byte array

Reads the contents of a file in OneDrive as a byte array. Optionally, the file can be converted to another format as part of the download.

![One Drive Read As Byte Array](../../../../images/flow/OneDriveReadASbyteArray.png)

**Example** ![Example](../../../../images/strz.jpg)  
This flow takes a PDF file from OneDrive, sends it to the [Adobe PDF Services](https://opensource.adobe.com/pdftools-sdk-docs/release/latest/index.html) as a [byte array](../adobe/pdf-to-non-pdf-as-byte-array.md), where it is converted into a DOCX format, and then [uploads](upload-file-to-onedrive.md) it to the selected folder in OneDrive.

<br/>

## Properties

| Name                 | Required | Description                                                                                                                                                     |
| -------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connection           | Yes      | The connection to the OneDrive account. Setting up a connection requires a Microsoft `Work or School account`.                                                  |
| File                 | Yes      | The path to the file in OneDrive. When using a [OneDriveItem](./api-reference/onedrive-item.md), use the `Path` property like shown in the example image below. |
| Convert to format    | No       | The format to convert the file to when downloading it. Leave empty to download the file in its original format. See the [list of supported formats](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content-format?view=graph-rest-1.0&tabs=http#format-options) for valid conversions. |
| Result variable name | Yes      | The name of the variable that will contain the file as a byte array.                                                                                            |

<br/>

## Returns

Returns the file serialized as a [byte array](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays) (`byte[]`).

<br/>

> [!NOTE]
> When you want to read a file in OneDrive, you need to provide the `path` to the file, not the name. When using a [OneDriveItem](./api-reference/onedrive-item.md) as input, select the `Path` property like shown below.  
> [OneDriveItems](./api-reference/onedrive-item.md) are returned from the [For each file in OneDrive](foreach-file-in-onedrive.md) and [Get files in OneDrive](get-files-in-onedrive.md) actions.

![Select the Path property of the OneDriveItem](../../../../images/flow/onedrive-read-file-as-stream-select-file.png)
