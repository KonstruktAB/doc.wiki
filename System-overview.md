# System overview
The system comprises several parts, depending on which view you take. Both the technical, data and conceptual views are described here.

## Conceptual view
How the end user will experience the system. 

## Data view
How data is stored, processed and managed in the system.

Budget Data
Table dbo.BudgetLine and dbo.ReferenceData. Budget master data is stored using this table and its references in ReferenceLine.

### Dimensions
Table dbo.Dimension. Except for the standard dimension Period the system can contain a configurable amount of dimensions. To see which dimensions are available, check this table. 

### Valutypes
Table dbo.Valuetype. Different kind of values (drivers) in the budget are stored using valuetypes. This way it is possible to store both for ex km driven and price per litre of gas when budgeting the business for a forwarding agency. Allowed valuetypes are stored using the table ValueType   

###Register data

## Technical view
Services, protocols, APIs, etc.
