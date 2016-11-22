# App-config
I det här dokumentet presenteras hur en applikation kan konfigureras och vilka valmöjligheter som finns.
## 1. Namn och beskrivning på Applikation
ID ska stämma överens med AppID i databasen och namnet på XML-filen. Name och Description presenteras i applikationen, uppe till vänster inuti app respektive . Se exempel 1 på hur de inledande raderna kan se ut.

_Exempel 1_

```xml
<?xml version="1.0" encoding="utf-8" ?>
<App ID="Konstrukt_Std_App_Kontobudget" Name="Kontobudget" Description="Budgetering av intäkter och kostnader">
<Config>
```



## 2. DataSet
Den data som ska presenteras i applikationen anges i DataSet, varje vy i applikationen kopplas till ett eget DataSet (och eventuellt ett referensdataset). I DataSet bestäms hur data ska grupperas och vilka värdetyper som ska finnas med, exempel 2 visar hur det kan se ut. Följande går att specificera i DataSet:

* Generellt – Varje DataSet behöver tilldelas ett Id och ett Name. Type sätts till antingen ”Budget” eller ”Reference”, beroende på om det ska vara ett aktuellt DataSet eller en referens.
* Grouping – Gruppering av data kan göras utifrån Dimension, ValueType och DimTagGroups.   Name ska anges för samtliga som används. 
	- För gruppering på en Dimension ska Value motsvara dimensionens id. Default är att endast DimValueName visas i applikationen, för att även visa DimValueNo sätt IncludeDimValueNo till ”True”. 
	- För gruppering på ValueType, sätt Value till ”ValueTypeID”.
	- För gruppering på DimTagGroup (ej med i exempel 2) ska Value sättas till ”DimTagNo”, DimensionId till id på berörd dimension och DimTagGroupId till id på DimTagGroup.
* Filter – I ett DataSet går det att filtrera ut data som ej ska vara tillgängligt, detta går att göra antingen utifrån specifika DimTags eller DimensionValues. För DimTags sätt DimensionId till Id för berörd dimension, DimTagGroupId till id för tillhörande DimTagGroup, sedan specificera önskade DimTags med Name och Value. **(skriv om DimensionValues)**
* ValueTypes – Varje DataSet innehåller åtminstone en ValueType, där var och en ska tilldelas ett Name. För varje ValueType ska det även anges hur aggregering ska ske, som en summa eller som ett snitt, där Aggregation då sätts till antingen ”Sum” eller ”Avg”. Utöver det ska Value sättas till Id för aktuell ValueType.
* InitialValues – I ett DataSet går det också att specificera hur ett grid ska ”fyllas” upp med nollor. Detta kan göras i syfte att undvika tomrum, exempelvis om det endast finns data för tre månader i databasen. En annan anledning kan vara att man vill att samtliga användare ska kunna budgetera på specifika dimensionsvärden, exempelvis konton, utan att alla har data inmatat från början (utan InitialValues hade inte kontorader utan data visats). För att aktivera InitialValues sätt Enabled till ”True”. Sedan beroende på situation ska id för berörda dimensioner anges som DimensionID  och önskade dimensionsvärden (DimValueNo) som Values (se exempel 2). Gällande värdetyper ska DimensionId sättas till ”ValueTypeID” och id för berörda värdetyper som Values.

`<Datasets>
      <DataSet Id="0" Name="Avtal CloudKostnader Intäkter" Type="Budget">
        <Groupings>
          <Initial>
            <Grouping Name="AO" Value="AO" IncludeDimValueNo="True"/>
            <Grouping Name="Kund" Value="Kund" IncludeDimValueNo="True"/>
			<Grouping Name="Period" Value="Period" />
			<Grouping Name="ValueTypeId" Value="ValueTypeID"/>
          </Initial>
          <Optional/>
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
    </Datasets>`

