### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.utils_test.html "virttest.utils_test package") |
-   [previous](virttest.tests.html "virttest.tests package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

virttest.unittest\_utils package[¶](#virttest-unittest-utils-package "Permalink to this headline")
==================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.unittest\_utils.mock module[¶](#module-virttest.unittest_utils.mock "Permalink to this headline")
----------------------------------------------------------------------------------------------------------

 *exception*`virttest.unittest_utils.mock.``CheckPlaybackError`[¶](#virttest.unittest_utils.mock.CheckPlaybackError "Permalink to this definition")  
Bases: `exceptions.Exception`

Raised when mock playback does not match recorded calls.

 *class*`virttest.unittest_utils.mock.``SaveDataAfterCloseStringIO`(*buf=''*)[¶](#virttest.unittest_utils.mock.SaveDataAfterCloseStringIO "Permalink to this definition")  
Bases: `StringIO.StringIO`

Saves the contents in a final\_data property when close() is called.

Useful as a mock output file object to test both that the file was closed and what was written.

Properties:  
final\_data: Set to the StringIO’s getvalue() data when close() is  
called. None if close() has not been called.

 `close`()[¶](#virttest.unittest_utils.mock.SaveDataAfterCloseStringIO.close "Permalink to this definition")  

 `final_data`*= None*[¶](#virttest.unittest_utils.mock.SaveDataAfterCloseStringIO.final_data "Permalink to this definition")  

 *exception*`virttest.unittest_utils.mock.``StubNotFoundError`[¶](#virttest.unittest_utils.mock.StubNotFoundError "Permalink to this definition")  
Bases: `exceptions.Exception`

Raised when god is asked to unstub an attribute that was not stubbed

 *class*`virttest.unittest_utils.mock.``anything_comparator`[¶](#virttest.unittest_utils.mock.anything_comparator "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.argument_comparator`](#virttest.unittest_utils.mock.argument_comparator "virttest.unittest_utils.mock.argument_comparator")

 `is_satisfied_by`(*parameter*)[¶](#virttest.unittest_utils.mock.anything_comparator.is_satisfied_by "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``argument_comparator`[¶](#virttest.unittest_utils.mock.argument_comparator "Permalink to this definition")  
Bases: `object`

 `is_satisfied_by`(*parameter*)[¶](#virttest.unittest_utils.mock.argument_comparator.is_satisfied_by "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``base_mapping`(*symbol*, *return\_obj*, *\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.base_mapping "Permalink to this definition")  
Bases: `object`

 `match`(*\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.base_mapping.match "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``equality_comparator`(*value*)[¶](#virttest.unittest_utils.mock.equality_comparator "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.argument_comparator`](#virttest.unittest_utils.mock.argument_comparator "virttest.unittest_utils.mock.argument_comparator")

 `is_satisfied_by`(*parameter*)[¶](#virttest.unittest_utils.mock.equality_comparator.is_satisfied_by "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``function_any_args_mapping`(*symbol*, *return\_val*, *\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.function_any_args_mapping "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.function_mapping`](#virttest.unittest_utils.mock.function_mapping "virttest.unittest_utils.mock.function_mapping")

A mock function mapping that doesn’t verify its arguments.

 `match`(*\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.function_any_args_mapping.match "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``function_mapping`(*symbol*, *return\_val*, *\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.function_mapping "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.base_mapping`](#virttest.unittest_utils.mock.base_mapping "virttest.unittest_utils.mock.base_mapping")

 `and_raises`(*error*)[¶](#virttest.unittest_utils.mock.function_mapping.and_raises "Permalink to this definition")  

 `and_return`(*return\_obj*)[¶](#virttest.unittest_utils.mock.function_mapping.and_return "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``is_instance_comparator`(*cls*)[¶](#virttest.unittest_utils.mock.is_instance_comparator "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.argument_comparator`](#virttest.unittest_utils.mock.argument_comparator "virttest.unittest_utils.mock.argument_comparator")

 `is_satisfied_by`(*parameter*)[¶](#virttest.unittest_utils.mock.is_instance_comparator.is_satisfied_by "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``is_string_comparator`[¶](#virttest.unittest_utils.mock.is_string_comparator "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.argument_comparator`](#virttest.unittest_utils.mock.argument_comparator "virttest.unittest_utils.mock.argument_comparator")

 `is_satisfied_by`(*parameter*)[¶](#virttest.unittest_utils.mock.is_string_comparator.is_satisfied_by "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``mask_function`(*symbol*, *original\_function*, *default\_return\_val=None*, *record=None*, *playback=None*)[¶](#virttest.unittest_utils.mock.mask_function "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.mock_function`](#virttest.unittest_utils.mock.mock_function "virttest.unittest_utils.mock.mock_function")

 `run_original_function`(*\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.mask_function.run_original_function "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``mock_class`(*cls*, *name*, *default\_ret\_val=None*, *record=None*, *playback=None*)[¶](#virttest.unittest_utils.mock.mock_class "Permalink to this definition")  
Bases: `object`

 *class*`virttest.unittest_utils.mock.``mock_function`(*symbol*, *default\_return\_val=None*, *record=None*, *playback=None*)[¶](#virttest.unittest_utils.mock.mock_function "Permalink to this definition")  
Bases: `object`

 `expect_any_call`()[¶](#virttest.unittest_utils.mock.mock_function.expect_any_call "Permalink to this definition")  
Like expect\_call but don’t give a hoot what arguments are passed.

 `expect_call`(*\*args*, *\*\*dargs*)[¶](#virttest.unittest_utils.mock.mock_function.expect_call "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``mock_god`(*debug=False*, *fail\_fast=True*, *ut=None*)[¶](#virttest.unittest_utils.mock.mock_god "Permalink to this definition")  
Bases: `object`

With debug=True, all recorded method calls will be printed as they happen. With fail\_fast=True, unexpected calls will immediately cause an exception to be raised. With False, they will be silently recorded and only reported when check\_playback() is called.

 `NONEXISTENT_ATTRIBUTE`*= \<object object at 0x76f1d60\>*[¶](#virttest.unittest_utils.mock.mock_god.NONEXISTENT_ATTRIBUTE "Permalink to this definition")  

 `check_playback`()[¶](#virttest.unittest_utils.mock.mock_god.check_playback "Permalink to this definition")  
Report any errors that were encounterd during calls to \_\_method\_playback().

 `create_mock_class`(*cls*, *name*, *default\_ret\_val=None*)[¶](#virttest.unittest_utils.mock.mock_god.create_mock_class "Permalink to this definition")  
Given something that defines a namespace cls (class, object, module), and a (hopefully unique) name, will create a mock\_class object with that name and that possesses all the public attributes of cls. default\_ret\_val sets the default\_ret\_val on all methods of the cls mock.

 `create_mock_class_obj`(*cls*, *name*, *default\_ret\_val=None*)[¶](#virttest.unittest_utils.mock.mock_god.create_mock_class_obj "Permalink to this definition")  

 `create_mock_function`(*symbol*, *default\_return\_val=None*)[¶](#virttest.unittest_utils.mock.mock_god.create_mock_function "Permalink to this definition")  
create a mock\_function with name symbol and default return value of default\_ret\_val.

 `mock_io`()[¶](#virttest.unittest_utils.mock.mock_god.mock_io "Permalink to this definition")  
Mocks and saves the stdout & stderr output

 `mock_up`(*obj*, *name*, *default\_ret\_val=None*)[¶](#virttest.unittest_utils.mock.mock_god.mock_up "Permalink to this definition")  
Given an object (class instance or module) and a registration name, then replace all its methods with mock function objects (passing the orignal functions to the mock functions).

 `set_fail_fast`(*fail\_fast*)[¶](#virttest.unittest_utils.mock.mock_god.set_fail_fast "Permalink to this definition")  

 `stub_class`(*namespace*, *symbol*)[¶](#virttest.unittest_utils.mock.mock_god.stub_class "Permalink to this definition")  

 `stub_class_method`(*cls*, *symbol*)[¶](#virttest.unittest_utils.mock.mock_god.stub_class_method "Permalink to this definition")  

 `stub_function`(*namespace*, *symbol*)[¶](#virttest.unittest_utils.mock.mock_god.stub_function "Permalink to this definition")  

 `stub_function_to_return`(*namespace*, *symbol*, *object\_to\_return*)[¶](#virttest.unittest_utils.mock.mock_god.stub_function_to_return "Permalink to this definition")  
Stub out a function with one that always returns a fixed value.

Parameters:

-   **namespace** – The namespace containing the function to stub out.
-   **symbol** – The attribute within the namespace to stub out.
-   **object\_to\_return** – The value that the stub should return whenever it is called.

 `stub_with`(*namespace*, *symbol*, *new\_attribute*)[¶](#virttest.unittest_utils.mock.mock_god.stub_with "Permalink to this definition")  

 `unmock_io`()[¶](#virttest.unittest_utils.mock.mock_god.unmock_io "Permalink to this definition")  
Restores the stdout & stderr, and returns both output strings

 `unstub`(*namespace*, *symbol*)[¶](#virttest.unittest_utils.mock.mock_god.unstub "Permalink to this definition")  

 `unstub_all`()[¶](#virttest.unittest_utils.mock.mock_god.unstub_all "Permalink to this definition")  

 *class*`virttest.unittest_utils.mock.``regex_comparator`(*pattern*, *flags=0*)[¶](#virttest.unittest_utils.mock.regex_comparator "Permalink to this definition")  
Bases: [`virttest.unittest_utils.mock.argument_comparator`](#virttest.unittest_utils.mock.argument_comparator "virttest.unittest_utils.mock.argument_comparator")

 `is_satisfied_by`(*parameter*)[¶](#virttest.unittest_utils.mock.regex_comparator.is_satisfied_by "Permalink to this definition")  

Module contents[¶](#module-virttest.unittest_utils "Permalink to this headline")
--------------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.unittest\_utils package](#)
    -   [Submodules](#submodules)
    -   [virttest.unittest\_utils.mock module](#module-virttest.unittest_utils.mock)
    -   [Module contents](#module-virttest.unittest_utils)

#### Previous topic

[virttest.tests package](virttest.tests.html "previous chapter")

#### Next topic

[virttest.utils\_test package](virttest.utils_test.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.unittest_utils.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.utils_test.html "virttest.utils_test package") |
-   [previous](virttest.tests.html "virttest.tests package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
