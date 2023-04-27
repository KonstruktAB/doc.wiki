In this document, a guide to configure Apps in Konstrukt is presented.

## 1. Name and Description of App
_ID_ should correspond to _AppID_ in the database as well as to the name of the XML-file. _Name_ is presented up to the left inside the application and in the "info"-tab to the right, also _Description_ is presented in the "info"-tab. Example 1a presents what the initial rows could look like. If the app should support decline of individual accessgroups, then include AllowPartialUserFlow="true".

_Example 1a_

```xml
<App ID="Konstrukt_Std_App_Kontobudget" Name="Kontobudget" Description="Budgetering av intäkter och kostnader">
<Config>
```



## 2. DataSet
The data which will be presented in the app is specified in _DataSet_, where every view (grid) in the app corresponds to a specific DataSet. A DataSet is structured according to the sections _Groupings, Filters, ValueTypes, InitialValues, LockedValues,_ and _Expressions_.   

**General** – Every DataSet has to be assigned an _Id_ and a _Name_ (Example 2a).

**Groupings** – Group data is done by the use of _Dimensions_, _ValueTypes_ and _DimTagGroups_. _Name_ has to be defined (Example 2a). 
	- To group data by a Dimension, set _Value_ to the id of the dimension. Default is display just DimValueName, to also show  DimValueNo set _IncludeDimValueNo_ to "True". Display DimValueNo could be useful when managing a dimension like Account, where DimValueNo potentially contains the account number. You can also use SortByDimValueNo to sort by forex employee number rather than name of employee. Other areas of use is month where sort should be by month number and we normally only show month name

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
            <Grouping Name="Sales Responsible" Value="SalesResponsible" SortByDimValueNo="true" IncludeDimValueNo="False" />
            <Grouping Name="Customer" Value="Customer" IncludeDimValueNo="True" />
            <Grouping Name="Product" Value="Product" IncludeDimValueNo="True" />
            <Grouping Name="Company" Value="Company" IncludeDimValueNo="True" />
          </Initial>
        </Groupings>
        <Filters>
          <Filter>
            <DimTags DimensionId="Period" DimTagGroupId="3">
              <DimTag Name="Yes" Value="1" />
            </DimTags>
            <Dimensions>
              <Dimension Name="Aktivitet" Value="Aktivitet">
                <DimensionValue Value="0001" />
              </Dimension>
              <Dimension Name="Finansiar" Value="Finansiar">
                <DimensionValue Value="0" />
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

If the app already has data and you want to have initialvalues on existing combinations of data you only need to specify the dimension that should be expanded. For example if the dimensions are: Ansvar, Verksamhet and Konto and there is data on Ansvar 100 and Verksamhet 40,41,51,52 and you want to expand all Konto on these combinations only the dimension Konto is needed in initialvalues, see Example 2b _[Rory: shouldn't Konto be in the example below?]_.

_Example 2b_
```xml
        <InitialValues Enabled="True">
          <Set>
            <Dimensions DimensionId="Period">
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
            </Dimensions>
            <References>
              <Ids>93</Ids>
              <Ids>94</Ids>
              <Ids>95</Ids>
              <Ids>96</Ids>
            </References>
          </Set>
        </InitialValues>
```
To add initialvalues in based on reference data, see Example 2c. Id refers to the Id of the reference _[Rory: there's no Id in the example]_. The dataset will expand according to the reference data.

_Example 2c_
```xml
        <InitialValues Enabled="True">
          <Set>
            <Dimensions DimensionId="ValueTypeId">
              <Values>sgrad</Values>
              <Values>Manadslon</Values>
            </Dimensions>
          </Set>
        </InitialValues>
```
If you have dimension Customer on rows and dimension Product pivoted, you may want to expand dataset on Product to make sure that it is possible to plan on all "your" products and customers listed. You can't specify dimvalues for Product because different users can have different products, and if you put initialvalues on Product without specifying dimvalues you will get all Products in the dimension. In order to just expand on the products that are in your dataset, you can use the attribute _TakeFromDataSet_ (example 2d).

_Example 2d_
```xml
 <InitialValues Enabled="True">
       <Set>
          <Dimensions DimensionId="Product" TakeFromDataSet="true"></Dimensions>
<Dimensions DimensionId="Konto" DimTagGroupId="38">
               <Values>32</Values>
           </Dimensions>
       </Set>
 </InitialValues>
```
**LockedValues** – It is possible to lock specific dimvalues, Either you can e.g. lock certain months during forecast (Example 2e). In this case if DimTagGroup (135 = Locked month is indicated with a 1 then the value will be locked in that Period). This can also be combined with a valuetype and be grouped as a set(This is a grouped tag that can be used to group different combinations).  E.g., If a period is locked (Like the example 2e) then if there are more valutypes in the grid then all valuetypes that has the DimensionId=Period will be locked as well. 

_Example 2e_
```xml
       <LockedValues Enabled="True">
         <Set>
           <Dimensions DimensionId="Period" DimTagGroupId="135">
             <Values>1</Values>
           </Dimensions>
         </Set>
       </LockedValues>

```

One solution to just lock one valuetype in a grid can be seen in (Example 2f). We have 4 valuetypes in the grid. Kostnader, KostnaderRef, KostnaderBudgetRef and Kommentarer. KostnaderRef and KostnaderBudgetRef should be locked throughout the entire period, see set in (Example 2f). Kostnader should be locked only when the DimTagGroup (135 = Locked month is indicated with a 1 then the value will be locked in that Period) is locked, see set in (Example 2f).

_Example 2f_
```xml
<LockedValues Enabled="True">
 <Set>
   <Dimensions DimensionId="Period" DimTagGroupId="135">
     <Values>1</Values>
   </Dimensions>
   <Dimensions DimensionId="ValueTypeId">
     <Values>Kostnader</Values>
   </Dimensions>
 </Set>
 <Set>
   <Dimensions DimensionId="ValueTypeId">
     <Values>KostnaderRef</Values>
     <Values>KostnaderBudgetRef</Values>
   </Dimensions>
 </Set>
</LockedValues>

```

Another example would be to lock a specific dimension with hardcoded values one or more, not the best solution but can be handy in some cases. E.g. If a Dimension is locked on 2 values only then it will look like this(Example 2g or Example 2h). 

_Example 2g_
```xml
<LockedValues Enabled="True">
 <Set>
   <Dimensions DimensionId="Ar" >
    <Values>19</Values>
    <Values>20</Values>
   </Dimensions>
 </Set>
</LockedValues>

```

_Example 2h_
```xml
<LockedValues Enabled="True">
 <Set>
  <Dimensions DimensionId="Period" >
   <Values>jan</Values>
   <Values>feb</Values>
  </Dimensions>
 </Set>
</LockedValues>

```



**Expressions** – In dataset it is possible to calculate values using either a dimension, valuetypes or datatypes (either plan data or reference data) to formulate expressions. E.g. if you would like to present values aggregated for Jan-Jun resp. Jul-Dec, it is possible by forumlating two expressions with the dimension Period. See example 2i for syntax.

**DO NOT** use Format=0 in an expression, does not work.

_Example 2i_
```xml
<Expressions>

  <Dimensions DimensionId="Period">
    <Expression Precision="1" Format="2" Aggregation="Sum" DimValueName="Jan-Jun" DimValueNo="0JanJun" 
                Value="([Period.1] + [Period.2] + [Period.3] + [Period.4] + [Period.5] + [Period.6])" />
    <Expression Precision="1" Format="2" Aggregation="Sum" DimValueName="Jul-Dec" DimValueNo="0JulDec" 
                Value="([Period.7] + [Period.8] + [Period.9] + [Period.10] + [Period.11] + [Period.12])" />
  </Dimensions>

  <Dimensions DimensionId="ValueTypeId">
    <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Summa basvärde" DimValueNo="SummaBasvarde" 
                Value="[ValueTypeId.BasvardeMark]+[ValueTypeId.BasvardeByggnad]" />

    <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="7012" DimValueNo="7012" 
                Value="[Tjanst.5] == null ? [ValueTypeId.Summa] : 0 " />
  </Dimensions>

  <Dimensions DimensionId="DataType">
    <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Diff fg år" DimValueNo="Diff1" 
                Value="[DataType.Plan] - [DataType.Reference_3]" />
    <Expression Precision="2" Format="2" Aggregation="Avg" DimValueName="Diff fg år %" DimValueNo="Diff2" 
                Value="[DataType.Reference_14] == null ? 0 : ([DataType.Plan] == null ? 0 : ([DataType.Reference_14] == 0 ? 0 : ([DataType.Plan]/[DataType.Reference_14])))" />
  </Dimensions>          

</Expressions>
```
Handle "weighted" expressions, ie total A / total B. 

Normally expressions are evaluated separately for each row in the dataset and then the values for each row are totalled using the 'Aggregation' property. But if you're calculating a ratio you sometimes need to aggregate the rows first and then evaluate an expression using the totals. If you use Aggregation=Sum and a Value like '[DataType.Plan]/[DataType.Reference_14])' then the expression is calculated separately per row and the resulting ratio is summed; you'll get a bigger number the more rows in the dataset. In this case you should instead set 'Aggregation' to 'Quot' and instead of putting the expression in the 'Value' property you use 'Numerator' and 'Denominator' properties. The expression in each of 'Numerator' and 'Denominator' properties is evaluated per row, the Numerator values for each row in a group are summed together, the Denominator values for each row in a group are summed together, and then the expression is evaluated using 'Numerator Total / Denominator Total'.

_Example 2j_
```xml
<Expressions>
<Dimensions DimensionId="ValueTypeId">
<Expression Precision="0" Format="2" Aggregation="Quot" DimValueName="Revenue - Index" DimValueNo="RevenueIFC" Value="" Numerator="[ValueTypeId.RevenueFC]" Denominator="[ValueTypeId.RevenueRef]"  />
</Dimensions>
</Expressions>  
```

Expression example, in this case, Dimension Period has a dimtaggroup (135) that indicates if it is a zero or a 1 in the value. In a forecast maybe Jan and Feb has passed and is locked ([Period_135] == 1) so the expression then get the [ValueTypeId.KostnaderRef] if the ([Period_135] == 1) and  [ValueTypeId.Kostnader] if the ([Period_135] == 0), see (Example 2k). Then for each period and the total period it will calculate on the right values.

_Example 2k_
```xml
<Expressions>
          <Dimensions DimensionId="ValueTypeId">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Prognos 1" DimValueNo="Prognos" Value="[Period_135] == 1 ? [ValueTypeId.KostnaderRef] : [ValueTypeId.Kostnader]" />
          </Dimensions>
        </Expressions>

```

Expression example, in this case, Dimension Konto has a dimtaggroup (Id=128 & Id=129). First there is an expression for a dimension “full year” see (Example 2l). Then we setup multiple expression on dimension and dimtaggroup (Konto_128). For expression, DimValueName="Summa rörelseintäkter" we summerize all the “Konto” with the dimtaggroup (Id=129) as long it’s the DimTagNo = 3 then we sum all the accounts [Konto.*] and if not then just a zero 0 (Example 2l). Expression example (Example 2m), DimValueName=" Bruttoresultat" we summarize the “Konto” that has the dimtaggroup (Id=128), but in this case only the accounts “Konto” that has either (DimTagNo =5 or DimTagNo = 8). There are more examples as well.

_Example 2l_
```xml
<Expressions>
          <Dimensions DimensionId="Period">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Helåret" DimValueNo="total" Value="[Period.*]" />
          </Dimensions>
          <Dimensions DimensionId="Konto_128">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Summa rörelseintäkter" DimValueNo="5" Value="[Konto_129] == 3 ? [Konto.*] : 0" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Summa direkta kostnader" DimValueNo="8" Value="[Konto_129] == 4 ? [Konto.*] : 0" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Bruttoresultat" DimValueNo="10" Value="[Konto_128.5] + [Konto_128.8]" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Summa övriga kostnader" DimValueNo="25" Value="[Konto_129] == 6 ? [Konto.*] : 0" />
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Rörelseresultat" DimValueNo="26" Value="[Konto_128.5] + [Konto_128.8]+ [Konto_128.25]" />
          </Dimensions>
        </Expressions>


```

Expression example, in this case, Dimension Avtal has a dimtaggroup (Id=25). This expression simply summarizes all the Avtal_25 that has the DimTagNo = ballong, see (Example 2m).

_Example 2m_
```xml
<Expressions>
          <Dimensions DimensionId="Avtal_25">
            <Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Ballong 1" DimValueNo="b1" Value="[Avtal_25.ballong]" />
          </Dimensions>
        </Expressions>

```

Expression example, in this case, Dimension Kontogrupp. This expression simply calculates all the Kontogrupp that has the Number/Id = 13,2,3,4,5,6,7, see (Example 2n).

_Example 2n_
```xml
<Expressions>
<Dimensions DimensionId="Kontogrupp">
<Expression Precision="0" Format="2" Aggregation="Sum" DimValueName="Hyror" DimValueNo="Hyror" Value="-[Kontogrupp.13]  /([Kontogrupp.2] + [Kontogrupp.3] + [Kontogrupp.4] + [Kontogrupp.5] + [Kontogrupp.6] + [Kontogrupp.7])" />
</Dimensions>
 </Expressions>

```

Expression example, in this case, we have a mapping solution in an expression, Dimension “SettingsPeriod” has either (0 or 1 as dimension). If the SettingsPeriod = 0 then show the valuetype SettingsPeriodTB, see (Example 2o).

_Example 2o_
```xml
<Expressions>
<Dimensions DimensionId="ValueTypeId">
<Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Provis" DimValueNo="Provis" Value="[SettingsPeriod] == 0 ?  [ValueTypeId.SettingsPeriodTB]  : 0" />
</Dimensions>
 </Expressions>

```

As of version 1.40 it is also possible to configure a WritebackExpression for an expression. Until now expressions have been read only and when you configure a WritebackExpression users will be able to edit the expression cell. `[[Input]]` is the placeholder for the value you edit in the cell.

_Example 2p_
```xml
<Expression Precision="0" Format="1" Aggregation="Sum" DimValueName="Intakt" DimValueNo="Intakt" Value="[ValueTypeId.Timmar]*[ValueTypeId.Timpris]" WritebackExpression="[[Input]]/[ValueTypeId.Timmar]" WritebackDimValueNo="Timpris" WritebackSpread="0" EditPrecision="5" />
```

## 3. Filter
It is possible for a user to filter data by Dimensions and DimTagGroups. To specify the Dimensions and DimTagGroups that should be included in the filter, Id for each one of them are required (see example 3a). It is also possible to present DimValueName before DimValueNo in filter by ShowNameFirst="true", default is DimValueNo before DimValueName.

_Example 3a_

```xml
<Filter>
		<DimTagGroups>6</DimTagGroups>
		<Dimensions ShowNameFirst="true">Person</Dimensions>
		<Dimensions>Period</Dimensions>
</Filter>
```

## 4. Reference
Considering reference data, _Id_ corresponds to ReferenceId in the database and _Name_ is presented in the app. Multiple references can be stated, where it is possible to pre-select one of them to be displayed when opening the app. To pre-select a reference, set _Selected_ to "True". If no one is pre-selected the first one stated will be chosen. See example 4a.

_Example 4a_

```xml
<References>
      <Reference Id="1" Name="R12" Selected="true"/>
      <Reference Id="2" Name="Fg år"/>
</References>
```

## 5. Components
An app consists of components specifying how the app content should be structured and look like. Every grid in the app corresponds to a specific component, but also the section where the user manually can add/remove/move dimvalues is specified by separate components. Hence, this document distinguish between Component - Grid (5.1) and Component - DimValue (5.2).

### 5.1 Component - Grid
_Id_, _Type_ and _Title_ (presented in the list of views, if app got more than one view/grid) are all required attributes. Regarding Component - Grid, set _Type_ to "Grid". In addition, it is possible to allow for admin-users to do configurations in the app interface with _EnableUserConfig_, as well as it is feasible to show total columns with _EnableRowTotals_.

Regarding presentation of data a Dimension/ValueTypes/DataTypes should either be grouped (aggregated rows) using _Groupings_, presented as straight rows using _Intermediaries_ or pivoted using _Pivots_. Besides that, a required filter can be specified as well as if a row total should be presented at the bottom of the page. See example 5a for example of Component - Grid.

In the illustrating example a component configured (component id = 1) has the _ReguiredFilters_ This xml defines if one or more filters are required for the end-user to select to be able to view the information in the grid, the end-user is forced to a selection. The example shows _RequiredFilters_ on the Values, that value represent the _DimensionId_, Value=“Verksamhet”( DimensionId=“Verksamhet”) and Value=“Ansvar” ( DimensionId=“ Ansvar”). For the first line of _RequiredFilters_, the MaxSelection is set that you are allowed to select one and no more than one value. 
But for the second line is also an example of _RequiredFilters_ where you are allowed to select one to three values from the Ansvarfilter.  In the xml you can also configure a message to the end-user. 
It is also possible to set a required filter based on a property/tag. In the below example a requried filter selection on customer category is made. It is identified as DimTAgGroupId = 3, hence the Value="3"

It is also possible to use different aggregations than specified in dataset if desired. here are examples (component id = 1) where different aggreations are used in general for the component or for a certain dimension on the valuetype.

_Example 5a_

``` xml
 <Component Id="0" Type="Grid" Title="Resultat per kontogrupp" DatasetId="0" EnableUserConfig="true" EnableRowTotals="false">
      <Groupings Value="Konto_16" />
      <Groupings Value="Konto" />
      <Groupings Value="Verksamhet" />
      <Groupings Value="Ansvar" />
      <Intermediaries Value="Nat" />
      <Pivots Value="Period" />
      <Pivots Value="DataType" />
      <RequiredFilters Name="Filter" Value="Verksamhet" Message="Välj en Verksamhet" MaxSelections="1" />
      <RequiredFilters Name="Ansvarfilter" Value="Ansvar" Message="Välj en till tre Ansvar att arbeta med" MaxSelections="3" />
      <RequiredFilters Name="CUSTOMER CATEGORY" Value="3" Message="Select one of more CUSTOMER CATEGORY to work with" MaxSelections="3" />
      <Footer Visible="True" />
    </Component>

 <Component Id="1" Type="Grid" Title="Resultat per kontogrupp" DatasetId="1" EnableUserConfig="true" EnableRowTotals="false">
      <Groupings Value="Enhet_16" />
      <Intermediaries Value="Enhet" />
      <Pivots Value="Period" />
      <Footer Visible="True" />
<ValueTypes ValueTypeId="sgrad">
      <GridDimensions Value="Enhet" Aggregation="Sum" SpreadValue="1"/>
      <GridDimensions Value="Period" Aggregation="Avg" SpreadValue="1"/>
  </ValueTypes>
  <ValueTypes ValueTypeId="manadslon" Aggregation="Sum" SpreadValue="1"/>

    </Component>
```

#### External Links

From v1.38.?? you can include ExternalLinks tags in a grid component in order to show links in the right-click menu when you click on a cell, like this "Open in Qlik" link. 

![image](https://user-images.githubusercontent.com/29672/157448761-6f277487-097d-4ce2-b025-7696e59d2647.png)


ExternalLinks tags look like this: 

```
    <Component ... >
        ...
        <ExternalLinks Title="Open in Qlik" Pattern="https://konstrukt.se?Report={d_Report}" />
        ... 
    </Component>

```

NB: in this example I'm using konstrukt.se but in reality it'd be a URL to a Qlik site or PowerBI or whatever external system they want to link to. 

That Pattern attribute will have placeholders replaced based on the cell you right-click on, e.g. in the video it's report "ADL749_202101" so the URL becomes `https://konstrukt.se/?Report=ADL749_202101`.

You can have multiple ExternalLinks tags in a single grid.

The url is set using the "Pattern" attribute, which is a URL with placeholders in the format `{d_DimensionId}` e.g. `{d_Report}` or `{d_DimensionId_DimTagGroupNo}` e.g. `{d_Department_102}`. Because we edit these in XML, if you want an `&` character in the URL you need to escape it like `&amp;`.

When a user right-clicks on the grid, if Konstrukt has all the placeholder values then it will show the External Link in the right-click menu. If it doesn't have all the placeholder values then it won't show the option. This means you could have different links that show on different parts of the grid. 

You can have multi-valued placeholders by using an extra attribute "Delimiter", which says what to put between the different values. e.g. with a comma-delimiter
``` xml
<ExternalLinks Title="Open in Qlik" Pattern="https://konstrukt.se?Report={d_Report}" Delimiter="," />
```
the link might resolve to `https://konstrukt.se/?Report=ADL749_202101,ADL749_202201,ADL749_202203`. Some systems instead want the querystring parameter name repeated for each value, so you'd configure it like this
``` xml
<ExternalLinks Title="Open in Qlik" Pattern="https://konstrukt.se?Report={d_Report}" Delimiter="&amp;Report=" />
```
which might resolve to `https://konstrukt.se/?Report=ADL749_202101&Report=ADL749_202201&Report=ADL749_202203`

If a user right-clicks on a cell could have multiple values for a placeholder (i.e. it's a grouping row) and you haven't set a Delimiter then Konstrukt thinks it's not appropriate to show the right-click menu option. 

#### Internal links
An intermediary dimvalue can be made into a link to filter and switch to another component, by adding the following xml.
``` xml
<Intermediaries Value="Konsult">
  <Link FilterToSelectedValue="True" NavigateToComponentId="05" OpenInNewTab="False" />
</Intermediaries>
```

#### Edit dimension value name
The end user can be allowed to edit a dimension value name in an intermediary, by adding the following xml.
``` xml
<Intermediaries Value="Produktkod" EnableEditDimensionValueName="true" />
```

#### Edit a dimension value's property 
The end user can be allowed to change a property for a dimension value, given that both the property and dimension are intermediaries. 
``` xml
<Intermediaries Value="Produktkod_9011" EnableChangePropertyValue="true" />
```


### 5.2 Component - DimValue
As previous mentioned, the section in apps where it is possible to add/move/remove dimvalues consist of components. The components need an _Id_ and a _Type_, where type either should be set to "Konstrukt_Std_Add_Dim_Value" (if add), "Konstrukt_Std_Move_Dim_Value" (if move) or "Konstrukt_Std_Remove_Dim_Value" (if remove).  Furthermore should _Title_ and _Description_ be specified, where the description is presented to the user when adding/moving/removing a dimvalue. In all these three types of components a _DimensionId_ should be set as well, determining what will be presented as headline (next to "Reference" in toolbar).

### 5.2.1 Add dimvalue (lägg till limit/exclude on valuetype, ignorecheckaccess)
A component for adding a dimvalue could look in different ways, but they often consist of two major parts; specifying dimensions and specifying valuetypes.

Dimensions could be specified in three ways, either by (1) having the user type in a new dimensionvalue (_NewDimensionValue_), (2) having the user select an existing dimensionvalue (_Dimensions_) or (3) specify dimensionvalues in app-config (_FixedDimensions_). All three types are often combined when creating a component for adding dimvalues and they all need a _DimensionId_ specified as well as a _Name_ (right now does NewDimensionValue require Title and Description as well, but this should be removed). The name is presented in the box where the user types or selects a dimvalue. For a NewDimensionValue the user inserts a DimValueName, if it is desirable to also let the user insert DimValueNo set _SpecifyDimValueNo_='1' (SpecifyDimValueNo is not required to specify, DimValueNo will simply be randomly generated by default). It is also possible to hide DimValue in drop down list by specifying _HideDimValueNo_='1'. Further it is possible to sort by DimValueNo if desired using _SortByDimValueNo="true"_. Regarding existing dimvalues being selected by the user it is necessary to choose if the user should be able to choose one or multiple dimvalues, this is done by using _MultiSelect_ where '0' = Only one dimvalue and '1' = Multiple dimvalues.

Example 5b represents an  "add dim value"-component in an app where it is possible to add a new employee (NewDimensionValue) and choose a cost centre which he or she will belong to (Dimensions), the example also presents how dimvalues for "Period" is specified directly in app-config (FixedDimensions) which is a common case. 

The other major part of the "add dim value"-component is specifying the Valuetypes, where _Id_ should correspond to a ValueTypeId. For every specific Valuetype required dimensions have to be specified, important is that these dimensions match with the dimensions specified earlier on in this component. In addition to this, the default decimalvalue has to be specified as well. 

_Example 5b_ 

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
        <!-- Select tag value to use from tag group Staff category-->
        <DimTags DimensionId="Employee" DimTagGroupName="Staff category"></DimTags> 
        <DimTags DimensionId="Employee" DimTagGroupName="New employee">
            <Values>1</Values> <!-- Set value 1 for tag group New Employee-->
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

<Component Id="ChangeDimTag" Type="Konstrukt_Std_Change_Dim_Tag" Description="Set category" Title="Bidrag">
      <Config DimensionId="Bidrag">
<Dimensions DimensionId="Ansvar" Name="Ansvar" MultiSelect="0"></Dimensions>
        <Dimensions DimensionId="Bidrag" Name="Bidrag" MultiSelect="1" RefreshOnSubmit="1">
          <DependentDimensions>Ansvar</DependentDimensions>
          <ExcludeDimValuesOnExistingValueTypes>OvrigBidrag</ExcludeDimValuesOnExistingValueTypes>
        </Dimensions>
        <DimTags DimensionId="Bidrag" DimTagGroupName="Category"/>
      </Config>
</Component>
```
LimitedDimTagGroups controls list based on items in tag group. Example illustrating (Example 5b), when it comes to the LimitedDimTagGroups. The dimension with the _DimensionId=”CostCentre”_ will be limited and only show a list of dimensions that has the _DimTagGroupName="Active_Costcenters"_ and the value _DimTag=”Active”_. This listed dimension can consist of values like _DimTag=”Active”_ and _DimTag=”NotActive”_. But for the end-user in this illustrating example will only be shown those dimensions with _DimTag=”Active”_. 

If the dimvalue added belongs to a dimension which determines access, then it is possible to select a user who should have the access and to which app. When specifying app, the value should correspond to AppId in database. See example 5d to get more details of how to set access for an added dimvalue.


_Example 5c_ 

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

_Example 5d_

``` xml

<Extensions Id="AddUserAccess" Name="Add User and App Access" Description="" Title="Add User Access" Type="Dropdown">
          <Users Name="User" Title="Select User that will get access" Description="" MultiSelect="0" />
          <Applications>Demo_Employees</Applications>
</Extensions>

```
A longer list of existing attributes is listed below 

:

**DefaultSettings** 
	- Not currently used

**Config** 
	- Not currently used

**NewDimensionValue** (1): Adds a free text input field which enables adding a dimension value not already in the registry.
	- DimensionId {string}: The unique identifier of the Dimension to add
	- Name {string}: The name of the of the dimension, will be use for labels etc.
	- Description {string}: End user description that will be shown on hovering.

**Dimensions** (*): Adds one or more select element with dimension value options base on current user access.
	- DimensionId {string}: The unique identifier of the Dimension of the Dimension values to select.
	- Name {string}: The name of the dimension, will be used for labels etc.
	- Description {string}: End user description that will be shown on hovering.
	- MultiSelect {boolean}: Whether to use multi select to enable selecting multiple dimension values or single select.
	- IsTarget {boolean}: Used for move dim value only. Whether this dimension is supposed to be the targeted dimension, which indicates the dimension value to actually move. Examples include moving and employee an employee from point A to B. Note that this is mandatory for movedimvalue...
	- RefreshOnSubmit {boolean}: It will trigger data reloads for other dimensions with the same DimensionId, this functionality works cross components. Also when used in move dimension value IsTarget is which dimension value to actually move, ie such as an employee.
	- IgnoreCheckAccess {boolean}: Whether this dimension should base its list on accessable dimension values or not. When ommitted access will be checked.
	- LimitDimValuesOnExistingValueTypes (*) {string}: Limits the dimension values that will be fetched to this select to those that have budget data for the provided ValuetypeId.
	- ExcludeDimValuesOnExistingValueTypes (*) {string}: Excludes the dimension values that have budget data for provided ValueTypeId.

**FixedDimensionValues** 
	- These values are not selected from user input but rather coded into the configuration file so that every time we add a dimension value these are added.

**ValueTypes** 
	- When adding a new dimension value, it is added to one or more valuetypes. For each value type defined we reference the dimensions to bu used as defined in Dimensions and fixed dimensions.

**Dimtags** 
	- It is possible to tag a dimension value.

**Extensions** 
```
(*): Defines an optional part of the config. Examples include adding consultant valuetypes to an employee.
	- Id {string}: The unique identifier of this extension.
	- Name {string}: Used as a label in e.g the Checkbox extension.
	- Description {string}: End user description that will be shown on hovering.
	- Type {string}: The type of the extension, currently "Radio" and "Checkbox".
	- Dimensions (): Requires Checkbox extension, see Dimensions under Config for more info.
	- Options (*):
		- Action {string}: Name of the action that will be selected.
		- Description {string}: End user description that will be shown on hovering.
```

### 5.2.2 Move DimValue
``` xml
<Component Id="MoveDimValue" Type="Konstrukt_Std_Move_Dim_Value" Description="Här kan du byta tjänst på en anställd" Title="Tjänst">
      <Config DimensionId="Anstalld" DefaultAction="Move">
        <Dimensions Name="Anstalld" DimensionId="Anstalld" Title="Namn" Description="Namn på personen som ska byta tjänst" MultiSelect="0" RefreshOnSubmit="1">
          <LimitDimValuesOnExistingValueTypes>Manadslon</LimitDimValuesOnExistingValueTypes>
        </Dimensions>
        <Dimensions Name="Tjänst" DimensionId="Tjanst" Title="Namn" Description="Tjänst" MultiSelect="0" IsTarget="1" IgnoreCheckAccess="1"></Dimensions>
<ValueTypes Id="Manadslon" />
        <ValueTypes Id="FTE" />
      </Config>
    </Component>
``` 

* This configuration will show a form in the side panel allowing user to select an Anstalld from a dropdown. The rows in that dropdown are all the Anstalld used in the VT Manadslon.
* The form also contains a Tjänst dropdown, showing all values from that dimension.
* The user choose an Anstalld and a Tjänst and submits the form.
* The back-end will update the Tjänst dimension for existing VT lines in Manadslon and FTE which have the selected Anstalld.
* The VTs could have other dimensions too, which will be unchanged.



### 5.2.3 Remove DimValue

``` xml

<Component Id="RemoveDimValue" Type="Konstrukt_Std_Remove_Dim_Value" Description="Här har du möjlighet att ta bort en anställd." Title="Anställd">
      <Config DimensionId="Anstalld">
        <Dimensions DimensionId="Anstalld" Name="Namn" Description="Ange namn på personen du vill ta bort" MultiSelect="0" RefreshOnSubmit="1">
          <LimitDimValuesOnExistingValueTypes>Manadslon</LimitDimValuesOnExistingValueTypes>
        </Dimensions>
<ValueTypes Id="Kontobelopp_AEAB"/>
      </Config>
    </Component>
```

## TODO - document better:

* Expressions (Rory has something in progress)
* `<GetFromDimension>` tag - where can this be used and what does it do?
* LimitedDimTagGroups - be a bit more specific **[Updated 2022-01-20]**
* DefaultAction - what is this & when is it needed? 
* GridDimensions - ? 
* AddDimValue component / DimTags - specify in more detail. e.g. Currently says "Dimtags - It is possible to tag a dimension value.". I guess if you specify one/many values then maybe it's not shown in the UI, but if you list a DimTag with no value inside then the user gets to choose between all the DimTag Values? 
* Extensions
* DependentDimensions
* RequiredFilters tag **[Updated 2022-01-20]**
* Add ExcludeDimTagGroups  (Now only LimitedDimTagGroups)
* ChangeDimValue Component
* ... 
 