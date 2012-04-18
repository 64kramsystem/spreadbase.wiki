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
- builder pattern
  - ~~think~~
  - ~~base Document/Table interfaces~~
  - ~~UTs Document/Table interfaces~~
- styles work
  - remove name from styles
  - styles merge
  - add date style to style
  - parser for dates formatting (use treetop/other or write manually?)
- table internals cleanups
  - check/handle empty styles/values and off-limits, and internal representation
  - how are encoded empty rows/columns? column repeat?
  - it "should employ more data types in the main codec test: percentage, formula, ..."
  - prevent garbage input/output: enforce table name, ...
  - column/row size
- general architecture
  - remove DocumentFile? add #to_element methods
  - from raw
- use gem format

# Secondary

- document
  - explaining the format, all over!
  - add targets (specify windows on demand, if required)
  - rubyzip behavior on blog
- test ruby 1.8.7/1.9.1/1.9.2
- test on mac
- learn how to encode code documentation; document thoroughly
- document styles interface. never expose? allow addition only? deletion? nothing at all?
- (internal) split row styles in separate array
