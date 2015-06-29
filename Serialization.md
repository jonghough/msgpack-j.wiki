#Serialization

Serialization of J datatypes to MsgPack uses the following verbs:

`pack`

`packObj`

# Example

To serialize the string "The quick brown fox...":

`packObj 'The quick brown fox...'`

 `= 'b654686520717569636b2062726f776e20666f782e2e2e'`

(To check this is correct, try it at http://msgpack.org , where the result is

b6 54 68 65 20 71 75 69 63 6b 20 62 72 6f 77 6e 20 66 6f 78 2e 2e 2e )


# Example 2

 To pack a 3x3 array of integers (which is equivalent to a 2D JSON array):

`mat =: 3 3 $ i. 10`

`insertSpaces packObj mat `

= `93 93 00 01 02 93 03 04 05 93 06 07 08`

This can be verified with http://msgpack-json-editor.com/
where converting the above hex string to JSON gives:

`[[0,1,2],[3,4,5],[6,7,8]]`

i.e. a 2D array.
