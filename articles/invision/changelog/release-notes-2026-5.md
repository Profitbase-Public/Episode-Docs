# InVision 2026.5 release notes

InVision 2026.5 is primarily a service release with the following changes:

- Synonyms pointing to Lookup tables are now always dropped and re-created. This fixed an issue where a synonym might point to the wrong source table. The issue was has not been reported by any customers, but found in our internal test environment.
- The Workbook Menu now loads faster for large customer deployments.
- Filter references in Tables are now handled in delta upgrades.
- Table Explorer now supports a grouping configuration. This property can be set on the Table Explorer component in the Workbook editor in the new Web Designer only.

<br/>

### Deprecation notice

>[!IMPORTANT]
>Support for **Windows Authentication** will be discontinued in Q1 2027. On-premises customers must switch to Entra ID instead.


