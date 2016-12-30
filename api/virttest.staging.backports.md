### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.backports.collections.html "virttest.staging.backports.collections package") |
-   [previous](virttest.staging.html "virttest.staging package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.staging package](virttest.staging.html) »

virttest.staging.backports package[¶](#virttest-staging-backports-package "Permalink to this headline")
=======================================================================================================

Subpackages[¶](#subpackages "Permalink to this headline")
---------------------------------------------------------

-   [virttest.staging.backports.collections package](virttest.staging.backports.collections.html)
    -   [Submodules](virttest.staging.backports.collections.html#submodules)
    -   [virttest.staging.backports.collections.OrderedDict module](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections.OrderedDict)
    -   [virttest.staging.backports.collections.defaultdict module](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections.defaultdict)
    -   [virttest.staging.backports.collections.namedtuple module](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections.namedtuple)
    -   [Module contents](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections)
-   [virttest.staging.backports.simplejson package](virttest.staging.backports.simplejson.html)
    -   [Submodules](virttest.staging.backports.simplejson.html#submodules)
    -   [virttest.staging.backports.simplejson.decoder module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.decoder)
    -   [virttest.staging.backports.simplejson.encoder module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.encoder)
    -   [virttest.staging.backports.simplejson.ordered\_dict module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.ordered_dict)
    -   [virttest.staging.backports.simplejson.scanner module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.scanner)
    -   [virttest.staging.backports.simplejson.tool module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.tool)
    -   [Module contents](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson)

Module contents[¶](#module-virttest.staging.backports "Permalink to this headline")
-----------------------------------------------------------------------------------

This module contains backported functions that are not present in Python 2.4 but are standard in more recent versions.

 `virttest.staging.backports.``all`(*iterable*)[¶](#virttest.staging.backports.all "Permalink to this definition")  
From [http://stackoverflow.com/questions/3785433/python-backports-for-some-methods](http://stackoverflow.com/questions/3785433/python-backports-for-some-methods) :codeauthor: Tim Pietzcker [http://stackoverflow.com/users/20670/tim-pietzcker](http://stackoverflow.com/users/20670/tim-pietzcker) licensed under cc-wiki with attribution required

 `virttest.staging.backports.``any`(*iterable*)[¶](#virttest.staging.backports.any "Permalink to this definition")  
From [http://stackoverflow.com/questions/3785433/python-backports-for-some-methods](http://stackoverflow.com/questions/3785433/python-backports-for-some-methods) :codeauthor: Tim Pietzcker [http://stackoverflow.com/users/20670/tim-pietzcker](http://stackoverflow.com/users/20670/tim-pietzcker) licensed under cc-wiki with attribution required

 `virttest.staging.backports.``bin`(*number*)[¶](#virttest.staging.backports.bin "Permalink to this definition")  
Adapted from [http://code.activestate.com/recipes/576847/](http://code.activestate.com/recipes/576847/) :codeauthor: Vishal Sapre :license: MIT

A foolishly simple look-up method of getting binary string from an integer This happens to be faster than all other ways!!!

 `virttest.staging.backports.``next`(*\*args*)[¶](#virttest.staging.backports.next "Permalink to this definition")  
Retrieve the next item from the iterator by calling its next() method. If default is given, it is returned if the iterator is exhausted, otherwise StopIteration is raised. New in version 2.6.

Parameters:

-   **iterator** (*iterator*) – the iterator
-   **default** (*object*) – the value to return if the iterator raises StopIteration

Returns:

The object returned by iterator.next()

Return type:

object

### [Table Of Contents](../index.html)

-   [virttest.staging.backports package](#)
    -   [Subpackages](#subpackages)
    -   [Module contents](#module-virttest.staging.backports)

#### Previous topic

[virttest.staging package](virttest.staging.html "previous chapter")

#### Next topic

[virttest.staging.backports.collections package](virttest.staging.backports.collections.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.staging.backports.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.backports.collections.html "virttest.staging.backports.collections package") |
-   [previous](virttest.staging.html "virttest.staging package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.staging package](virttest.staging.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
