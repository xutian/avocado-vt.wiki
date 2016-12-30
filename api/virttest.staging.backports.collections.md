### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.backports.simplejson.html "virttest.staging.backports.simplejson package") |
-   [previous](virttest.staging.backports.html "virttest.staging.backports package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.staging package](virttest.staging.html) »
-   [virttest.staging.backports package](virttest.staging.backports.html) »

virttest.staging.backports.collections package[¶](#virttest-staging-backports-collections-package "Permalink to this headline")
===============================================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.staging.backports.collections.OrderedDict module[¶](#module-virttest.staging.backports.collections.OrderedDict "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------------------

Backport of OrderedDict() class that runs on Python 2.4, 2.5, 2.6, 2.7 and pypy. Passes Python2.7’s test suite and incorporates all the latest updates.

Obtained from: [http://code.activestate.com/recipes/576693-ordered-dictionary-for-py24/](http://code.activestate.com/recipes/576693-ordered-dictionary-for-py24/)

 *class*`virttest.staging.backports.collections.OrderedDict.``OrderedDict`(*\*args*, *\*\*kwds*)[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict "Permalink to this definition")  
Bases: `dict`

Dictionary that remembers insertion order

[http://code.activestate.com/recipes/576693-ordered-dictionary-for-py24/](http://code.activestate.com/recipes/576693-ordered-dictionary-for-py24/) :codeauthor: Raymond Hettinger :license: MIT

Initialize an ordered dictionary.

Signature is the same as for regular dictionaries, but keyword arguments are not recommended because their insertion order is arbitrary.

 `clear`() → None. Remove all items from od.[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.clear "Permalink to this definition")  

 `copy`() → a shallow copy of od[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.copy "Permalink to this definition")  

 *classmethod*`fromkeys`(*S*[, *v*]) → New ordered dictionary with keys from S[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.fromkeys "Permalink to this definition")  
and values equal to v (which defaults to None).

 `items`() → list of (key, value) pairs in od[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.items "Permalink to this definition")  

 `iteritems`()[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.iteritems "Permalink to this definition")  
od.iteritems -\> an iterator over the (key, value) items in od

 `iterkeys`() → an iterator over the keys in od[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.iterkeys "Permalink to this definition")  

 `itervalues`()[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.itervalues "Permalink to this definition")  
od.itervalues -\> an iterator over the values in od

 `keys`() → list of keys in od[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.keys "Permalink to this definition")  

 `pop`(*k*[, *d*]) → v, remove specified key and return the corresponding[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.pop "Permalink to this definition")  
value.

If key is not found, d is returned if given, otherwise KeyError is raised.

 `popitem`() → (k, v), return and remove a (key, value) pair.[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.popitem "Permalink to this definition")  
Pairs are returned in LIFO order if last is true or FIFO order if false.

 `setdefault`(*k*[, *d*]) → od.get(k,d), also set od[k]=d if k not in od[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.setdefault "Permalink to this definition")  

 `update`(*E*, *\*\*F*) → None. Update od from dict/iterable E and F.[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.update "Permalink to this definition")  
If E is a dict instance, does: for k in E: od[k] = E[k] If E has a .keys() method, does: for k in E.keys(): od[k] = E[k] Or if E is an iterable of items, does: for k, v in E: od[k] = v In either case, this is followed by: for k, v in F.items(): od[k] = v

 `values`() → list of values in od[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.values "Permalink to this definition")  

 `viewitems`() → a set-like object providing a view on od's items[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.viewitems "Permalink to this definition")  

 `viewkeys`() → a set-like object providing a view on od's keys[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.viewkeys "Permalink to this definition")  

 `viewvalues`() → an object providing a view on od's values[¶](#virttest.staging.backports.collections.OrderedDict.OrderedDict.viewvalues "Permalink to this definition")  

virttest.staging.backports.collections.defaultdict module[¶](#module-virttest.staging.backports.collections.defaultdict "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------------------

Backport of the defaultdict module, obtained from: [http://code.activestate.com/recipes/523034-emulate-collectionsdefaultdict/](http://code.activestate.com/recipes/523034-emulate-collectionsdefaultdict/)

 *class*`virttest.staging.backports.collections.defaultdict.``defaultdict`(*default\_factory=None*, *\*a*, *\*\*kw*)[¶](#virttest.staging.backports.collections.defaultdict.defaultdict "Permalink to this definition")  
Bases: `dict`

collections.defaultdict is a handy shortcut added in Python 2.5 which can be emulated in older versions of Python. This recipe tries to backport defaultdict exactly and aims to be safe to subclass and extend without worrying if the base class is in C or is being emulated.

[http://code.activestate.com/recipes/523034-emulate-collectionsdefaultdict/](http://code.activestate.com/recipes/523034-emulate-collectionsdefaultdict/) :codeauthor: Jason Kirtland :license: PSF

Changes: \* replaced self.items() with self.iteritems() to fix Pickle bug as recommended by Aaron Lav \* reformated with autopep8

 `copy`()[¶](#virttest.staging.backports.collections.defaultdict.defaultdict.copy "Permalink to this definition")  

virttest.staging.backports.collections.namedtuple module[¶](#module-virttest.staging.backports.collections.namedtuple "Permalink to this headline")
---------------------------------------------------------------------------------------------------------------------------------------------------

This module contains a backport for collections.namedtuple obtained from [http://code.activestate.com/recipes/500261-named-tuples/](http://code.activestate.com/recipes/500261-named-tuples/)

 `virttest.staging.backports.collections.namedtuple.``namedtuple`(*typename*, *field\_names*, *verbose=False*, *rename=False*)[¶](#virttest.staging.backports.collections.namedtuple.namedtuple "Permalink to this definition")  
Returns a new subclass of tuple with named fields.

    >>> Point = namedtuple('Point', 'x y')
    >>> Point.__doc__                   # docstring for the new class
    'Point(x, y)'
    >>> p = Point(11, y=22)             # instantiate with positional args or keywords
    >>> p[0] + p[1]                     # indexable like a plain tuple
    33
    >>> x, y = p                        # unpack like a regular tuple
    >>> x, y
    (11, 22)
    >>> p.x + p.y                       # fields also accessible by name
    33
    >>> d = p._asdict()                 # convert to a dictionary
    >>> d['x']
    11
    >>> Point(**d)                      # convert from a dictionary
    Point(x=11, y=22)
    >>> p._replace(x=100)               # _replace() is like str.replace() but targets named fields
    Point(x=100, y=22)

[http://code.activestate.com/recipes/500261-named-tuples/](http://code.activestate.com/recipes/500261-named-tuples/) :codeauthor: Raymond Hettinger :license: PSF

Changes: \* autopep8 reformatting

Module contents[¶](#module-virttest.staging.backports.collections "Permalink to this headline")
-----------------------------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.staging.backports.collections package](#)
    -   [Submodules](#submodules)
    -   [virttest.staging.backports.collections.OrderedDict module](#module-virttest.staging.backports.collections.OrderedDict)
    -   [virttest.staging.backports.collections.defaultdict module](#module-virttest.staging.backports.collections.defaultdict)
    -   [virttest.staging.backports.collections.namedtuple module](#module-virttest.staging.backports.collections.namedtuple)
    -   [Module contents](#module-virttest.staging.backports.collections)

#### Previous topic

[virttest.staging.backports package](virttest.staging.backports.html "previous chapter")

#### Next topic

[virttest.staging.backports.simplejson package](virttest.staging.backports.simplejson.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.staging.backports.collections.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.backports.simplejson.html "virttest.staging.backports.simplejson package") |
-   [previous](virttest.staging.backports.html "virttest.staging.backports package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.staging package](virttest.staging.html) »
-   [virttest.staging.backports package](virttest.staging.backports.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
