# SimpleAccessLayer

- ~~document   = Document.new~~
- ~~Table.new~~
- ~~tables     = document.tables~~
- ~~value      = table[ 1, 2 ]~~
- ~~value      = table[ 'A', 2 ]~~
- ~~table[ 1, 2 ] = 'abc'~~
- ~~table[ 1, 3 ] = [ 'abc', my_style ]~~
- ~~table[ 'A', 2 ]  = 'abc'              # letters are legal column identifiers for all the methods~~
- ~~row_values = table.row( 1 )~~
- ~~table.delete_row( 1 )~~
- ~~table.insert_row( row_definition, 1)~~
- ~~table.column( 1 )                       # returns the values.~~
- ~~table.delete_column( 1 )~~
- ~~table.insert_column( column_definition, 1 )~~

# General map

- ~~add minimal wiki page~~
- ~~add prettify_content option to opendocument encoder~~
- ~~data types~~
  - ~~datetime vs. date vs. time~~
  - ~~percentage~~
  - ~~remove text for calculating cells~~
  - ~~formula~~
- ~~refactor cell: text is optional~~
- ~~license: lgpl or bsd?~~
- ~~add license on top of the files, and squash commits~~
- add build pattern module
  - ~~design~~
  * code
    * base interface
    - document styles interface. never expose? allow addition only? deletion? nothing at all?
    - styles merge
    - check/handle empty styles/values and off-limits, and internal representation
    - learn how to encode code documentation
    - from raw
    - how are empty rows/columns? column repeat?
  - document thoroughly
  - test
  - add date style to style
  - parser for dates formatting
    - use treetop/other or write manually?
- add missing specs
- remove DocumentFile?
- prevent garbage input/output
  - enforce table name
  - ...
- document
  - explaining the format, all over!
  - add targets (specify windows on demand, if required)
  - rubyzip behavior on blog
- test ruby 1.8.7/1.9.1/1.9.2
- test on mac
- use gem format
- column/row size