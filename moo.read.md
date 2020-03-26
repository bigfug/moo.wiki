~~~~
moo.read()

moo.read( {args} )

moo.read( object o, string s, {args}, ... )
~~~~

## Options

* password = bool (password mode on/off)

## Examples

`moo.read( { password = true } )`

`moo.read( moo.object, moo.verb, { password = true }, ... )`