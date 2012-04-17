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
* builder pattern 1
  - ~~think~~
  - ~~base Document/Table interfaces~~
  * UTs Document/Table interfaces
  - (internal) split row styles in separate array
  - document styles interface. never expose? allow addition only? deletion? nothing at all?
  - styles merge
  - check/handle empty styles/values and off-limits, and internal representation
  - how are encoded empty rows/columns? column repeat?
  - learn how to encode code documentation; document thoroughly
  - add date style to style
  - parser for dates formatting (use treetop/other or write manually?)
  - from raw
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