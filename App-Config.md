In this document, a guide to configure Apps in Konstrukt is presented.

## 1. Name and Description of App
_ID_ should correspond to _AppID_ in the database as well as to the name of the XML-file. _Name_ is presented up to the left inside the application and in the "info"-tab to the right, also _Description_ is presented in the "info"-tab. Example 1a presents what the initial rows could look like. If the app should support decline of individual accessgroups, then include AllowPartialUserFlow="true".

_Example 1a_

```xml
<App ID="Konstrukt_Std_App_Kontobudget" Name="Kontobudget" Description="Budgetering av intäkter och kostnader">
<Config>
```



## 2. DataSet
The data which will be presented in the app is specified in _DataSet_, where every view (grid) in the app corresponds to a specific DataSet. How data should be grouped and which ValueTypes to include are defined in the DataSet (See example 2). Moreover, the following things are specified in a DataSet:   

**General** – Every DataSet has to be assigned an _Id_ and a _Name_ (Example 2a).

**Groupings** – Group data is done by the use of _Dimensions_, _ValueTypes_ and _DimTagGroups_. _Name_ has to be defined (Example 2a). 
	- To group data by a Dimension, set _Value_ to the id of the dimension. Default is display just DimValueName, to also show  DimValueNo set _IncludeDimValueNo_ to "True". Display DimValueNo could be useful when managing a dimension like Account, where DimValueNo potentially contains the account number. 
	- To group data by a ValueType, set _Value_ to "ValueTypeId". 
	- To group data by a DimTagGroup, set _Value_ to "DimTagNo", _DimensionId_ to id of related dimension and _DimTagGroupId_ to id of that specific DimTagGroup.

**Filters** – In a DataSet it is possible to exclude certain data by applying a filter, this is done by using specific DimTags or DimensionValues (Notice: This is not the filter managed by the user in the application, this is a static filter where excluded data is not available to the user). Using DimTags; set _DimensionId_ to Id of related Dimension, _DimTagGroupId_ to Id for belonging DimTagGroup, and then specify desired DimTags by _Name_ and _Value_ (Example 2a). 

**ValueTypes** – Every DataSet contains at least one ValueType, here is _Name_ required and _Value_ is specified as the Id of the ValueType (Example 2a). How the ValueType is aggregated has to be specified as well, as a sum or an average, where _Aggregation_ either should take on the value of "Sum" or of "Avg".  In addition to this, there are some other attributes which could be specified as well (optional):
	- _SpreadValue_ - defines the distribution approach. Possible values: Proportional = "0", Even = "1", SetValue = "3".
	- _AggregateExpression_ - **Description**. Possible values: "AETG"

_Example 2a_
```xml
  <DataSet Id="0" Name="Sales">
        <Groupings>
          <Initial>
            <Grouping Name="DimTag" Value="DimTagNo" DimensionId="Product" DimTagGroupId="6" />
            <Grouping Name="DimTag" Value="DimTagNo" DimensionId="Customer" DimTagGroupId="19" />
            <Grouping Name="Sales Responsible" Value="SalesResponsible" IncludeDimValueNo="False" />
            <Grouping Name="Customer" Value="Customer" IncludeDimValueNo="True" />
            <Grouping Name="Product" Value="Product" IncludeDimValueNo="True" />
            <Grouping Name="Company" Value="Company" IncludeDimValueNo="True" />
          </Initial>
        </Groupings>
         <Filters>
          <Filter>
            <DimTags DimensionId="Product" DimTagGroupId="28">
              <DimTag Name="Yes" Value="1"></DimTag>
            </DimTags>
            <Dimensions>
              <Dimension Name="Company" Value="Company">
               <DimensionValue Value="249" />
               <DimensionValue Value="258" />
               <DimensionValue Value="260" />
               <DimensionValue Value="265" />
              </Dimension>
            </Dimensions>
          </Filter>
        </Filters>
        <ValueTypes>
          <ValueType Aggregation="Sum" Name="" Value="ExternalNetSales" />
        </ValueTypes>
      </DataSet>
```

          
**InitialValues** – In a DataSet it is possible to specify how the numbers in the grid should be complemented by zeros. This could be applied in order to avoid cells without data, e.g. if there is just data for three out of twelve months in the database. Another purpose of this function would be to make it possible for all users to budget on certain dimensionvalues, like accounts, without having data from start (without InitialValues would accounts without data not be visible). To activate InitialValues, set _Enabled_ to "True". Furthermore, depending on situation should _DimensionId_ be specified as the Id for that dimension and _Values_ as DimValueNo for desired dimensionvalues. If the Dimension controls the app access, dimensionvalues should not be specified. 

If the app already has data and you want to have initialvalues on existing combinations of data you only need to specify the dimension that should be expanded. For example if the dimensions are: Ansvar, Verksamhet and Konto and there is data on Ansvar 100 and Verksamhet 40,41,51,52 and you want to expand all Konto on these combinations only the dimension Konto is needed in initialvalues, see Example 2b.

_Example 2b_
```xml
<InitialValues Enabled="True">
   <Dimensions DimensionId="Konto"></Dimensions>
</InitialValues>
```
To add initialvalues in based on reference data, see Example 2c. Id refers to the Id of the reference. The dataset will expand according to the reference data.

_Example 2c_
```xml
<InitialValues Enabled="True"> 
   <References> 
     <Ids>42</Ids> 
   </References> 
</InitialValues>
```
If you have dimension Customer on rows and dimension Product pivoted, you may want to expand dataset on Product to make sure that it is possible to plan on all "your" products and customers listed. You can't specify dimvalues for Product because different users can have different products, and if you put initialvalues on Product without specifying dimvalues you will get all Products in the dimension. In order to just expand on the products that are in your dataset, you can use the attribute _TakeFromDataSet_ (example 2d).

_Example 2d_
```xml
 <InitialValues Enabled="True">
          <Dimensions DimensionId="Product" TakeFromDataSet="true"></Dimensions>
 </InitialValues>
```
**LockedValues** – It is possible to lock specific dimvalues, e.g. lock certain months during forecast (example 2e). 

_Example 2e_
```xml
<LockedValues Enabled="True">
           <Dimensions DimensionId="Verksamhet">
               <Values>35</Values>
               <Values>36</Values>
           </Dimensions>
</LockedValues>
```
It is also possible to lock based on a dimtaggroup or ValueTypeId, see example 2f.

_Example 2f_
```xml
<LockedValues Enabled="True">
           <Dimensions DimensionId="ValueTypeId"> 
               <Values>TimprisBefKund</Values> 
           </Dimensions>
           <Dimensions DimensionId="Konto" DimTagGroupId="38">
               <Values>32</Values>
           </Dimensions>
</LockedValues>
```
**Expressions** – 

_Example 2g_
```xml
<Expressions>
          <Dimensions DimensionId="Period">
            <Expression Precision="1" Format="2" Aggregation="Sum" DimValueName="Jan-Jun" DimValueNo="0JanJun" Value="([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6])/ ([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6] + [Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])" />
            <Expression Precision="1" Format="2" Aggregation="Sum" DimValueName="Jul-Dec" DimValueNo="0JulDec" Value="([Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])/ ([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6] + [Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])" />
            <Expression Precision="1" Format="2" Aggregation="Avg" DimValueName="Difference" DimValueNo="0" Value="[Period.0JanJun] - [Period.0JulDec]" />
          </Dimensions>
          <Dimensions DimensionId="ValueTypeId">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Summa basvärde" DimValueNo="SummaBasvarde" Value="[ValueTypeId.BasvardeMark]+[ValueTypeId.BasvardeByggnad]" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="7012" DimValueNo="7012" Value="[Tjanst.5] == null ? [ValueTypeId.Summa] : 0 " />
          </Dimensions>
          <Dimensions DimensionId="DataType">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Diff fg år" DimValueNo="Diff1" Value="[DataType.Plan] - [DataType.Reference_3]" />
          </Dimensions>
        </Expressions>
```


## 3. Filter
It is possible for a user to filter data by Dimensions and DimTagGroups. To specify the Dimensions and DimTagGroups that should be included in the filter, Id for each one of them are required (see example 3). It is also possible to present DimValueName before DimValueNo in filter by ShowNameFirst="true", default is DimValueNo before DimValueName.

_Example 3_

```xml
<Filter>
		<DimTagGroups>6</DimTagGroups>
		<Dimensions ShowNameFirst="true">Person</Dimensions>
		<Dimensions>Period</Dimensions>
</Filter>
```

## 4. Reference
Considering reference data, _Id_ corresponds to ReferenceId in the database and _Name_ is presented in the app. Multiple reference datasets can be stated, where it is possible to pre-select one of them to be displayed when opening the app. To pre-select a reference dataset set _Selected_ to "True", if no one is pre-selected then the first one stated will be chosen. See example 4.

_Example 4_

```xml
<References>
      <Reference Id="1" Name="R12" Selected="true"/>
      <Reference Id="2" Name="Fg år"/>
</References>
```

## 5. Components
An app consists of components specifying how the app content should be structured and look like. Every grid in the app corresponds to a specific component, but also the section where the user manually can add/remove/move dimvalues is specified by separate components. Hence, this document distinguish between Component - Grid (5.1) and Component - DimValue (5.2).

### 5.1 Component - Grid
First of all, an _Id_ of the component have to be specified. A _Title_ (presented in the list of views, if app got more than one view/grid) and a _Description_ (presented when hoover over "i"-icon in grid) are required. Regarding Component - Grid, set _Type_ to "Konstrukt_Std_PivotTable" (see example 5). In addition, there is a lot of settings and alternatives possible to specify:

* 	_Pivote_ – enable transformation of data from row to column. Values: "True","False"
*	_EnableSumField_ – if column with "Total" should be presented or not. Values: "True","False"
*	_GroupView_ – enable grouping of rows in grid, then possible to extract to see details on row level.
Use case could be to group accounts. Values: "True", "False"
*	_CategoryHeader_ – if an additional header above column headers should be displayed. Values: "True", "False"
*	_RowAggregation_ – how the total column (if any) should be aggregated. Values: Sum = "0", Min = "1", Max = "2", Average = "3"
*	_EnableComments_ – enable cell comments. Values: "True", "False"
*	_FooterDivider_ – a number the footer should be divided by. Values: A number, e.g. "100".
*	_FooterTitle_ – what title the footer should have. Values: Anything, e.g. "Total"
*	_ShowColumnFooter_ – if a footer should exist. Values: "True", "False"
*	_EditColumnFooter_ – if footer should be editable. Values: "True", "False"
*	_ShowPivotedReferences_ – if pivoted references should be displayed. Values: "True", "False"
*	_FillZeroValuesOverPivotables_ – set "True". Note that this **must** be included.  (will be removed)
*	_EnableTogglePivotReferences_ – if it should be possible to pivot references. Values: "True", "False"
*	_TogglePivotedReferencesButtonTitle_ – what text should be displayed when hoover over "Pivot reference" button. Values: Anything, e.g. "Show references per month"
*	_ViewPrecision_ – number of decimals presented. Values: Integers, >_ 0.
*	_EditPrecision_ – number of decimals editable. Values: Integers, >_ 0.
*	_SumFieldSpread_ - spread on row total, overwrites SpreadValue on ValueType. Values: Proportional = "0", Even = "1", SetValue = "3".
*	_NewValuesTagByDimensionId_ - **Description**
*	_NewValuesTagByDimTagGroup_ - **Description**
*	_NewValuesTagByDestinationDimensionId_ - **Description**
*	_SecondGroupingSortOrder_ – enables column sorting. Values: Ascending = ”asc”, Descending = ”desc”
*	_DataIncludesReferences_ - set to "True" if references are in use. 
*	_EditAggregateHeaders_ – **Description**
*	_SortFirstGroupingByDimValueName_ - Sorts first column by DimValueName. true/false
*	_SortSecondGroupingByDimValueName_ - Sorts second column by DimValueName. true/false

_Example 5_

```xml
<Component Id="0" Name="Timmar" Description="Fördelning av timmar" Type="Konstrukt_Std_PivotTable" Title="Timmar" >
      <Config
        Pivote="True"
        EnableSumField="False"
        GroupView="True"
        CategoryHeader="False"
        RowAggregation="0"
		EnableComments="False"
		ShowPivotedReferences="True"
		ShowColumnFooter="True"
		EditColumnFooter="False"
		SecondGroupingSortOrder="asc" FillZeroValuesOverPivotables="True">
```

### 5.1.1 Specify DataSet
From earlier specified DataSets, choose **one** to use in the component and **one** (optional, but max one) to use for reference data. See example 6. 

_Example 6_

```xml
<Datasets>
         <DataSet Id="0"/>
</Datasets>
<ReferenceDatasets>
          <ReferenceDataset Id="1"/>
</ReferenceDatasets>
```

### 5.1.2 Pivotable:s and Groupable:s (lägga till vad Title gör, PivotItemDisplayName, hidden)
To determine how data should be structured and presented in the grid, it is required to specify how data is pivoted (columns) and grouped (rows). An example for accounting could imply: to pivot a dimension "Period" and group by a dimension "Account".
* **Pivotable** – Dimensions and ValueType:s can be pivoted, _Value_ should either be set to the DimensionId (if a dimension is pivoted) or to "ValueTypeId" (if ValueTypes are pivoted). If you would like to pivot ValueTypes (and they are more than one) and the dimension "Period", you could use _subFields_ (see example 7). In this case would these valuetypes be presented under every month (two levels of header). If you have more than one Pivotable and don’t want duplicated Summary columns you need to specify include=”False” (small letters on the property) on the last Pivotable.
* **Groupable** –  Dimensions and ValueType:s can be grouped, _Value_ should either be set to the DimensionId (if data is grouped by a dimension) or to "ValueTypeId" (if data is grouped by ValueTypes). If ColumnSortOrder is not in use, then _Name_ will determine column name of the groupable dimension (default is name of the ValueType). Sometimes it could also be necessary to group data by a certain dimension without presenting this dimension in the grid (when?), then set _Hidden_ to "True" (not necessary when ColumnSortOrder is specified).  

_Example 7_

```xml
 <Pivotables>
          <Pivoteable Value="Period" subFields="EmploymentRate,Salary" />
          <Pivoteable Value="ValueTypeId" subFields="EmploymentRate,Salary" />
 </Pivotables>
 <Groupables>
          <Groupable Value="Employee" />
          <Groupable Name="Business Unit" Value="BusinessUnit"  />
 </Groupables>
```

_Example 8_
```xml

```

### 5.1.3 Expressions
Based upon specified ValueTypes, it is possible to create _Expressions_. A user case could be budgeting for personell and you would like to present salaries incl. yearly raise, which would be based upon the ValueTypes Salary and Pay Increase Ratio (See example 9). Specifying Expression requires a _Title_ which will represent the column name, and how _Aggregation_ should be done is required as well. In addition, it is possible to specify a category name (optional) which will be presented above the column name. The actual expression is specified as _Value_, where ValueTypes are combined with operations (+, -, *, / etc.) and numbers (See example 9). Furthermore, the expressions need a _Name_ which will be referred to later on when specifying columns. 

_Example 9_ 

```xml
<Expressions>
          <Expression Name="E1" Value="[Salary]*(1+[PayIncreaseRatio])" 
           Title="Salary incl. yearly raise" Aggregation="Sum" CategoryName="Lön">
          </Expression>
</Expressions>
```

Note that in some apps it is necessary to include checks for null, 0 or undefined values. Here is an example which uses the formula if B is 0. The formula works like this: ```<condition> ? <true part> : <false part>```

```xml
<Expressions>
          <Expression Name="E1" Value="[B] == 0 ? 0 : [A]/[B]" 
           Title="Product of A over B" Aggregation="Sum" CategoryName="Category">
          </Expression>
</Expressions>
```
Nest expressions like so. Note that the expression is acceassable through [ValueTypeId.DimValueNo], ie [ValueTypeId.semestertimmar] in this case
```xml
<Expressions>
          <Dimensions DimensionId="ValueTypeId">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Semester (Timmar)" DimValueNo="semestertimmar" Value="[ValueTypeId.Semester]*8*30" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Planerbar Tid (Timmar)" DimValueNo="planerbartid" Value="[ValueTypeId.Normaltid]-[ValueTypeId.semestertimmar]-[ValueTypeId.ATK]-[ValueTypeId.Sjukfranvaro]*([ValueTypeId.Normaltid]-[ValueTypeId.semestertimmar]-[ValueTypeId.ATK])" />
          </Dimensions>
        </Expressions>
```
### 5.1.4 AggregationExpressions
In order to make aggregate headers aggregate is a specific manner an AggregationExpressions needs to be created. See example below of how to calculate a diff footer in percentage if and only if there are any values

```xml
<Expressions>
  <Expression Name="ESumB" Value="[40]+[60]" Title="Budget" FormatCode="0" Aggregation="Sum" CategoryName="Total" ViewPrecision="0"></Expression>
  <Expression Name="ESumU" Value="[40R]+[60R]" Title="Utfall" FormatCode="0" Aggregation="Sum" CategoryName="Total" ViewPrecision="0"></Expression>

  <Expression Name="EJMFProcentTot" Value="[ESumB] == 0 ? 0 : [ESumU]/[ESumB] " Title="Utfall" FormatCode="2" Aggregation="Sum" CategoryName="Total" ViewPrecision="1" AggregationExpression="AEJMFProcentTot"></Expression>
</Expressions>
        
<AggregationExpressions>
  <AggregationExpression Name="AEJMFProcentTot" Value="[ESumU]/[ESumB]" FormatCode="2"></AggregationExpression>
</AggregationExpressions>

```
### 5.1.5 ColumnSortOrder
In some cases it can be necessary to specify the columns and in which order they should be presented, this is done by using ColumnSortOrder. Dimensions, ValueTypes and Expressions can be specified in ColumnSortOrder. If using Expressions in ColumnSortOrder you also have to specify columns for the ValueTypes which the expression is based upon, but it is possible to hide columns by using Visible="False". To specify a total column (Summaryfield), Subfields is required in Pivotables ("total column" is default if not using ColumnSortOrder). 

_Example 11_

``` xml
<ColumnSortOrders>
          <ColumnSortOrder Name="Employee" Value="Employee" />
          <ColumnSortOrder Name="Business" Value="Business" />
          <ColumnSortOrder Name="Salary" Value="Salary" />
          <ColumnSortOrder Name="Salary incl. yearly rise" Value="E1" />
          <ColumnSortOrder Name="Vacation Days" Value="VacationDays" />
          <ColumnSortOrder Name="Pay Increase Ratio" Value="PayIncreaseRatio" Visible="False" />
        </ColumnSortOrders>
```
### 5.1.6 Rules

_Example 12_

``` xml
<Rules>
	<Rule Name="SummaryCheck" Value="[SUMMARYFIELD.FTE]+[SUMMARYFIELD.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[1.FTE]+[1.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[2.FTE]+[2.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[3.FTE]+[3.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[4.FTE]+[4.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[5.FTE]+[5.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[6.FTE]+[6.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[7.FTE]+[7.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[8.FTE]+[8.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[9.FTE]+[9.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[10.FTE]+[10.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[11.FTE]+[11.Foraldraledighet] &lt;= 100" />
	<Rule Name="SummaryCheck" Value="[12.FTE]+[12.Foraldraledighet] &lt;= 100" />
</Rules>
```

### 5.1.7 Mandatory Filter Selection
It is possible to require one or more dimension values in the app filter

```
<RequiredFilterSelections>
            <RequiredFilterSelection Name="Filter" Value="Period" Message="Gör ett månadsurval" MaxSelections="100" />
        </RequiredFilterSelections>
```




### 5.2 Component - DimValue
As previous mentioned, the section in apps where it is possible to add/move/remove dimvalues consist of components. The components need an _Id_ and a _Type_, where type either should be set to "Konstrukt_Std_Add_Dim_Value" (if add), "Konstrukt_Std_Move_Dim_Value" (if move) or "Konstrukt_Std_Remove_Dim_Value" (if remove).  Furthermore should _Title_ and _Description_ be specified, where the description is presented to the user when adding/moving/removing a dimvalue. In all these three types of components a _DimensionId_ should be set as well, determining what will be presented as headline (next to "Reference" in toolbar).

### 5.2.1 Add dimvalue (lägg till limit/exclude on valuetype, ignorecheckaccess)
A component for adding a dimvalue could look in different ways, but they often consist of two major parts; specifying dimensions and specifying valuetypes.

Dimensions could be specified in three ways, either by (1) having the user type in a new dimensionvalue (_NewDimensionValue_), (2) having the user select an existing dimensionvalue (_Dimensions_) or (3) specify dimensionvalues in app-config (_FixedDimensions_). All three types are often combined when creating a component for adding dimvalues and they all need a _DimensionId_ specified as well as a _Name_ (right now does NewDimensionValue require Title and Description as well, but this should be removed). The name is presented in the box where the user types or selects a dimvalue. For a NewDimensionValue the user inserts a DimValueName, if it is desirable to also let the user insert DimValueNo set _SpecifyDimValueNo_='1' (SpecifyDimValueNo is not required to specify, DimValueNo will simply be randomly generated by default). It is also possible to hide DimValue in drop down list by specifying _HideDimValueNo_='1'. Further it is possible to sort by DimValueNo if desired using _SortByDimValueNo="true"_. Regarding existing dimvalues being selected by the user it is necessary to choose if the user should be able to choose one or multiple dimvalues, this is done by using _MultiSelect_ where '0' = Only one dimvalue and '1' = Multiple dimvalues.

Example 13 represents an  "add dim value"-component in an app where it is possible to add a new employee (NewDimensionValue) and choose a cost centre which he or she will belong to (Dimensions), the example also presents how dimvalues for "Period" is specified directly in app-config (FixedDimensions) which is a common case. 

The other major part of the "add dim value"-component is specifying the Valuetypes, where _Id_ should correspond to a ValueTypeId. For every specific Valuetype required dimensions have to be specified, important is that these dimensions match with the dimensions specified earlier on in this component. In addition to this, the default decimalvalue has to be specified as well. 

_Example 13_ 

``` xml
<Component Id="AddDimValue" Type="Konstrukt_Std_Add_Dim_Value" Description="Add a new employee" Title="Employee">
      <Config DimensionId="Employee">
        <NewDimensionValue DimensionId="Employee" Title="Name" Name="Employee" Description="Specify name of employee" SpecifyDimValueNo="1"></NewDimensionValue>
        <Dimensions DimensionId="CostCentre" Name="Cost Centre" MultiSelect="0" HideDimValueNo="1" SortByDimValueNo="true">
           <LimitedDimTagGroups DimTagGroupName="Active_Costcenters">
             <DimTags>Active</DimTags>
          </LimitedDimTagGroups>
        </Dimensions>
        <FixedDimensions DimensionId="Period" Name="Period">
          <Values>1</Values>
          <Values>2</Values>
          <Values>3</Values>
          <Values>4</Values>
          <Values>5</Values>
          <Values>6</Values>
          <Values>7</Values>
          <Values>8</Values>
          <Values>9</Values>
          <Values>10</Values>
          <Values>11</Values>
          <Values>12</Values>
        </FixedDimensions>
 <DimTags DimensionId="Kategori" DimTagGroupName="CostCentre">
          <GetFromDimension>CostCentre</GetFromDimension>
        </DimTags>
        <ValueTypes Id="Salary">
          <Dimensions>Employee</Dimensions>
          <Dimensions>CostCentre</Dimensions>
          <DecimalValue>0</DecimalValue>
        </ValueTypes>
        <ValueTypes Id="FTE">
          <Dimensions>Employee</Dimensions>
          <Dimensions>Period</Dimensions>
          <Dimensions>CostCentre</Dimensions>
          <DecimalValue>1</DecimalValue>
        </ValueTypes>
      </Config>
</Component>
```
If the dimvalue added belongs to a dimension which determines access, then it is possible to select a user who should have the access and to which app. When specifying app, the value should correspond to AppId in database. See example 14 to get more details of how to set access for an added dimvalue.
LimitedDimTagGroups controls list based on items in tag group

_Example 13-2_ 

``` xml
 <Component Id="AddDimValue" Type="Konstrukt_Std_Add_Dim_Value" Description="Lägg till bidrag på skola från lista" Title="Befintliga bidrag">
      <Config DimensionId="Bidrag">
        <Dimensions DimensionId="Ansvar" Name="Ansvar" MultiSelect="0"></Dimensions>
        <Dimensions DimensionId="Bidrag" Name="Bidrag" MultiSelect="0" RefreshOnSubmit="1">
          <DependentDimensions>Ansvar</DependentDimensions>
          <DependentDimensions>Central</DependentDimensions>
          <ExcludeDimValuesOnExistingValueTypes>OvrigBidrag</ExcludeDimValuesOnExistingValueTypes>
        </Dimensions>
        <FixedDimensions DimensionId="Central" Name="Central">
          <Values>1</Values>
        </FixedDimensions>
        <ValueTypes Id="OvrigBidrag">
          <Dimensions>Ansvar</Dimensions>
          <Dimensions>Bidrag</Dimensions>
          <Dimensions>Central</Dimensions>
          <DecimalValue>0</DecimalValue>
        </ValueTypes>
      </Config>
    </Component>
``` 
Example illustrating a component configured not to show values that are already added to "OvrigBidrag" and the list of possible Bidrag's changes when switching Ansvar or Central.

_Example 14_

``` xml

<Extensions Id="AddUserAccess" Name="Add User and App Access" Description="" Title="Add User Access" Type="Dropdown">
          <Users Name="User" Title="Select User that will get access" Description="" MultiSelect="0" />
          <Applications>Demo_Employees</Applications>
</Extensions>

```
A longer list of existing attributes is listed below (https://github.com/KonstruktAB/Konstrukt/issues/605):

* **DefaultSettings** 
	- Not currently used
* **Config** 
	- Not currently used
* **NewDimensionValue** (1): Adds a free text input field which enables adding a dimension value not already in the registry.
	- DimensionId {string}: The unique identifier of the Dimension to add
	- Name {string}: The name of the of the dimension, will be use for labels etc.
	- Description {string}: End user description that will be shown on hovering.
* **Dimensions** (*): Adds one or more select element with dimension value options base on current user access.
	- DimensionId {string}: The unique identifier of the Dimension of the Dimension values to select.
	- Name {string}: The name of the dimension, will be used for labels etc.
	- Description {string}: End user description that will be shown on hovering.
	- MultiSelect {boolean}: Whether to use multi select to enable selecting multiple dimension values or single select.
	- IsTarget {boolean}: Used for move dim value only. Whether this dimension is supposed to be the targeted dimension, which indicates the dimension value to actually move. Examples include moving and employee an employee from point A to B. Note that this is mandatory for movedimvalue...
	- RefreshOnSubmit {boolean}: It will trigger data reloads for other dimensions with the same DimensionId, this functionality works cross components. Also when used in move dimension value IsTarget is which dimension value to actually move, ie such as an employee.
	- IgnoreCheckAccess {boolean}: Whether this dimension should base its list on accessable dimension values or not. When ommitted access will be checked.
	- LimitDimValuesOnExistingValueTypes (*) {string}: Limits the dimension values that will be fetched to this select to those that have budget data for the provided ValuetypeId.
	- ExcludeDimValuesOnExistingValueTypes (*) {string}: Excludes the dimension values that have budget data for provided ValueTypeId.
* **FixedDimensionValues** 
	- These values are not selected from user input but rather coded into the configuration file so that every time we add a dimension value these are added.
* **ValueTypes** 
	- When adding a new dimension value, it is added to one or more valuetypes. For each value type defined we reference the dimensions to bu used as defined in Dimensions and fixed dimensions.
* **Dimtags** 
	- It is possible to tag a dimension value.
* **Extensions** (*): Defines an optional part of the config. Examples include adding consultant valuetypes to an employee.
	- Id {string}: The unique identifier of this extension.
	- Name {string}: Used as a label in e.g the Checkbox extension.
	- Description {string}: End user description that will be shown on hovering.
	- Type {string}: The type of the extension, currently "Radio" and "Checkbox".
	- Dimensions (): Requires Checkbox extension, see Dimensions under Config for more info.
	- Options (*):
		- Action {string}: Name of the action that will be selected.
		- Description {string}: End user description that will be shown on hovering.


### 5.2.2 Move DimValue
``` xml
<Component Id="MoveDimValue" Type="Konstrukt_Std_Move_Dim_Value" Description="Här kan du byta tjänst på en anställd" Title="Tjänst">
      <Config DimensionId="Anstalld" DefaultAction="Move">
        <Dimensions Name="Anstalld" DimensionId="Anstalld" Title="Namn" Description="Namn på personen som ska byta tjänst" MultiSelect="0" RefreshOnSubmit="1">
          <LimitDimValuesOnExistingValueTypes>Manadslon</LimitDimValuesOnExistingValueTypes>
        </Dimensions>
        <Dimensions Name="Tjänst" DimensionId="Tjanst" Title="Namn" Description="Tjänst" MultiSelect="0" IsTarget="1" IgnoreCheckAccess="1"></Dimensions>
      </Config>
    </Component>
``` 
### 5.2.3 Remove DimValue

``` xml

<Component Id="RemoveDimValue" Type="Konstrukt_Std_Remove_Dim_Value" Description="Här har du möjlighet att ta bort en anställd." Title="Anställd">
      <Config DimensionId="Anstalld">
        <Dimensions DimensionId="Anstalld" Name="Namn" Description="Ange namn på personen du vill ta bort" MultiSelect="0" RefreshOnSubmit="1">
          <LimitDimValuesOnExistingValueTypes>Manadslon</LimitDimValuesOnExistingValueTypes>
        </Dimensions>
      </Config>
    </Component>
```

### 5.3 New grid
``` xml

<DataSet Id="2" Name="name2">
        <Groupings>
          <Initial>
            <Grouping Name="Enhet" Value="DimTagNo" DimensionId="Enhet" DimTagGroupId="3" />
            <Grouping Name="Finansiär" Value="Finansiar" IncludeDimValueNo="True" />
            <Grouping Name="Enhet" Value="Enhet" IncludeDimValueNo="True" />
            <Grouping Name="SyssEnhet" Value="SyssEnhet" IncludeDimValueNo="True" />
            <Grouping Name="Aktivitet" Value="Aktivitet" IncludeDimValueNo="True" />
          </Initial>
        </Groupings>
        <LockedValues Enabled="True">
           <Dimensions DimensionId="Verksamhet">
               <Values>35</Values>
           </Dimensions>
        </LockedValues>
        <Expressions>
          <Dimensions DimensionId="Period">
            <Expression Precision="1" Format="2" Aggregation="Sum" DimValueName="Jan-Jun" DimValueNo="0JanJun" Value="([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6])/ ([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6] + [Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])" />
            <Expression Precision="1" Format="2" Aggregation="Sum" DimValueName="Jul-Dec" DimValueNo="0JulDec" Value="([Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])/ ([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6] + [Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])" />
            <Expression Precision="1" Format="2" Aggregation="Avg" DimValueName="Difference" DimValueNo="0" Value="[Period.0JanJun] - [Period.0JulDec]" />
          </Dimensions>
          <Dimensions DimensionId="ValueTypeId">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Summa basvärde" DimValueNo="SummaBasvarde" Value="[ValueTypeId.BasvardeMark]+[ValueTypeId.BasvardeByggnad]" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="7012" DimValueNo="7012" Value="[Tjanst.5] == null ? [ValueTypeId.Summa] : 0 " />
          </Dimensions>
          <Dimensions DimensionId="DataType">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Diff fg år" DimValueNo="Diff1" Value="[DataType.Plan] - [DataType.Reference_3]" />
          </Dimensions>
        </Expressions>
        <Filters>
          <Filter>
            <DimTags />
            <Dimensions />
          </Filter>
        </Filters>
        <ValueTypes>
          <ValueType Aggregation="Sum" Name="Budgetram" Value="FinansiarEnhet" />
        </ValueTypes>
</DataSet>
<References>
      <!-- <Reference Id="3" Name="Ack. Utfall 2018 (tkr)" Selected="true" /> -->
      <Reference Id="3" Name="Fg år (tkr)" />
</References>
    <Component Id="3" Type="Grid" Title="Sammanställning Fördelning" DatasetId="2" EnableUserConfig="true" EnableRowTotals="false">
      <Groupings Value="Finansiar" />
      <Groupings Value="Enhet_3" />
      <Groupings Value="Enhet" />
      <Intermediaries Value="Aktivitet" />
      <Pivots Value="DataType" />
      <RequiredFilters Name="Filter" Value="Period" Message="Gör ett månadsurval" MaxSelections="1" />
      <Footer Visible="True"></Footer>
    </Component>
```