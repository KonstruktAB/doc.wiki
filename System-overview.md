# System overview
The system comprises several parts, depending on which view you take. Both the technical, data and conceptual views are described here.

## Conceptual view
How the end user will experience the system. 

## Data view
How data is stored, processed and managed in the system.

## Budget
Table dbo.Budget. Here is where the budget is stored.

Budget Data
Table dbo.BudgetLine and dbo.ReferenceData. Budget master data is stored using this table and its references in ReferenceLine.

### Dimensions
Table dbo.Dimension. Except for the standard dimension Period the system can contain a configurable amount of dimensions. To see which dimensions are available, check this table. 

### Valutypes
Table dbo.Valuetype. Different kind of values (drivers) in the budget are stored using valuetypes. This way it is possible to store both for ex km driven and price per litre of gas when budgeting the business of a forwarding agency. Allowed valuetypes are stored using the table ValueType   

### APP
Table dbo.App and dbo.BudgetApp. In App all the available apps are listed and in BudgetApp, the apps per budget are listed. 

### Register data
Table dbo.DimValue. Here is where the dimension values are stored.
Table dbo.DimTag. Dimension Values can be categories by giving it a tag. DimValue and DimTag is connected through the DimTagging table.
Table dbo.DimTagGroup. Tags are grouped using this table. This way for example an account can belong to different types of account groups. This way the same dimValue can be tagged with multiple tags but these can easily be filtered by deviding them into groups. 

## Technical view
Services, protocols, APIs, etc.
