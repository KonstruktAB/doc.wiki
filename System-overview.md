# System overview
The system comprises several parts, depending on which view you take. Both the technical, data and conceptual views are described here.

## Conceptual view
How the end user will experience the system. 

## Data view
How data is stored, processed and managed in the system.

## Budget
Table dbo.Budget. Here is where the budget is stored.

### Budget Data
Table dbo.BudgetLine and dbo.ReferenceData. Budget master data is stored using this table and its references in ReferenceLine.

### Dimensions
Table dbo.Dimension. Except for the standard dimension Period the system can contain a configurable amount of dimensions. To see which dimensions are available, check this table. 

### Valutypes
Table dbo.Valuetype. Different kind of values (drivers) in the budget are stored using valuetypes. This way it is possible to store both for ex km driven and price per litre of gas when budgeting the business of a forwarding agency. Allowed valuetypes are stored using the table ValueType   

### APP
Table dbo.App and dbo.BudgetApp. In App all the available apps are listed and in BudgetApp, the apps per budget are listed. 

### User data
Table dbo.User. Here are the system users. Master Data 
Table dbo.UserBudgetLine and dbo.UserReferenceLine. Important fields: UserId & LineAccess. A users data is stored in these two tables. Which access a user has is determined by the LineAccess field. 0=Hidden, 1=Read and 2=Write. Table dbo.BudgetUserStatus stores info about when and if a user has loaded UserBudgetLine and UserReferenceLine. In BudgetAppUserStatus the status of each app is saved for a user.

### Access
Access is stored using dbo.Access, dbo.AccessGroup, dbo.InitialAccess and dbo.CurrentProcess. In Accessgroup it is defined which budget and app an access is given to and in access it is defined which dimensions access is set to. Which user initially has access to the group of dimension values is defined in InitialAccess. Also a line is Current Process is initially written. But when the user is done budgeting the access is handed to its superior, who receives the Current Process item.
The user hierarchy is defined using the SuperiorUser table and the users that first has access to a part of the 

### Register data
Table dbo.DimValue. Here is where the dimension values are stored.
Table dbo.DimTag. Dimension values can be categoried by giving it a tag. DimValue and DimTag is connected through the DimTagging table.
Table dbo.DimTagGroup. Tags are grouped using this table. This way for example an account can belong to different types of account groups. This way the same dimValue can be tagged with multiple tags but these can easily be filtered by deviding them into groups. 

## Technical view
Services, protocols, APIs, etc.
