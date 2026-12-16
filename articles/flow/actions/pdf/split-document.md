# Split a PDF document

Splits a PDF document into smaller chunks containing one or more pages each. Each chunk is returned as a byte array.

This action is useful when you need to process a large PDF in smaller parts, for example by converting each chunk to Markdown. Processing smaller chunks usually reduces memory and CPU usage.


![Split PDF Into Chunks](../../../../images/flow/splitPDF_into_chunks.png)

**Example** ![Example](../../../../images/strz.jpg)  

This flow reads a large PDF file from [Azure Files](../azure-files/read-file-as-stream.md), splits it into smaller chunks of 10 pages each, and processes each chunk individually.

Each chunk is [converted to Markdown](convert-to-markdown.md) and [saved as vectors](../sql-server/vector-save.md) in a SQL Server database table.
The **Save vectors** action uses a [Text splitter](../ai/text-splitter.md) tool to split the Markdown text into even smaller chunks for the [Text embedder](../azure-ai/text-embedder.md) tool to create vectors from.

An AI chat can then use the PDF content by querying these vectors.

<br/> 

## Properties

| Name                | Required | Description |
| --------------------| -------- | ----------- |
| Title               | No | The title of the action. |
| File data           | Yes | The PDF file to split, as a stream or byte array. |
| Pages per chunk     | Yes | The maximum number of pages to include in each chunk. The final chunk may contain fewer pages. |
| Chunk variable name | Yes | The name of the variable that will contain the PDF chunks. |
| Description         | No | Additional notes or comments about the action or configuration. |

<br/>

## Returns

This action returns an array of [byte](https://learn.microsoft.com/en-us/dotnet/api/system.byte) [arrays](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays). Each byte array contains a chunk of the PDF.

<br/>




