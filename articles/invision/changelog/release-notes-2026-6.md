# InVision 2026.6 release notes

## Package export - auto labelling
Starting with the 2026.6 release, a datestamp label is now automatically recorded when you export a Package. The next time you want to create a `Delta Package`, the datestamp is automatically selected as the start time for which changes are included in the new Package. This simplifies the process of creating and managing `Delta Packages` as you don't need to manually keep track of from when a new Delta Package should include changes.

![img](/images/changelogs/invision-package-export-auto-labelling.png)

<br/>

## Custom table titles in Table Explorer
The Table Explorer is meant to be a user friendly experience to quickly find and edit parameters and financial assumptions. However, developers tend to create technical / non-friendly names for tables, which you don't want to show directly in the Table Explorer. You can now specify user-friendly (business domain oriented) names to tables that will be displayed in the Table Explorer instead of the name listed in the Solution Explorer. 

<br/>

## Business drivers from the Budgeting and Forecasting published to semantic model
Business drivers from the Budgeting and Forecasting solution is now published to the B&F semantic model when the [Execute Semantic Model Operation](../../flow/actions/profitbase-invision/epm/execute-semantic-model-operation.md) with the new `business drivers` publishing options. This feature requires Profitbase Budgeting and Forecasting v6.3 or higher.

<br/>

## Forms - support for unloading
Forms can now be unloaded by calling the new `Unload` action. This clears the UI, returning it to the "not loaded" state (basically a blank UI).  
You typically use this in master-detail screens, for example when you delete an item from a list and need its details screen to be removed.

<br/>

## Filter - multi select

**Dropdown filters** can now allow selecting several values when `Allow Multi Select` is turned on. This option can be enabled in the new Web Designer interface.

**Multi-select** can conditionally be enabled for filters using the new `Multi-select expression` property. This enables configuration-driven  multi-select behavior of filters based on customer preferences without customizing solutions. The expression is a C# expression that decides whether the filter lets users select several items. It overrides `Allow Multi Select`, and applies to the `CheckBox List`, `List`, `TreeView`, `TreeView Popup` and `TreeView DropDown` display types. 

![img](/images/changelogs/invision-multi-select-filter-expression.png)

<br/>

### Deprecation notice

>[!IMPORTANT]
>Support for **Windows Authentication** will be discontinued in Q1 2027. On-premises customers must switch to Entra ID instead.
