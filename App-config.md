In this document, a guide to configure Apps in Konstrukt is presented.

## 1. Name and Description of App
_ID_ should correspond to _AppID_ in the database as well as to the name of the XML-file. _Name_ is presented up to the left inside the application and in the "info"-tab to the right, also _Description_ is presented in the "info"-tab. Example 1 presents what the initial rows could look like.

_Example 1_

```xml
<?xml version="1.0" encoding="utf-8" ?>
<App ID="Konstrukt_Std_App_Kontobudget" Name="Kontobudget" Description="Budgetering av intäkter och kostnader">
<Config>
```



## 2. DataSet
The data which will be presented in the app is specified in _DataSet_, where every view (grid) in the app corresponds to a specific DataSet (and possibly to a reference dataset). How data should be grouped and which ValueTypes to include are defined in the DataSet (See example 2). Moreover, the following things are specified in a DataSet:   

* **General** – Every DataSet has to be assigned an _Id_ and a _Name_. _Type_ is expected to be either "Budget" or "Reference", depending on if it is a regular dataset or for reference data.
* **Grouping** – Group data is done by the use of _Dimensions_, _ValueTypes_ and _DimTagGroups_. _Name_ has to be defined. 
	- To group data by a Dimension, set _Value_ to the id of the dimension. Default is display just DimValueName, to also show  DimValueNo set _IncludeDimValueNo_ to "True". Display DimValueNo could be useful when managing a dimension like Account, where DimValueNo potentially contains the account number. 
	- To group data by a ValueType, set _Value_ to "ValueTypeId". 
	- To group data by a DimTagGroup (not in example 2), set _Value_ to "DimTagNo", _DimensionId_ to id of related dimension and _DimTagGroupId_ to id of that specific DimTagGroup.
* **Filter** – In a DataSet it is possible to exclude certain data by applying a filter, this is done by using specific DimTags or DimensionValues (Notice: This is not the filter managed by the user in the application, this is a static filter where excluded data is not available to the user). Using DimTags; set _DimensionId_ to Id of related Dimension, _DimTagGroupId_ to Id for belonging DimTagGroup, and then specify desired DimTags by _Name_ and _Value_. **(skriv om DimensionValues)**

* **ValueTypes** – Every DataSet contains at least one ValueType, here is _Name_ required and _Value_ is specified as the Id of the ValueType. How the ValueType is aggregated has to be specified as well, as a sum or an average, where _Aggregation_ either should take on the value of "Sum" or of "Avg".  In addition to this, there are some other attributes which could be specified as well (optional):
	- _SpreadValue_ - defines the distribution approach. Possible values: Proportional = "0", Even = "1", SetValue = "3".
	- _AggregateExpression_ - **Description**. Possible values: "AETG"
          
* **InitialValues** – In a DataSet it is possible to specify how the numbers in the grid should be complemented by zeros. This could be applied in order to avoid cells without data, e.g. if there is just data for three out of twelve months in the database. Another purpose of this function would be to make it possible for all users to budget on certain dimensionvalues, like accounts, without having data from start (without InitialValues would accounts without data not be visible). To activate InitialValues, set _Enabled_ to "True". Furthermore, depending on situation should _DimensionId_ be specified as the Id for that dimension and _Values_ as DimValueNo for desired dimensionvalues (see example 2). If the Dimension controls the app access, dimensionvalues should not be specified (like "Kst" in example 2). Concerning ValueTypes, set _DimensionId_ to "ValueTypeId" and _Values_ to the id of the ValueType. 

_Example 2_
```xml
<Datasets>
      <DataSet Id="0" Name="Avtal CloudKostnader Intäkter" Type="Budget">
        <Groupings>
          <Initial>
            <Grouping Name="AO" Value="AO" IncludeDimValueNo="True"/>
            <Grouping Name="Kund" Value="Kund" IncludeDimValueNo="True"/>
			<Grouping Name="Period" Value="Period" />
			<Grouping Name="ValueTypeId" Value="ValueTypeID"/>
          </Initial>
        </Groupings>
        <Filters>
          <Filter>
            <DimTags DimensionId="Kund" DimTagGroupId="6">
				<DimTag Name="Norden" Value="1">
			</DimTags>
            <Dimensions/>
          </Filter>
        </Filters>
        <ValueTypes>
          <ValueType Aggregation="Sum" Name="Intäkter" Value="AvtalCloudPublicIntakter"/>
          <ValueType Aggregation="Sum" Name="Kostnader" Value="AvtalCloudPublicKostnader"/>
        </ValueTypes>
		<InitialValues Enabled="True">
			<Dimensions DimensionId="ValueTypeID">
				<Values>AvtalCloudPublicIntakter</Values>
				<Values>AvtalCloudPublicKostnader</Values>
			</Dimensions>
                        <Dimensions DimensionId="Kst"/>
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
			<Dimensions DimensionId="Kund">
				<Values>10</Values>
				<Values>11</Values>
				<Values>12</Values>
				<Values>15</Values>
				<Values>16</Values>
				<Values>17</Values>
			</Dimensions>
		</InitialValues>
      </DataSet>
    </Datasets>
```

## 3. Filter
It is possible for a user to filter data by Dimensions and DimTagGroups. To specify the Dimensions and DimTagGroups that should be included in the filter, Id for each one of them are required (see example 3).

_Example 3_

```xml
<Filter>
		<DimTagGroups>6</DimTagGroups>
		<Dimensions>Person</Dimensions>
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
En applikation är uppbyggd av komponenter som beskriver hur innehållet i en applikation ska se ut och struktureras. Varje vy i applikationen motsvarar en komponent, men även delen där dimensionsvärden kan läggas till i applikationen består av komponenter. Därav gör den här dokumentationen skillnad på Component – Vy (5.1) och Component – DimValue (5.2).

### 5.1 Component – Vy (utreda vilka som måste finnas med och vilka som är optional)
Komponenten behöver först och främst ett _Id_, sedan behöver _Title_ (presenteras i rullistan i applikationen om det finns mer än en vy) och _Description_ (presenteras vid ”hoovring” över info-ikon i grid) anges. För en Component - Vy ska _Type_ sättas till "Konstrukt_Std_PivotTable" (se exempel 5), sedan är _Name_ optional då det inte presenteras i app. Det finns en hel del konfigurationsinställningar att specificera för komponenten (se bl.a. exempel 5), summering av dessa görs nedan:
* 	_Pivote_ – möjliggör transformering av data från rad till kolumn. Möjliga värden: "True"/"False"
*	_EnableSumField_ – om totalkolumn ska visas eller ej. Möjliga värden: "True"/"False"
*	_GroupView_ – möjliggör att gruppera rader och sedan extrahera för att se detaljer på radnivå. Exempelvis gruppera Konton i Kontogrupper. Möjliga värden: "True"/"False"
*	_CategoryHeader_ – bestämmer om det ska finnas en header utöver kolumnrubrikerna. Möjliga värden: "True"/"False"
*	_RowAggregation_ – avgör hur eventuell totalkolumn ska agera. Möjliga värden: Sum = "0", Min = "1", Max = "2", Average = "3"
*	_EnableComments_ – avgör om det ska gå att lägga till cellkommentar. Möjliga värden: "True"/"False"
*	_FooterDivider_ – ett tal ska anges som footern ska delas med. Möjliga värden: A number, e.g. "100"
*	_FooterTitle_ – uttrycker vad footern ska ha för titel. Möjliga värden: Anything, e.g. ”Total”
*	_ShowColumnFooter_ – avgör om footer ska visas. Möjliga värden: "True"/"False"
*	_EditColumnFooter_ – avgör om footern ska vara editerbar. Möjliga värden: "True"/"False"
*	_ShowPivotedReferences_ – avgör om pivoterade referenser ska visas. Möjliga värden: "True"/"False"
*	_FillZeroValuesOverPivotables_ – sätt till "true" (denna nyckel ska bort, bör alltid vara true)
*	_EnableTogglePivotReferences_ – avgör om det ska gå att pivotera referenser. Möjliga värden: "True"/"False"
*	_TogglePivotedReferencesButtonTitle_ – ange vilken text som ska visas vid hoover över ”pivotera referens”-knappen. Möjliga värden: Anything, e.g. ”Visa referens per månad”.
*	_ViewPrecision_ – hur många decimaler ska visas. Möjliga värden: Heltal, större eller lika med 0.
*	_EditPrecision_ – hur många decimaler ska kunna editeras. Möjliga värden: Heltal, större eller lika med 0.
*	_SumFieldSpread_ - önskad spridning på radtotal, skriver över eventuell SpreadValue på Valuetype. Möjliga värden: Proportional = "0", Even = "1", SetValue = "3".
*	_NewValuesTagByDimensionId_ - **beskrivning**
*	_NewValuesTagByDimTagGroup_ - **beskrivning**
*	_NewValuesTagByDestinationDimensionId_ - **beskrivning**
*	_SecondGroupingSortOrder_ – möjliggör kolumnsortering i app. Möjliga värden: Ascending: ”asc”, Descending: ”desc”
*	_DataIncludesReferences_ - sätt till "True" om referenser används. 
*	_EditAggregateHeaders_ – **beskrivning**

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
		SecondGroupingSortOrder="asc">
```



