open document

    oo = Openoffice.new("simple_spreadsheet.ods")

sheets access  
roo works using a current ("default") sheet  

    oo.default_sheet = oo.sheets.first

cell access by coordinates row/column_name  
if a formula is present, the stored value is returned

    date = oo.cell(line,'A')

get absolute positioning by relative position.

    oo.first_column
    oo.last_column
    oo.first_row
    oo.last_row

data types

    :float
    :string
    :percentage     # Float object with the range from 0.0 to 1.0.
    :formula
    :date           # opendocument has only one data type for date/time/datetime
    :time           # seconds from midnight as a Fixnum object
    :datetime

    oo.celltype(row,col)

write

    oo.set_value(row, col, value)

formulas  
for #cell access, see note above

    oo.formula?(row,col)            # returns true if there is a formula
    oo.formula(row,col)             # returns the formula in this cell in a string variable (like “=SUM”).
    oo.formulas                     # all formulas in the SS