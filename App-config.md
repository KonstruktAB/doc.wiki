# App-config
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
* **Filter** – In a DataSet it is possible to exclude certain data by applying a filter, this is done by using specific DimTags or DimensionValues (Notice: This is not the filter managed by the user in the application, this is a static filter where excluded data is not available to the user). Using DimTags; set _DimensionId_ to Id of related Dimension, _DimTagGroupId to Id for belonging DimTagGroup, and then specify desired DimTags by _Name_ and _Value_. **(skriv om DimensionValues)**

* **ValueTypes** – Varje DataSet innehåller åtminstone en ValueType, där var och en ska tilldelas ett _Name_. För varje ValueType ska det även anges hur aggregering ska ske, som en summa eller som ett snitt, där _Aggregation_ då sätts till antingen ”Sum” eller ”Avg”. Utöver det ska _Value_ sättas till Id för aktuell ValueType. Vidare finns det några ytterligare attribut som går att specificera för en ValueType (Optional):
	- _SpreadValue_ - definierar hur fördelningen ska ske. Möjliga värden: Proportional = "0", Even = "1", SetValue = "3".
	- _AggregateExpression_ - **Beskrivning**. Möjliga värden: "AETG"
          
* **InitialValues** – I ett DataSet går det också att specificera hur ett grid ska ”fyllas” upp med nollor. Detta kan göras i syfte att undvika tomrum, exempelvis om det endast finns data för tre månader i databasen. En annan anledning kan vara att man vill att samtliga användare ska kunna budgetera på specifika dimensionsvärden, exempelvis konton, utan att alla har data inmatat från början (utan InitialValues hade inte kontorader utan data visats). För att aktivera InitialValues sätt Enabled till ”True”. Sedan beroende på situation ska id för berörda dimensioner anges som DimensionID  och önskade dimensionsvärden (DimValueNo) som Values (se exempel 2). Gällande värdetyper ska DimensionId sättas till ”ValueTypeID” och id för berörda värdetyper som Values.

_Exempel 2_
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
När de tänkta dataseten har specificerats så ska de Dimensioner/DimTagGroups som användaren ska kunna filtrera på i applikationen anges. Här förväntas Id för Dimension eller DimTagGroup, se exempel 3. 

_Exempel 3_

```xml
<Filter>
		<DimTagGroups>6</DimTagGroups>
		<Dimensions>Person</Dimensions>
		<Dimensions>Period</Dimensions>
</Filter>
```

## 4. Reference
För referensdata ska _Id_ och _Name_ anges, där Id ska stämma överens med ReferenceId i databasen och Name presenteras i appen. En av referenserna kan vara förvald att visas i appen genom att sätta _Selected_ till ”true”, annars visas automatiskt den referens som anges först i filen. Se exempel 4.

_Exempel 4_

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



