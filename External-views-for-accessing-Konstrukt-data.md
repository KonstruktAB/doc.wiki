## Supported external views
### `externalViews.Plan`
Includes all plans and whether they're active (non-archived).
```
PlanId    Name           IsActive    IsDefault
==============================================
1         Budget 2020    0           0
2         Budget 2021    0           0
3         Budget 2022    1           0
4         Budget 2023    1           1
```

### `externalViews.Reference`
Includes all references that may be used for value type data.
```
ReferencedId    PlanId    Name            Description
=============================================================
20              1         Actuals 2019    Numbers for FY2019
21              1         Actuals 2020    Numbers for FY2020
22              2         Actuals 2021    Numbers for FY2021
23              3         Actuals 2022    Last year's numbers
```

### `externalViews.vt_{ValueTypeId}`
A separate view will be generated for each value type. The default behavior is for the views to contain data from all active plans and a union of the dimensions used across the plans.

```
PlanId    ValueTypeId      Year    Month    DecimalValue
========================================================
3         PersonnelCost    2022    10       99500.00
3         PersonnelCost    2022    11       99500.00
3         PersonnelCost    2022    12       100250.00
4         PersonnelCost    2023    1        100250.00
4         PersonnelCost    2023    2        103050.00
```
**Other columns**
- These views also include a `CalculationId` column that will be used if a calculation has written to the value type.
- For text value types the view will have a `StringValue` column instead of `DecimalValue`.
- For date/time-based types the view will have a `DateValue` column (in UTC).
- The view will also include an `EditTime` column with the last time the value was changed.
- Views may also include an `EditState` column. This describes the type of change last made to the row value, where
  - `0`: The value is "suggested", i.e. was recently created in the admin user interface or imported through an integration.
  - `10`: The value has been set through an end user app.
  - `30`: The value was set by a calculation.

If needed the system can be configured to generate different value type views for different plans.

### `externalViews.vtr_{ValueTypeId}`
Similar to value type views but for reference data.

```
PlanId    ReferenceId    ValueTypeId    Year    Month    DecimalValue
=====================================================================
1         21             Sales          2020    11       30990500.00
1         21             Sales          2020    12       31990500.00
2         22             Sales          2021    11       42100250.00
2         22             Sales          2021    12       43100250.00
3         23             Sales          2022    1        44103050.00
```
**Note**  
Data from point-in-time references is not listed in these views but can be retrieved by querying the value type views directly (see *Querying historical (point-in-time) data*).

### `externalViews.d_{DimensionId}`
A separate view will be generated for each dimension. Similar to value types the default behavior is for the views to contain data from all active plans and a union of the dimension properties.

```
PlanId   DimensionId   Code   Name       Status_Code   Status_Name   Country_Code   Country_Name
=================================================================================================
2        Project       123    Proj 123   2             Finished      SE             Sweden
2        Project       456    Proj 456   2             Finished      SE             Sweden
3        Project       789    Proj 789   1             In progress   DE             Germany
4        Project       111    Proj 111   0             Not started   SE             Sweden
4        Project       222    Proj 222   0             Not started   US             United States
```
**Other columns**
- The view will also include an `EditTime` column with the last time the value was changed.

If needed the system can be configured to generate different dimension views for different plans.

## Querying historical (point-in-time) data
Konstrukt stores historical data for all views so it's possible to query a snapshot of the data as it looked at a specific point in time.

**T-SQL**
```
-- The PersonnelCost value type data as it stood at June 1st (UTC)
select * from externalViews.vt_PersonnelCost for system_time as of '2023-06-01 00:00:00'
```

## Notes
### Other views
Additional views can be created if needed for certain scenarios, for instance views for listing apps, app statuses or access groups. These views are however not guaranteed to be as stable as the views listed above.

There is also an `externalViews.Metadata` view that can be queried to list all available views. Note that this view is only provided for troubleshooting purposes and its contents and availability may change in future versions.

### Filtering
The value type and dimension views can be filtered to only include data from specific plans, for instance a certain range, only the default plan or to include archived plans.

### Compatibility with pre-existing external views
The external views are normally in the `externalViews` schema. Some databases had support for an earlier version of the views however and these databases use the `dbo` schema instead with names prefixed by `vw_external_`.

These external views will mostly remain the same, except:
- `PlanLineId` has been removed from value type views.
- `DimValueId`/`Id` has been removed from dimension views.
- Names are always included for dimension properties (previously called dim tags).