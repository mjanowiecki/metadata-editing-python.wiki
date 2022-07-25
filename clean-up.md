**[convertUnstructuredListsToStructuredLists.py](/mjanowiecki/metadata-editing-python/blob/main/clean-up/convertUnstructuredListsToStructuredLists.py)**<br>
Converts unstructured lists of values and converts them into new structured lists.

*original*

| value                                     | multipleTerms | possibleDelimiter |
|-------------------------------------------|---------------|-------------------|
| manuscripts; Sanskrit                     | y             | ;                 |
| attention, learning,memory ,visual cortex | y             | ,                 |
| corgis; golden retrievers;bulldog;        | y             | ;                 |
| unicorns                                  | n             |                   |

*structuredAndUnstructuredLists.csv*

| unstructuredList                          | structuredList                                       |
|-------------------------------------------|------------------------------------------------------|
| manuscripts; Sanskrit                     | ['manuscripts', 'Sanskrit']                          |
| attention, learning,memory ,visual cortex | ['attention', 'learning', 'memory', 'visual cortex'] |
| corgis; golden retrievers;bulldog;        | ['corgis', 'golden retrievers', 'bulldog']           |

**[deleteBlankColumnsAndRows.py](/mjanowiecki/metadata-editing-python/blob/main/clean-up/deleteBlankColumnsAndRows.py)**<br>
Deletes any rows and columns that are completely blank from a CSV.

**[deleteDuplicateRows.py](/mjanowiecki/metadata-editing-python/blob/main/clean-up/deleteDuplicateRows.py)**<br>
Deletes any rows with the exact same information from a CSV.

**[deleteRowsWithIdentifiers.py](/mjanowiecki/metadata-editing-python/blob/main/clean-up/deleteRowsWithIdentifiers.py)**<br>Deletes rows from first spreadsheet using list of identifiers from second spreadsheet.

**[stripWhiteSpaces.py](/mjanowiecki/metadata-editing-python/blob/main/clean-up/stripWhiteSpaces.py)**<br>Strips white spaces from all cells in CSV.