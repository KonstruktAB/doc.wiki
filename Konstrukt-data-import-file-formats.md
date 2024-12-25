The Konstrukt Data Importer supports importing text files (.csv, .tsv and .txt) and Excel files. The files are expected to contain certain columns depending on the type of data (Valuetypes, Dimensions or Dimension properties).

CSV files use `;` to separate values and TXT/TSV files use tab characters.

### Valuetypes
Valuetype files should contain one column per dimension (as identified by the dimension ID or name) and one column for the value.

Example:  
```
Period;Sales
202401;10.0
202402;12.2
202403;12.9
```

### Dimensions
Dimension files should contain one column for Code and optionally columns for Name and dimension properties (as identified by ID, code or name).
A property will not be updated if it's omitted from the file (but will be cleared if a cell is left empty).

Example:  
```
Code;Name;Is active?
202401;Jan 2024;0
202402;Feb 2024;0
202403;Mar 2024;1
```

### Dimension properties
Dimension property files are similar to dimension files but are expected to only contain columns for Code and Name.