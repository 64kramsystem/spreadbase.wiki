    document = Document.new

    # add a text style
    #
    document.styles << TextStyle.new( 'style_name', :bold, :italic, :underlined )

    # add a date style
    # WATCH OUT: date styles don't have the same semantic of the openoffice specification,
    # where they are templates. here they are style instances - the layer will take care
    # of translate between the domains.
    #
    document.styles << DateStyle.new( 'style_name', 'YYYY-MM-DD' )

    # raises an error (duplicate name)
    #
    document.styles << Style.new( 'style_name' )

    my_style = document.styles.last

    document.default_dates_style   = my_style
    document.default_numbers_style = my_style_2
    document.default_floats_style  = my_style_3

    # All the Style references can be passed both by name or by Style instance.
    # The second entry is the column styles. columns can be passed, or style
    # instances.
    # The other entries are data. Each data entry can be:
    #    <object>
    #    [ <object>, <style> ]        # nil is allowed as object.
    #
    # In the case the first entry is <style>, it's the row style; no other
    # entries for the same row can be <style>.
    #
    document.tables << Table.new(
      'abc', [],
      [ my_style,    'abc',                [ Date.new( 2012, 4, 10 ), my_style_3 ] ],
      [              [ 123, my_style_2 ] , Date.new( 2012, 4, 10 )                 ],
    ]

    table = document.tables.last

    table[ 1, 2 ] = 'abc'
    table[ 1, 3 ] = [ 'abc', my_style ]
    table[ 'A', 2 ]  = 'abc'
    table[ 'a', 2 ]  = 'abc'                # column is case-insensitive

    # Returns all the values in a two-dimensional array.
    # If a cell has an value/date-value/formula, but no text, an error
    # will be raised.
    #
    table.to_a