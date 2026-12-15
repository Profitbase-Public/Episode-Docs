# InVision 2026.6 release notes

InVision 2026.6 makes everyday work a little easier for both solution developers and end users. Exporting Delta Packages is simpler thanks to automatic labelling, the Table Explorer can show business-friendly table titles, and filters now support multi-select, including configuration-driven multi-select through a new expression property. Forms can be unloaded, which is handy in master-detail screens, and business drivers from Budgeting and Forecasting can now be published to the semantic model.

This release also includes a deprecation notice about Windows Authentication, so make sure to read the last section if you run InVision on-premises.

<br/>

## Package export - auto labelling
Starting with the 2026.6 release, a datestamp label is automatically recorded when you export a Package. The next time you create a `Delta Package`, the datestamp is automatically selected as the start time from which changes are included in the new Package. This simplifies creating and managing `Delta Packages`, as you no longer need to keep track manually of the point from which a new Delta Package should include changes.

![img](/images/changelogs/invision-package-export-auto-labelling.png)

<br/>

## Custom table titles in Table Explorer
The Table Explorer is meant to be a user-friendly way to quickly find and edit parameters and financial assumptions. However, developers tend to give tables technical names that you don't want to show directly in the Table Explorer. You can now specify user-friendly (business-domain-oriented) names for tables. These names are displayed in the Table Explorer instead of the names listed in the Solution Explorer.

<br/>

## Business drivers from Budgeting and Forecasting published to the semantic model
Business drivers from the Budgeting and Forecasting solution are now published to the B&F semantic model when you run the [Execute Semantic Model Operation](../../flow/actions/profitbase-invision/epm/execute-semantic-model-operation.md) action with the new `business drivers` publishing option. This feature requires Profitbase Budgeting and Forecasting v6.3 or higher.

<br/>

## Forms - support for unloading
Forms can now be unloaded by calling the new `Unload` action. This clears the UI, returning it to the "not loaded" state (basically a blank UI).  
You typically use this in master-detail screens, for example when you delete an item from a list and need its details screen to be removed.

<br/>

## Filters - multi-select

**Dropdown filters** can now allow users to select several values when `Allow Multi Select` is turned on. This option can be enabled in the new Web Designer interface.

**Multi-select** can be enabled conditionally for filters using the new `Multi-select expression` property. This enables configuration-driven multi-select behavior based on customer preferences, without customizing solutions. The expression is a C# expression that decides whether the filter lets users select several items. It overrides `Allow Multi Select`, and applies to the `CheckBox List`, `List`, `TreeView`, `TreeView Popup` and `TreeView DropDown` display types.

![img](/images/changelogs/invision-multi-select-filter-expression.png)

<br/>

## Deprecation notice

>[!IMPORTANT]
>Support for **Windows Authentication** will be discontinued in Q1 2027. On-premises customers must switch to Entra ID instead.
