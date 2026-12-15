# Flow December 2026 update

The December 2026 update expands what you can connect to and what your AI agents can do with the data. Flow now has built-in support for the **Energi.AI** and **Hypergene Planning** REST APIs, so you can integrate both with every other system Flow supports. The new **Semantic Model AI Tool** gives AI agents direct access to your semantic models, with row-level access control applied automatically.

On the document side, you can now **convert large Word documents to PDF and PDF/A** for long-term archiving, and **compose Excel workbooks from multiple sheets**. You can also **pipe custom logs to a SQL Server database** of your choice, and use **OneDrive as a simple document converter** when downloading files.

<br/>

## Energi.AI REST API support
Flow now ships with built-in support for the [Energi.AI v3 REST API](https://api.stage.energi.ai/docs#/). You can read and write data using HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`). For example, you can retrieve the companies you have access to, portfolios and their member companies, or emissions summaries, upload energy usage data as data points, or call any other Energi.AI endpoint. This makes it possible to build integrations between Energi.AI, Hypergene and any other system supported by Flow.

![A Flow where one Energi.AI REST API Request gets the accessible companies, and a second one gets the emissions summary for each company](/images/flow/energi-ai-rest-api-request.png)

<br/>

## Hypergene Planning REST API support
Flow now also ships with built-in support for the Hypergene Planning REST API. This lets you use Hypergene Planning in Flow automation and data integration jobs, and connect it to every source system supported by Flow. You can also use it with custom AI agents, and expose custom Hypergene Planning workloads through MCP.

![A Flow using the Hypergene Planning REST API](/images/changelogs/hypergene-planning-rest-api.png)

<br/>

## Semantic Model AI Tool
The `Semantic Model AI Tool` lets AI agents use a [semantic model](../semantic-models/overview.md) without connecting to the Semantic Model MCP Server. This simplifies setting up AI agents for data analytics: you only need to connect the new AI tool to the `Tools` port of an AI Agent node, or to an [AI agent skill](../actions/agents/ai-agent-skill.md).  
If the AI Agent Flow runs in an interactive user context (for example, from a chat window), the user context is automatically passed to the semantic layer. Standard access control (RLS) then applies in the same way as when an AI agent like Claude or Copilot makes the call through MCP.  
[Read more](../actions/hypergene-flow/semantic-model/semantic-model-ai-tools.md)

![A Flow where the Semantic Model AI Tool is connected to the Tools port of an AI Agent node](/images/flow/semantic-model-ai-tools.png)

<br/>

## Convert large Word documents to PDF and PDF/A
With the new [Convert Word to PDF](../actions/word/convert-to-pdf.md) action, you can now convert large Word documents to PDF and PDF/A.  
PDF/A is an ISO-standardized subset of PDF (ISO 19005) designed for long-term archiving. Its main characteristics are:  
- **Long-term preservation**: Documents look the same and remain readable decades from now, regardless of software, operating system, or vendor.
- **Self-containment**: Everything needed to render the document is embedded, including fonts, color profiles, and metadata. The document does not depend on external resources.  

The following output formats are supported:  
- PDF
- PDF/A-1b
- PDF/A-2b
- PDF/A-3b
- PDF/A-4  

[Read more](../actions/word/convert-to-pdf.md)

![A Flow using the Convert Word to PDF action](/images/flow/word-convert-to-pdf.png)

<br/>

## Add sheet to Excel Workbook
You can now compose an Excel Workbook by adding multiple sheets to it. A typical use case is exporting several data sets from a system, such as financial data for a range of projects, and then importing them into another system as a single file, or using the Excel file directly.  
[Read more](../actions/excel/add-sheet.md)

![A Flow using the Add Sheet action to build an Excel Workbook](/images/flow/excel-add-sheet.png)

<br/>

## Get SQL Report data from Hypergene InVision
You can now fetch a dataset from an InVision SQL Report directly in Flow. The new action runs the dataset's query through the InVision API, exactly as defined in the report, including its directives and macros. You can pass parameters and a language code, and the result is returned as a .NET DataTable.  
The DataTable can be exported to Excel, CSV or Parquet, written to another database, sent to other API services, or used in calculations and any other process you build in Flow. The report keeps a single definition in InVision, so the Flow always produces what the report shows.  
[Read more](../actions/profitbase-invision/sql-report/get-sql-report-data.md)

![Get SQL Report Data](/images/flow/invision-get-sql-report-data.png)

<br/>

## Pipe custom logs to a SQL Server database
You can now send custom logs to a SQL Server database of your choice instead of the standard Flow log. This lets you put the log data to use, for example by having an AI analyze it.  
At Hypergene, we use it to pipe detailed information about financial calculations from the Budgeting and Forecasting solution to the B&F database. Users can then ask an AI to explain a number: how it was calculated and which parameters and assumptions contributed to the final result.  
[Read more](../actions/sql-server/create-logger.md)

<br/>

## Download documents from OneDrive in a different format
OneDrive recently introduced a new API that converts small documents (max 2 MB) to a different format (PDF, HTML or JPG) when you download them. This makes it easy to use OneDrive as a simple document converter: [upload](../actions/onedrive/upload-file-to-onedrive.md) the file, then [download](../actions/onedrive/read-file-from-onedrive-as-stream.md) it in the format you need.  
Microsoft lists the supported conversions [here](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content-format?view=graph-rest-1.0&tabs=http#format-options).

| Format value | Description | Supported source extensions |
|--------------|-------------|-----------------------------|
| jpg | Converts the item to JPG format. | 3g2, 3gp, 3gp2, 3gpp, 3mf, ai, arw, asf, avi, bas, bash, bat, bmp, c, cbl, cmd, cool, cpp, cr2, crw, cs, css, csv, cur, dcm, dcm30, dic, dicm, dicom, dng, doc, docx, dwg, eml, epi, eps, epsf, epsi, epub, erf, fbx, fppx, gif, glb, h, hcp, heic, heif, htm, html, ico, icon, java, jfif, jpeg, jpg, js, json, key, log, m2ts, m4a, m4v, markdown, md, mef, mov, movie, mp3, mp4, mp4v, mrw, msg, mts, nef, nrw, numbers, obj, odp, odt, ogg, orf, pages, pano, pdf, pef, php, pict, pl, ply, png, pot, potm, potx, pps, ppsx, ppsxm, ppt, pptm, pptx, ps, ps1, psb, psd, py, raw, rb, rtf, rw1, rw2, sh, sketch, sql, sr2, stl, tif, tiff, ts, txt, vb, webm, wma, wmv, xaml, xbm, xcf, xd, xml, xpm, yaml, yml |
| pdf | Converts the item to PDF format. | doc, docx, dot, dotx, dotm, dsn, dwg, eml, epub, fluidframework, form, htm, html, loop, loot, markdown, md, msg, note, odp, ods, odt, page, pps, ppsx, ppt, pptx, pulse, rtf, task, tif, tiff, wbtx, whiteboard, xls, xlsm, xlsx |
| html | Converts the item to HTML format. | loop, fluid, wbtx, whiteboard |

<br/>
