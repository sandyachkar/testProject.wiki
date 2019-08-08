# CSV Parser

We can use the CsvHelper library to parse imported CSV Files.

The Library documentation can be found on the following link
https://joshclose.github.io/CsvHelper/


**Usage**
```
private List<{objName}> parseCsv(MemoryStream stream, char delimiter)
        {
            List<{objName}> importedData = new List<{objName}>();
            
            using (var reader = new StreamReader(stream, Encoding.Default))
            {
                using (var parser = new CsvReader(reader))
                {
                    parser.Configuration.HasHeaderRecord = false; //In case the first row does not contain headers
                    parser.Configuration.Delimiter = delimiter.ToString(); // **,** or **|** or **;**
                    importedData = parser.GetRecords<{objName}>().ToList();
                }
                
            }
            return importedRates;
        }
```

