### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.tests.html "virttest.tests package") |
-   [previous](virttest.staging.backports.collections.html "virttest.staging.backports.collections package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.staging package](virttest.staging.html) »
-   [virttest.staging.backports package](virttest.staging.backports.html) »

virttest.staging.backports.simplejson package[¶](#virttest-staging-backports-simplejson-package "Permalink to this headline")
=============================================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.staging.backports.simplejson.decoder module[¶](#module-virttest.staging.backports.simplejson.decoder "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

Implementation of JSONDecoder

 *class*`virttest.staging.backports.simplejson.decoder.``JSONDecoder`(*encoding=None*, *object\_hook=None*, *parse\_float=None*, *parse\_int=None*, *parse\_constant=None*, *strict=True*, *object\_pairs\_hook=None*)[¶](#virttest.staging.backports.simplejson.decoder.JSONDecoder "Permalink to this definition")  
Bases: `object`

Simple JSON \<[http://json.org](http://json.org)\> decoder

Performs the following translations in decoding by default:

<table>
<col width="44%" />
<col width="56%" />
<thead>
<tr class="header">
<th align="left">JSON</th>
<th align="left">Python</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">object</td>
<td align="left">dict</td>
</tr>
<tr class="even">
<td align="left">array</td>
<td align="left">list</td>
</tr>
<tr class="odd">
<td align="left">string</td>
<td align="left">unicode</td>
</tr>
<tr class="even">
<td align="left">number (int)</td>
<td align="left">int, long</td>
</tr>
<tr class="odd">
<td align="left">number (real)</td>
<td align="left">float</td>
</tr>
<tr class="even">
<td align="left">true</td>
<td align="left">True</td>
</tr>
<tr class="odd">
<td align="left">false</td>
<td align="left">False</td>
</tr>
<tr class="even">
<td align="left">null</td>
<td align="left">None</td>
</tr>
</tbody>
</table>

It also understands `NaN`, `Infinity`, and `-Infinity` as their corresponding `float` values, which is outside the JSON spec.

*encoding* determines the encoding used to interpret any `str` objects decoded by this instance (`'utf-8'` by default). It has no effect when decoding `unicode` objects.

Note that currently only encodings that are a superset of ASCII work, strings of other encodings should be passed in as `unicode`.

*object\_hook*, if specified, will be called with the result of every JSON object decoded and its return value will be used in place of the given `dict`. This can be used to provide custom deserializations (e.g. to support JSON-RPC class hinting).

*object\_pairs\_hook* is an optional function that will be called with the result of any object literal decode with an ordered list of pairs. The return value of *object\_pairs\_hook* will be used instead of the `dict`. This feature can be used to implement custom decoders that rely on the order that the key and value pairs are decoded (for example, `collections.OrderedDict()` will remember the order of insertion). If *object\_hook* is also defined, the *object\_pairs\_hook* takes priority.

*parse\_float*, if specified, will be called with the string of every JSON float to be decoded. By default, this is equivalent to `float(num_str)`. This can be used to use another datatype or parser for JSON floats (e.g. `decimal.Decimal`).

*parse\_int*, if specified, will be called with the string of every JSON int to be decoded. By default, this is equivalent to `int(num_str)`. This can be used to use another datatype or parser for JSON integers (e.g. `float`).

*parse\_constant*, if specified, will be called with one of the following strings: `'-Infinity'`, `'Infinity'`, `'NaN'`. This can be used to raise an exception if invalid JSON numbers are encountered.

*strict* controls the parser’s behavior when it encounters an invalid control character in a string. The default setting of `True` means that unescaped control characters are parse errors, if `False` then control characters will be allowed in strings.

 `decode`(*s*, *\_w=\<built-in method match of \_sre.SRE\_Pattern object at 0x58b7710\>*)[¶](#virttest.staging.backports.simplejson.decoder.JSONDecoder.decode "Permalink to this definition")  
Return the Python representation of `s` (a `str` or `unicode` instance containing a JSON document)

 `raw_decode`(*s*, *idx=0*)[¶](#virttest.staging.backports.simplejson.decoder.JSONDecoder.raw_decode "Permalink to this definition")  
Decode a JSON document from `s` (a `str` or `unicode` beginning with a JSON document) and return a 2-tuple of the Python representation and the index in `s` where the document ended.

This can be used to decode a JSON document from a string that may have extraneous data at the end.

virttest.staging.backports.simplejson.encoder module[¶](#module-virttest.staging.backports.simplejson.encoder "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

Implementation of JSONEncoder

 *class*`virttest.staging.backports.simplejson.encoder.``JSONEncoder`(*skipkeys=False*, *ensure\_ascii=True*, *check\_circular=True*, *allow\_nan=True*, *sort\_keys=False*, *indent=None*, *separators=None*, *encoding='utf-8'*, *default=None*, *use\_decimal=False*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoder "Permalink to this definition")  
Bases: `object`

Extensible JSON \<[http://json.org](http://json.org)\> encoder for Python data structures.

Supports the following objects and types by default:

<table>
<col width="56%" />
<col width="44%" />
<thead>
<tr class="header">
<th align="left">Python</th>
<th align="left">JSON</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">dict</td>
<td align="left">object</td>
</tr>
<tr class="even">
<td align="left">list, tuple</td>
<td align="left">array</td>
</tr>
<tr class="odd">
<td align="left">str, unicode</td>
<td align="left">string</td>
</tr>
<tr class="even">
<td align="left">int, long, float</td>
<td align="left">number</td>
</tr>
<tr class="odd">
<td align="left">True</td>
<td align="left">true</td>
</tr>
<tr class="even">
<td align="left">False</td>
<td align="left">false</td>
</tr>
<tr class="odd">
<td align="left">None</td>
<td align="left">null</td>
</tr>
</tbody>
</table>

To extend this to recognize other objects, subclass and implement a `.default()` method with another method that returns a serializable object for `o` if possible, otherwise it should call the superclass implementation (to raise `TypeError`).

Constructor for JSONEncoder, with sensible defaults.

If skipkeys is false, then it is a TypeError to attempt encoding of keys that are not str, int, long, float or None. If skipkeys is True, such items are simply skipped.

If ensure\_ascii is true, the output is guaranteed to be str objects with all incoming unicode characters escaped. If ensure\_ascii is false, the output will be unicode object.

If check\_circular is true, then lists, dicts, and custom encoded objects will be checked for circular references during encoding to prevent an infinite recursion (which would cause an OverflowError). Otherwise, no such check takes place.

If allow\_nan is true, then NaN, Infinity, and -Infinity will be encoded as such. This behavior is not JSON specification compliant, but is consistent with most JavaScript based encoders and decoders. Otherwise, it will be a ValueError to encode such floats.

If sort\_keys is true, then the output of dictionaries will be sorted by key; this is useful for regression tests to ensure that JSON serializations can be compared on a day-to-day basis.

If indent is a string, then JSON array elements and object members will be pretty-printed with a newline followed by that string repeated for each level of nesting. `None` (the default) selects the most compact representation without any newlines. For backwards compatibility with versions of simplejson earlier than 2.1.0, an integer is also accepted and is converted to a string with that many spaces.

If specified, separators should be a (item\_separator, key\_separator) tuple. The default is (‘, ‘, ‘: ‘). To get the most compact JSON representation you should specify (‘,’, ‘:’) to eliminate whitespace.

If specified, default is a function that gets called for objects that can’t otherwise be serialized. It should return a JSON encodable version of the object or raise a `TypeError`.

If encoding is not None, then all input strings will be transformed into unicode using that encoding prior to JSON-encoding. The default is UTF-8.

If use\_decimal is true (not the default), `decimal.Decimal` will be supported directly by the encoder. For the inverse, decode JSON with `parse_float=decimal.Decimal`.

 `default`(*o*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoder.default "Permalink to this definition")  
Implement this method in a subclass such that it returns a serializable object for `o`, or calls the base implementation (to raise a `TypeError`).

For example, to support arbitrary iterators, you could implement default like this:

    def default(self, o):
        try:
            iterable = iter(o)
        except TypeError:
            pass
        else:
            return list(iterable)
        return JSONEncoder.default(self, o)

 `encode`(*o*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoder.encode "Permalink to this definition")  
Return a JSON string representation of a Python data structure.

    >>> from simplejson import JSONEncoder
    >>> JSONEncoder().encode({"foo": ["bar", "baz"]})
    '{"foo": ["bar", "baz"]}'

 `item_separator`*= ', '*[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoder.item_separator "Permalink to this definition")  

 `iterencode`(*o*, *\_one\_shot=False*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoder.iterencode "Permalink to this definition")  
Encode the given object and yield each string representation as available.

For example:

    for chunk in JSONEncoder().iterencode(bigobject):
        mysocket.write(chunk)

 `key_separator`*= ': '*[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoder.key_separator "Permalink to this definition")  

 *class*`virttest.staging.backports.simplejson.encoder.``JSONEncoderForHTML`(*skipkeys=False*, *ensure\_ascii=True*, *check\_circular=True*, *allow\_nan=True*, *sort\_keys=False*, *indent=None*, *separators=None*, *encoding='utf-8'*, *default=None*, *use\_decimal=False*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoderForHTML "Permalink to this definition")  
Bases: [`virttest.staging.backports.simplejson.encoder.JSONEncoder`](#virttest.staging.backports.simplejson.encoder.JSONEncoder "virttest.staging.backports.simplejson.encoder.JSONEncoder")

An encoder that produces JSON safe to embed in HTML.

To embed JSON content in, say, a script tag on a web page, the characters &, \< and \> should be escaped. They cannot be escaped with the usual entities (e.g. &amp;) because they are not expanded within \<script\> tags.

Constructor for JSONEncoder, with sensible defaults.

If skipkeys is false, then it is a TypeError to attempt encoding of keys that are not str, int, long, float or None. If skipkeys is True, such items are simply skipped.

If ensure\_ascii is true, the output is guaranteed to be str objects with all incoming unicode characters escaped. If ensure\_ascii is false, the output will be unicode object.

If check\_circular is true, then lists, dicts, and custom encoded objects will be checked for circular references during encoding to prevent an infinite recursion (which would cause an OverflowError). Otherwise, no such check takes place.

If allow\_nan is true, then NaN, Infinity, and -Infinity will be encoded as such. This behavior is not JSON specification compliant, but is consistent with most JavaScript based encoders and decoders. Otherwise, it will be a ValueError to encode such floats.

If sort\_keys is true, then the output of dictionaries will be sorted by key; this is useful for regression tests to ensure that JSON serializations can be compared on a day-to-day basis.

If indent is a string, then JSON array elements and object members will be pretty-printed with a newline followed by that string repeated for each level of nesting. `None` (the default) selects the most compact representation without any newlines. For backwards compatibility with versions of simplejson earlier than 2.1.0, an integer is also accepted and is converted to a string with that many spaces.

If specified, separators should be a (item\_separator, key\_separator) tuple. The default is (‘, ‘, ‘: ‘). To get the most compact JSON representation you should specify (‘,’, ‘:’) to eliminate whitespace.

If specified, default is a function that gets called for objects that can’t otherwise be serialized. It should return a JSON encodable version of the object or raise a `TypeError`.

If encoding is not None, then all input strings will be transformed into unicode using that encoding prior to JSON-encoding. The default is UTF-8.

If use\_decimal is true (not the default), `decimal.Decimal` will be supported directly by the encoder. For the inverse, decode JSON with `parse_float=decimal.Decimal`.

 `encode`(*o*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoderForHTML.encode "Permalink to this definition")  

 `iterencode`(*o*, *\_one\_shot=False*)[¶](#virttest.staging.backports.simplejson.encoder.JSONEncoderForHTML.iterencode "Permalink to this definition")  

 `virttest.staging.backports.simplejson.encoder.``encode_basestring`(*s*)[¶](#virttest.staging.backports.simplejson.encoder.encode_basestring "Permalink to this definition")  
Return a JSON representation of a Python string

 `virttest.staging.backports.simplejson.encoder.``py_encode_basestring_ascii`(*s*)[¶](#virttest.staging.backports.simplejson.encoder.py_encode_basestring_ascii "Permalink to this definition")  
Return an ASCII-only JSON representation of a Python string

virttest.staging.backports.simplejson.ordered\_dict module[¶](#module-virttest.staging.backports.simplejson.ordered_dict "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------------------------------

Drop-in replacement for collections.OrderedDict by Raymond Hettinger

[http://code.activestate.com/recipes/576693/](http://code.activestate.com/recipes/576693/)

 *class*`virttest.staging.backports.simplejson.ordered_dict.``OrderedDict`(*\*args*, *\*\*kwds*)[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict "Permalink to this definition")  
Bases: `dict`, `UserDict.DictMixin`

 `clear`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.clear "Permalink to this definition")  

 `copy`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.copy "Permalink to this definition")  

 *classmethod*`fromkeys`(*iterable*, *value=None*)[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.fromkeys "Permalink to this definition")  

 `items`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.items "Permalink to this definition")  

 `iteritems`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.iteritems "Permalink to this definition")  

 `iterkeys`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.iterkeys "Permalink to this definition")  

 `itervalues`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.itervalues "Permalink to this definition")  

 `keys`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.keys "Permalink to this definition")  

 `pop`(*key*, *\*args*)[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.pop "Permalink to this definition")  

 `popitem`(*last=True*)[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.popitem "Permalink to this definition")  

 `setdefault`(*key*, *default=None*)[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.setdefault "Permalink to this definition")  

 `update`(*other=None*, *\*\*kwargs*)[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.update "Permalink to this definition")  

 `values`()[¶](#virttest.staging.backports.simplejson.ordered_dict.OrderedDict.values "Permalink to this definition")  

virttest.staging.backports.simplejson.scanner module[¶](#module-virttest.staging.backports.simplejson.scanner "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

JSON token scanner

 `virttest.staging.backports.simplejson.scanner.``make_scanner`(*context*)[¶](#virttest.staging.backports.simplejson.scanner.make_scanner "Permalink to this definition")  

virttest.staging.backports.simplejson.tool module[¶](#module-virttest.staging.backports.simplejson.tool "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------

Command-line tool to validate and pretty-print JSON

Usage:

    $ echo '{"json":"obj"}' | python -m simplejson.tool
    {
        "json": "obj"
    }
    $ echo '{ 1.2:3.4}' | python -m simplejson.tool
    Expecting property name: line 1 column 2 (char 2)

 `virttest.staging.backports.simplejson.tool.``main`()[¶](#virttest.staging.backports.simplejson.tool.main "Permalink to this definition")  

Module contents[¶](#module-virttest.staging.backports.simplejson "Permalink to this headline")
----------------------------------------------------------------------------------------------

JSON (JavaScript Object Notation) \<[http://json.org](http://json.org)\> is a subset of JavaScript syntax (ECMA-262 3rd edition) used as a lightweight data interchange format.

`simplejson` exposes an API familiar to users of the standard library `marshal` and `pickle` modules. It is the externally maintained version of the `json` library contained in Python 2.6, but maintains compatibility with Python 2.4 and Python 2.5 and (currently) has significant performance advantages, even without using the optional C extension for speedups.

Encoding basic Python object hierarchies:

    >>> import simplejson as json
    >>> json.dumps(['foo', {'bar': ('baz', None, 1.0, 2)}])
    '["foo", {"bar": ["baz", null, 1.0, 2]}]'
    >>> print json.dumps("\"foo\bar")
    "\"foo\bar"
    >>> print json.dumps(u'\u1234')
    "\u1234"
    >>> print json.dumps('\\')
    "\\"
    >>> print json.dumps({"c": 0, "b": 0, "a": 0}, sort_keys=True)
    {"a": 0, "b": 0, "c": 0}
    >>> from StringIO import StringIO
    >>> io = StringIO()
    >>> json.dump(['streaming API'], io)
    >>> io.getvalue()
    '["streaming API"]'

Compact encoding:

    >>> import simplejson as json
    >>> json.dumps([1,2,3,{'4': 5, '6': 7}], separators=(',',':'))
    '[1,2,3,{"4":5,"6":7}]'

Pretty printing:

    >>> import simplejson as json
    >>> s = json.dumps({'4': 5, '6': 7}, sort_keys=True, indent='    ')
    >>> print '\n'.join([l.rstrip() for l in  s.splitlines()])
    {
        "4": 5,
        "6": 7
    }

Decoding JSON:

    >>> import simplejson as json
    >>> obj = [u'foo', {u'bar': [u'baz', None, 1.0, 2]}]
    >>> json.loads('["foo", {"bar":["baz", null, 1.0, 2]}]') == obj
    True
    >>> json.loads('"\\"foo\\bar"') == u'"foo\x08ar'
    True
    >>> from StringIO import StringIO
    >>> io = StringIO('["streaming API"]')
    >>> json.load(io)[0] == 'streaming API'
    True

Specializing JSON object decoding:

    >>> import simplejson as json
    >>> def as_complex(dct):
    ...     if '__complex__' in dct:
    ...         return complex(dct['real'], dct['imag'])
    ...     return dct
    ...
    >>> json.loads('{"__complex__": true, "real": 1, "imag": 2}',
    ...     object_hook=as_complex)
    (1+2j)
    >>> from decimal import Decimal
    >>> json.loads('1.1', parse_float=Decimal) == Decimal('1.1')
    True

Specializing JSON object encoding:

    >>> import simplejson as json
    >>> def encode_complex(obj):
    ...     if isinstance(obj, complex):
    ...         return [obj.real, obj.imag]
    ...     raise TypeError(repr(o) + " is not JSON serializable")
    ...
    >>> json.dumps(2 + 1j, default=encode_complex)
    '[2.0, 1.0]'
    >>> json.JSONEncoder(default=encode_complex).encode(2 + 1j)
    '[2.0, 1.0]'
    >>> ''.join(json.JSONEncoder(default=encode_complex).iterencode(2 + 1j))
    '[2.0, 1.0]'

Using simplejson.tool from the shell to validate and pretty-print:

    $ echo '{"json":"obj"}' | python -m simplejson.tool
    {
        "json": "obj"
    }
    $ echo '{ 1.2:3.4}' | python -m simplejson.tool
    Expecting property name: line 1 column 2 (char 2)

 `virttest.staging.backports.simplejson.``dump`(*obj*, *fp*, *skipkeys=False*, *ensure\_ascii=True*, *check\_circular=True*, *allow\_nan=True*, *cls=None*, *indent=None*, *separators=None*, *encoding='utf-8'*, *default=None*, *use\_decimal=False*, *\*\*kw*)[¶](#virttest.staging.backports.simplejson.dump "Permalink to this definition")  
Serialize `obj` as a JSON formatted stream to `fp` (a `.write()`-supporting file-like object).

If `skipkeys` is true then `dict` keys that are not basic types (`str`, `unicode`, `int`, `long`, `float`, `bool`, `None`) will be skipped instead of raising a `TypeError`.

If `ensure_ascii` is false, then the some chunks written to `fp` may be `unicode` instances, subject to normal Python `str` to `unicode` coercion rules. Unless `fp.write()` explicitly understands `unicode` (as in `codecs.getwriter()`) this is likely to cause an error.

If `check_circular` is false, then the circular reference check for container types will be skipped and a circular reference will result in an `OverflowError` (or worse).

If `allow_nan` is false, then it will be a `ValueError` to serialize out of range `float` values (`nan`, `inf`, `-inf`) in strict compliance of the JSON specification, instead of using the JavaScript equivalents (`NaN`, `Infinity`, `-Infinity`).

If *indent* is a string, then JSON array elements and object members will be pretty-printed with a newline followed by that string repeated for each level of nesting. `None` (the default) selects the most compact representation without any newlines. For backwards compatibility with versions of simplejson earlier than 2.1.0, an integer is also accepted and is converted to a string with that many spaces.

If `separators` is an `(item_separator, dict_separator)` tuple then it will be used instead of the default `(', ', ': ')` separators. `(',', ':')` is the most compact JSON representation.

`encoding` is the character encoding for str instances, default is UTF-8.

`default(obj)` is a function that should return a serializable version of obj or raise TypeError. The default simply raises TypeError.

If *use\_decimal* is true (default: `False`) then decimal.Decimal will be natively serialized to JSON with full precision.

To use a custom `JSONEncoder` subclass (e.g. one that overrides the `.default()` method to serialize additional types), specify it with the `cls` kwarg.

 `virttest.staging.backports.simplejson.``dumps`(*obj*, *skipkeys=False*, *ensure\_ascii=True*, *check\_circular=True*, *allow\_nan=True*, *cls=None*, *indent=None*, *separators=None*, *encoding='utf-8'*, *default=None*, *use\_decimal=False*, *\*\*kw*)[¶](#virttest.staging.backports.simplejson.dumps "Permalink to this definition")  
Serialize `obj` to a JSON formatted `str`.

If `skipkeys` is false then `dict` keys that are not basic types (`str`, `unicode`, `int`, `long`, `float`, `bool`, `None`) will be skipped instead of raising a `TypeError`.

If `ensure_ascii` is false, then the return value will be a `unicode` instance subject to normal Python `str` to `unicode` coercion rules instead of being escaped to an ASCII `str`.

If `check_circular` is false, then the circular reference check for container types will be skipped and a circular reference will result in an `OverflowError` (or worse).

If `allow_nan` is false, then it will be a `ValueError` to serialize out of range `float` values (`nan`, `inf`, `-inf`) in strict compliance of the JSON specification, instead of using the JavaScript equivalents (`NaN`, `Infinity`, `-Infinity`).

If `indent` is a string, then JSON array elements and object members will be pretty-printed with a newline followed by that string repeated for each level of nesting. `None` (the default) selects the most compact representation without any newlines. For backwards compatibility with versions of simplejson earlier than 2.1.0, an integer is also accepted and is converted to a string with that many spaces.

If `separators` is an `(item_separator, dict_separator)` tuple then it will be used instead of the default `(', ', ': ')` separators. `(',', ':')` is the most compact JSON representation.

`encoding` is the character encoding for str instances, default is UTF-8.

`default(obj)` is a function that should return a serializable version of obj or raise TypeError. The default simply raises TypeError.

If *use\_decimal* is true (default: `False`) then decimal.Decimal will be natively serialized to JSON with full precision.

To use a custom `JSONEncoder` subclass (e.g. one that overrides the `.default()` method to serialize additional types), specify it with the `cls` kwarg.

 `virttest.staging.backports.simplejson.``load`(*fp*, *encoding=None*, *cls=None*, *object\_hook=None*, *parse\_float=None*, *parse\_int=None*, *parse\_constant=None*, *object\_pairs\_hook=None*, *use\_decimal=False*, *\*\*kw*)[¶](#virttest.staging.backports.simplejson.load "Permalink to this definition")  
Deserialize `fp` (a `.read()`-supporting file-like object containing a JSON document) to a Python object.

*encoding* determines the encoding used to interpret any `str` objects decoded by this instance (`'utf-8'` by default). It has no effect when decoding `unicode` objects.

Note that currently only encodings that are a superset of ASCII work, strings of other encodings should be passed in as `unicode`.

*object\_hook*, if specified, will be called with the result of every JSON object decoded and its return value will be used in place of the given `dict`. This can be used to provide custom deserializations (e.g. to support JSON-RPC class hinting).

*object\_pairs\_hook* is an optional function that will be called with the result of any object literal decode with an ordered list of pairs. The return value of *object\_pairs\_hook* will be used instead of the `dict`. This feature can be used to implement custom decoders that rely on the order that the key and value pairs are decoded (for example, `collections.OrderedDict()` will remember the order of insertion). If *object\_hook* is also defined, the *object\_pairs\_hook* takes priority.

*parse\_float*, if specified, will be called with the string of every JSON float to be decoded. By default, this is equivalent to `float(num_str)`. This can be used to use another datatype or parser for JSON floats (e.g. `decimal.Decimal`).

*parse\_int*, if specified, will be called with the string of every JSON int to be decoded. By default, this is equivalent to `int(num_str)`. This can be used to use another datatype or parser for JSON integers (e.g. `float`).

*parse\_constant*, if specified, will be called with one of the following strings: `'-Infinity'`, `'Infinity'`, `'NaN'`. This can be used to raise an exception if invalid JSON numbers are encountered.

If *use\_decimal* is true (default: `False`) then it implies parse\_float=decimal.Decimal for parity with `dump`.

To use a custom `JSONDecoder` subclass, specify it with the `cls` kwarg.

 `virttest.staging.backports.simplejson.``loads`(*s*, *encoding=None*, *cls=None*, *object\_hook=None*, *parse\_float=None*, *parse\_int=None*, *parse\_constant=None*, *object\_pairs\_hook=None*, *use\_decimal=False*, *\*\*kw*)[¶](#virttest.staging.backports.simplejson.loads "Permalink to this definition")  
Deserialize `s` (a `str` or `unicode` instance containing a JSON document) to a Python object.

*encoding* determines the encoding used to interpret any `str` objects decoded by this instance (`'utf-8'` by default). It has no effect when decoding `unicode` objects.

Note that currently only encodings that are a superset of ASCII work, strings of other encodings should be passed in as `unicode`.

*object\_hook*, if specified, will be called with the result of every JSON object decoded and its return value will be used in place of the given `dict`. This can be used to provide custom deserializations (e.g. to support JSON-RPC class hinting).

*object\_pairs\_hook* is an optional function that will be called with the result of any object literal decode with an ordered list of pairs. The return value of *object\_pairs\_hook* will be used instead of the `dict`. This feature can be used to implement custom decoders that rely on the order that the key and value pairs are decoded (for example, `collections.OrderedDict()` will remember the order of insertion). If *object\_hook* is also defined, the *object\_pairs\_hook* takes priority.

*parse\_float*, if specified, will be called with the string of every JSON float to be decoded. By default, this is equivalent to `float(num_str)`. This can be used to use another datatype or parser for JSON floats (e.g. `decimal.Decimal`).

*parse\_int*, if specified, will be called with the string of every JSON int to be decoded. By default, this is equivalent to `int(num_str)`. This can be used to use another datatype or parser for JSON integers (e.g. `float`).

*parse\_constant*, if specified, will be called with one of the following strings: `'-Infinity'`, `'Infinity'`, `'NaN'`. This can be used to raise an exception if invalid JSON numbers are encountered.

If *use\_decimal* is true (default: `False`) then it implies parse\_float=decimal.Decimal for parity with `dump`.

To use a custom `JSONDecoder` subclass, specify it with the `cls` kwarg.

 *class*`virttest.staging.backports.simplejson.``JSONDecoder`(*encoding=None*, *object\_hook=None*, *parse\_float=None*, *parse\_int=None*, *parse\_constant=None*, *strict=True*, *object\_pairs\_hook=None*)[¶](#virttest.staging.backports.simplejson.JSONDecoder "Permalink to this definition")  
Bases: `object`

Simple JSON \<[http://json.org](http://json.org)\> decoder

Performs the following translations in decoding by default:

<table>
<col width="44%" />
<col width="56%" />
<thead>
<tr class="header">
<th align="left">JSON</th>
<th align="left">Python</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">object</td>
<td align="left">dict</td>
</tr>
<tr class="even">
<td align="left">array</td>
<td align="left">list</td>
</tr>
<tr class="odd">
<td align="left">string</td>
<td align="left">unicode</td>
</tr>
<tr class="even">
<td align="left">number (int)</td>
<td align="left">int, long</td>
</tr>
<tr class="odd">
<td align="left">number (real)</td>
<td align="left">float</td>
</tr>
<tr class="even">
<td align="left">true</td>
<td align="left">True</td>
</tr>
<tr class="odd">
<td align="left">false</td>
<td align="left">False</td>
</tr>
<tr class="even">
<td align="left">null</td>
<td align="left">None</td>
</tr>
</tbody>
</table>

It also understands `NaN`, `Infinity`, and `-Infinity` as their corresponding `float` values, which is outside the JSON spec.

*encoding* determines the encoding used to interpret any `str` objects decoded by this instance (`'utf-8'` by default). It has no effect when decoding `unicode` objects.

Note that currently only encodings that are a superset of ASCII work, strings of other encodings should be passed in as `unicode`.

*object\_hook*, if specified, will be called with the result of every JSON object decoded and its return value will be used in place of the given `dict`. This can be used to provide custom deserializations (e.g. to support JSON-RPC class hinting).

*object\_pairs\_hook* is an optional function that will be called with the result of any object literal decode with an ordered list of pairs. The return value of *object\_pairs\_hook* will be used instead of the `dict`. This feature can be used to implement custom decoders that rely on the order that the key and value pairs are decoded (for example, `collections.OrderedDict()` will remember the order of insertion). If *object\_hook* is also defined, the *object\_pairs\_hook* takes priority.

*parse\_float*, if specified, will be called with the string of every JSON float to be decoded. By default, this is equivalent to `float(num_str)`. This can be used to use another datatype or parser for JSON floats (e.g. `decimal.Decimal`).

*parse\_int*, if specified, will be called with the string of every JSON int to be decoded. By default, this is equivalent to `int(num_str)`. This can be used to use another datatype or parser for JSON integers (e.g. `float`).

*parse\_constant*, if specified, will be called with one of the following strings: `'-Infinity'`, `'Infinity'`, `'NaN'`. This can be used to raise an exception if invalid JSON numbers are encountered.

*strict* controls the parser’s behavior when it encounters an invalid control character in a string. The default setting of `True` means that unescaped control characters are parse errors, if `False` then control characters will be allowed in strings.

 `decode`(*s*, *\_w=\<built-in method match of \_sre.SRE\_Pattern object at 0x58b7710\>*)[¶](#virttest.staging.backports.simplejson.JSONDecoder.decode "Permalink to this definition")  
Return the Python representation of `s` (a `str` or `unicode` instance containing a JSON document)

 `raw_decode`(*s*, *idx=0*)[¶](#virttest.staging.backports.simplejson.JSONDecoder.raw_decode "Permalink to this definition")  
Decode a JSON document from `s` (a `str` or `unicode` beginning with a JSON document) and return a 2-tuple of the Python representation and the index in `s` where the document ended.

This can be used to decode a JSON document from a string that may have extraneous data at the end.

 *exception*`virttest.staging.backports.simplejson.``JSONDecodeError`(*msg*, *doc*, *pos*, *end=None*)[¶](#virttest.staging.backports.simplejson.JSONDecodeError "Permalink to this definition")  
Bases: `exceptions.ValueError`

Subclass of ValueError with the following additional properties:

msg: The unformatted error message doc: The JSON document being parsed pos: The start index of doc where parsing failed end: The end index of doc where parsing failed (may be None) lineno: The line corresponding to pos colno: The column corresponding to pos endlineno: The line corresponding to end (may be None) endcolno: The column corresponding to end (may be None)

 *class*`virttest.staging.backports.simplejson.``JSONEncoder`(*skipkeys=False*, *ensure\_ascii=True*, *check\_circular=True*, *allow\_nan=True*, *sort\_keys=False*, *indent=None*, *separators=None*, *encoding='utf-8'*, *default=None*, *use\_decimal=False*)[¶](#virttest.staging.backports.simplejson.JSONEncoder "Permalink to this definition")  
Bases: `object`

Extensible JSON \<[http://json.org](http://json.org)\> encoder for Python data structures.

Supports the following objects and types by default:

<table>
<col width="56%" />
<col width="44%" />
<thead>
<tr class="header">
<th align="left">Python</th>
<th align="left">JSON</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">dict</td>
<td align="left">object</td>
</tr>
<tr class="even">
<td align="left">list, tuple</td>
<td align="left">array</td>
</tr>
<tr class="odd">
<td align="left">str, unicode</td>
<td align="left">string</td>
</tr>
<tr class="even">
<td align="left">int, long, float</td>
<td align="left">number</td>
</tr>
<tr class="odd">
<td align="left">True</td>
<td align="left">true</td>
</tr>
<tr class="even">
<td align="left">False</td>
<td align="left">false</td>
</tr>
<tr class="odd">
<td align="left">None</td>
<td align="left">null</td>
</tr>
</tbody>
</table>

To extend this to recognize other objects, subclass and implement a `.default()` method with another method that returns a serializable object for `o` if possible, otherwise it should call the superclass implementation (to raise `TypeError`).

Constructor for JSONEncoder, with sensible defaults.

If skipkeys is false, then it is a TypeError to attempt encoding of keys that are not str, int, long, float or None. If skipkeys is True, such items are simply skipped.

If ensure\_ascii is true, the output is guaranteed to be str objects with all incoming unicode characters escaped. If ensure\_ascii is false, the output will be unicode object.

If check\_circular is true, then lists, dicts, and custom encoded objects will be checked for circular references during encoding to prevent an infinite recursion (which would cause an OverflowError). Otherwise, no such check takes place.

If allow\_nan is true, then NaN, Infinity, and -Infinity will be encoded as such. This behavior is not JSON specification compliant, but is consistent with most JavaScript based encoders and decoders. Otherwise, it will be a ValueError to encode such floats.

If sort\_keys is true, then the output of dictionaries will be sorted by key; this is useful for regression tests to ensure that JSON serializations can be compared on a day-to-day basis.

If indent is a string, then JSON array elements and object members will be pretty-printed with a newline followed by that string repeated for each level of nesting. `None` (the default) selects the most compact representation without any newlines. For backwards compatibility with versions of simplejson earlier than 2.1.0, an integer is also accepted and is converted to a string with that many spaces.

If specified, separators should be a (item\_separator, key\_separator) tuple. The default is (‘, ‘, ‘: ‘). To get the most compact JSON representation you should specify (‘,’, ‘:’) to eliminate whitespace.

If specified, default is a function that gets called for objects that can’t otherwise be serialized. It should return a JSON encodable version of the object or raise a `TypeError`.

If encoding is not None, then all input strings will be transformed into unicode using that encoding prior to JSON-encoding. The default is UTF-8.

If use\_decimal is true (not the default), `decimal.Decimal` will be supported directly by the encoder. For the inverse, decode JSON with `parse_float=decimal.Decimal`.

 `default`(*o*)[¶](#virttest.staging.backports.simplejson.JSONEncoder.default "Permalink to this definition")  
Implement this method in a subclass such that it returns a serializable object for `o`, or calls the base implementation (to raise a `TypeError`).

For example, to support arbitrary iterators, you could implement default like this:

    def default(self, o):
        try:
            iterable = iter(o)
        except TypeError:
            pass
        else:
            return list(iterable)
        return JSONEncoder.default(self, o)

 `encode`(*o*)[¶](#virttest.staging.backports.simplejson.JSONEncoder.encode "Permalink to this definition")  
Return a JSON string representation of a Python data structure.

    >>> from simplejson import JSONEncoder
    >>> JSONEncoder().encode({"foo": ["bar", "baz"]})
    '{"foo": ["bar", "baz"]}'

 `item_separator`*= ', '*[¶](#virttest.staging.backports.simplejson.JSONEncoder.item_separator "Permalink to this definition")  

 `iterencode`(*o*, *\_one\_shot=False*)[¶](#virttest.staging.backports.simplejson.JSONEncoder.iterencode "Permalink to this definition")  
Encode the given object and yield each string representation as available.

For example:

    for chunk in JSONEncoder().iterencode(bigobject):
        mysocket.write(chunk)

 `key_separator`*= ': '*[¶](#virttest.staging.backports.simplejson.JSONEncoder.key_separator "Permalink to this definition")  

 *class*`virttest.staging.backports.simplejson.``OrderedDict`(*\*args*, *\*\*kwds*)[¶](#virttest.staging.backports.simplejson.OrderedDict "Permalink to this definition")  
Bases: `dict`

Dictionary that remembers insertion order

Initialize an ordered dictionary. The signature is the same as regular dictionaries, but keyword arguments are not recommended because their insertion order is arbitrary.

 `clear`() → None. Remove all items from od.[¶](#virttest.staging.backports.simplejson.OrderedDict.clear "Permalink to this definition")  

 `copy`() → a shallow copy of od[¶](#virttest.staging.backports.simplejson.OrderedDict.copy "Permalink to this definition")  

 *classmethod*`fromkeys`(*S*[, *v*]) → New ordered dictionary with keys from S.[¶](#virttest.staging.backports.simplejson.OrderedDict.fromkeys "Permalink to this definition")  
If not specified, the value defaults to None.

 `items`() → list of (key, value) pairs in od[¶](#virttest.staging.backports.simplejson.OrderedDict.items "Permalink to this definition")  

 `iteritems`()[¶](#virttest.staging.backports.simplejson.OrderedDict.iteritems "Permalink to this definition")  
od.iteritems -\> an iterator over the (key, value) pairs in od

 `iterkeys`() → an iterator over the keys in od[¶](#virttest.staging.backports.simplejson.OrderedDict.iterkeys "Permalink to this definition")  

 `itervalues`()[¶](#virttest.staging.backports.simplejson.OrderedDict.itervalues "Permalink to this definition")  
od.itervalues -\> an iterator over the values in od

 `keys`() → list of keys in od[¶](#virttest.staging.backports.simplejson.OrderedDict.keys "Permalink to this definition")  

 `pop`(*k*[, *d*]) → v, remove specified key and return the corresponding[¶](#virttest.staging.backports.simplejson.OrderedDict.pop "Permalink to this definition")  
value. If key is not found, d is returned if given, otherwise KeyError is raised.

 `popitem`() → (k, v), return and remove a (key, value) pair.[¶](#virttest.staging.backports.simplejson.OrderedDict.popitem "Permalink to this definition")  
Pairs are returned in LIFO order if last is true or FIFO order if false.

 `setdefault`(*k*[, *d*]) → od.get(k,d), also set od[k]=d if k not in od[¶](#virttest.staging.backports.simplejson.OrderedDict.setdefault "Permalink to this definition")  

 `update`([*E*, ]*\*\*F*) → None. Update D from mapping/iterable E and F.[¶](#virttest.staging.backports.simplejson.OrderedDict.update "Permalink to this definition")  
If E present and has a .keys() method, does: for k in E: D[k] = E[k] If E present and lacks .keys() method, does: for (k, v) in E: D[k] = v In either case, this is followed by: for k, v in F.items(): D[k] = v

 `values`() → list of values in od[¶](#virttest.staging.backports.simplejson.OrderedDict.values "Permalink to this definition")  

 `viewitems`() → a set-like object providing a view on od's items[¶](#virttest.staging.backports.simplejson.OrderedDict.viewitems "Permalink to this definition")  

 `viewkeys`() → a set-like object providing a view on od's keys[¶](#virttest.staging.backports.simplejson.OrderedDict.viewkeys "Permalink to this definition")  

 `viewvalues`() → an object providing a view on od's values[¶](#virttest.staging.backports.simplejson.OrderedDict.viewvalues "Permalink to this definition")  

### [Table Of Contents](../index.html)

-   [virttest.staging.backports.simplejson package](#)
    -   [Submodules](#submodules)
    -   [virttest.staging.backports.simplejson.decoder module](#module-virttest.staging.backports.simplejson.decoder)
    -   [virttest.staging.backports.simplejson.encoder module](#module-virttest.staging.backports.simplejson.encoder)
    -   [virttest.staging.backports.simplejson.ordered\_dict module](#module-virttest.staging.backports.simplejson.ordered_dict)
    -   [virttest.staging.backports.simplejson.scanner module](#module-virttest.staging.backports.simplejson.scanner)
    -   [virttest.staging.backports.simplejson.tool module](#module-virttest.staging.backports.simplejson.tool)
    -   [Module contents](#module-virttest.staging.backports.simplejson)

#### Previous topic

[virttest.staging.backports.collections package](virttest.staging.backports.collections.html "previous chapter")

#### Next topic

[virttest.tests package](virttest.tests.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.staging.backports.simplejson.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.tests.html "virttest.tests package") |
-   [previous](virttest.staging.backports.collections.html "virttest.staging.backports.collections package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.staging package](virttest.staging.html) »
-   [virttest.staging.backports package](virttest.staging.backports.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
