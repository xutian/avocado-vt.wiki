### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.html "virttest.staging package") |
-   [previous](virttest.qemu_devices.html "virttest.qemu_devices package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

virttest.remote\_commander package[¶](#virttest-remote-commander-package "Permalink to this headline")
======================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.remote\_commander.messenger module[¶](#module-virttest.remote_commander.messenger "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------

Created on Dec 6, 2013

author:

jzupka, astepano

contact:

Andrei Stepanov \<[astepano@redhat.com](mailto:astepano%40redhat.com)\>

 *class*`virttest.remote_commander.messenger.``DataWrapper`[¶](#virttest.remote_commander.messenger.DataWrapper "Permalink to this definition")  
Bases: `object`

Basic implementation of IOWrapper for stdio.

 `decode`(*data*)[¶](#virttest.remote_commander.messenger.DataWrapper.decode "Permalink to this definition")  
Decodes the data which was read.

Returns:

decoded data.

 `encode`(*data*)[¶](#virttest.remote_commander.messenger.DataWrapper.encode "Permalink to this definition")  
Encode data.

Returns:

encoded data.

 *class*`virttest.remote_commander.messenger.``DataWrapperBase64`[¶](#virttest.remote_commander.messenger.DataWrapperBase64 "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.DataWrapper`](#virttest.remote_commander.messenger.DataWrapper "virttest.remote_commander.messenger.DataWrapper")

Basic implementation of IOWrapper for stdio.

 `decode`(*data*)[¶](#virttest.remote_commander.messenger.DataWrapperBase64.decode "Permalink to this definition")  

 `encode`(*data*)[¶](#virttest.remote_commander.messenger.DataWrapperBase64.encode "Permalink to this definition")  

 *class*`virttest.remote_commander.messenger.``IOWrapper`(*obj*)[¶](#virttest.remote_commander.messenger.IOWrapper "Permalink to this definition")  
Bases: `object`

Class encaptulates io opearation to be more consist in different implementations. (stdio, sockets, etc..)

Parameters:

**obj** – IO obj for example file decriptor.

 `close`()[¶](#virttest.remote_commander.messenger.IOWrapper.close "Permalink to this definition")  

 `fileno`()[¶](#virttest.remote_commander.messenger.IOWrapper.fileno "Permalink to this definition")  
Function should return file descriptor number. If object should be used for standard io operation.

Returns:

File number.

 `read`(*max\_len*, *timeout=None*)[¶](#virttest.remote_commander.messenger.IOWrapper.read "Permalink to this definition")  
Read function should be reinmplemented as blocking reading from data source when timeout is None and nonblocking for timeout is not None. Implementation example StdIWrapper.

Params max\_len:

Max len of readed data.

Parameters:

**timeout** (*float*) – Timeout of reading operation.

Returns:

Readed data.

 `write`(*data*)[¶](#virttest.remote_commander.messenger.IOWrapper.write "Permalink to this definition")  
Write funciton should be implemented for object uded for writing.

Parameters:

**data** (*str.*) – Data to write.

 *class*`virttest.remote_commander.messenger.``Messenger`(*stdin*, *stdout*)[¶](#virttest.remote_commander.messenger.Messenger "Permalink to this definition")  
Bases: `object`

Class could be used for communication between two python process connected by communication canal wrapped by IOWrapper class. Pickling is used for communication and thus it is possible to communicate every picleable object.

Params stdin:

Object for read data from communication interface.

Params stdout:

Object for write data to communication interface.

 `close`()[¶](#virttest.remote_commander.messenger.Messenger.close "Permalink to this definition")  

 `flush_stdin`()[¶](#virttest.remote_commander.messenger.Messenger.flush_stdin "Permalink to this definition")  
Flush all input data from communication interface.

 `format_msg`(*data*)[¶](#virttest.remote_commander.messenger.Messenger.format_msg "Permalink to this definition")  
Format message where first 10 char is length of message and rest is piclked message.

 `read_msg`(*timeout=None*)[¶](#virttest.remote_commander.messenger.Messenger.read_msg "Permalink to this definition")  
Read data from com interface.

Parameters:

**timeout** (*float*) – timeout for reading data.

Returns:

(True, data) when reading is successful. (False, None) when other side is closed. (None, None) when reading is timeouted.

 `write_msg`(*data*)[¶](#virttest.remote_commander.messenger.Messenger.write_msg "Permalink to this definition")  
Write formated message to communication interface.

 *exception*`virttest.remote_commander.messenger.``MessengerError`(*msg*)[¶](#virttest.remote_commander.messenger.MessengerError "Permalink to this definition")  
Bases: `exceptions.Exception`

 *class*`virttest.remote_commander.messenger.``StdIOWrapper`(*obj*)[¶](#virttest.remote_commander.messenger.StdIOWrapper "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.IOWrapper`](#virttest.remote_commander.messenger.IOWrapper "virttest.remote_commander.messenger.IOWrapper"), [`virttest.remote_commander.messenger.DataWrapper`](#virttest.remote_commander.messenger.DataWrapper "virttest.remote_commander.messenger.DataWrapper")

Basic implementation of IOWrapper for stdio.

Parameters:

**obj** – IO obj for example file decriptor.

 `close`()[¶](#virttest.remote_commander.messenger.StdIOWrapper.close "Permalink to this definition")  

 `fileno`()[¶](#virttest.remote_commander.messenger.StdIOWrapper.fileno "Permalink to this definition")  

 *class*`virttest.remote_commander.messenger.``StdIOWrapperIn`(*obj*)[¶](#virttest.remote_commander.messenger.StdIOWrapperIn "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.StdIOWrapper`](#virttest.remote_commander.messenger.StdIOWrapper "virttest.remote_commander.messenger.StdIOWrapper")

Basic implementation of IOWrapper for stdin

Parameters:

**obj** – IO obj for example file decriptor.

 `read`(*max\_len*, *timeout=None*)[¶](#virttest.remote_commander.messenger.StdIOWrapperIn.read "Permalink to this definition")  

 *class*`virttest.remote_commander.messenger.``StdIOWrapperInBase64`(*obj*)[¶](#virttest.remote_commander.messenger.StdIOWrapperInBase64 "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.StdIOWrapperIn`](#virttest.remote_commander.messenger.StdIOWrapperIn "virttest.remote_commander.messenger.StdIOWrapperIn"), [`virttest.remote_commander.messenger.DataWrapperBase64`](#virttest.remote_commander.messenger.DataWrapperBase64 "virttest.remote_commander.messenger.DataWrapperBase64")

Basic implementation of IOWrapper for stdin

Parameters:

**obj** – IO obj for example file decriptor.

 *class*`virttest.remote_commander.messenger.``StdIOWrapperOut`(*obj*)[¶](#virttest.remote_commander.messenger.StdIOWrapperOut "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.StdIOWrapper`](#virttest.remote_commander.messenger.StdIOWrapper "virttest.remote_commander.messenger.StdIOWrapper")

Basic implementation of IOWrapper for stdout

Parameters:

**obj** – IO obj for example file decriptor.

 `write`(*data*)[¶](#virttest.remote_commander.messenger.StdIOWrapperOut.write "Permalink to this definition")  

 *class*`virttest.remote_commander.messenger.``StdIOWrapperOutBase64`(*obj*)[¶](#virttest.remote_commander.messenger.StdIOWrapperOutBase64 "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.StdIOWrapperOut`](#virttest.remote_commander.messenger.StdIOWrapperOut "virttest.remote_commander.messenger.StdIOWrapperOut"), [`virttest.remote_commander.messenger.DataWrapperBase64`](#virttest.remote_commander.messenger.DataWrapperBase64 "virttest.remote_commander.messenger.DataWrapperBase64")

Basic implementation of IOWrapper for stdout

Parameters:

**obj** – IO obj for example file decriptor.

virttest.remote\_commander.remote\_interface module[¶](#module-virttest.remote_commander.remote_interface "Permalink to this headline")
---------------------------------------------------------------------------------------------------------------------------------------

Created on Dec 11, 2013

author:

jzupka, astepano

contact:

Andrei Stepanov \<[astepano@redhat.com](mailto:astepano%40redhat.com)\>

 *class*`virttest.remote_commander.remote_interface.``BaseCmd`(*func\_cmd*, *\*args*, *\*\*kargs*)[¶](#virttest.remote_commander.remote_interface.BaseCmd "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_interface.CmdMessage`](#virttest.remote_commander.remote_interface.CmdMessage "virttest.remote_commander.remote_interface.CmdMessage")

Class used for moveing information about commands between master and slave.

 `args`[¶](#virttest.remote_commander.remote_interface.BaseCmd.args "Permalink to this definition")  

 `cmd_hash`[¶](#virttest.remote_commander.remote_interface.BaseCmd.cmd_hash "Permalink to this definition")  

 `func`[¶](#virttest.remote_commander.remote_interface.BaseCmd.func "Permalink to this definition")  

 `is_async`()[¶](#virttest.remote_commander.remote_interface.BaseCmd.is_async "Permalink to this definition")  
Returns:

True if command is async else False

 `is_finished`()[¶](#virttest.remote_commander.remote_interface.BaseCmd.is_finished "Permalink to this definition")  
Returns:

True if command is finished else False

 `kargs`[¶](#virttest.remote_commander.remote_interface.BaseCmd.kargs "Permalink to this definition")  

 `nh_stderr`[¶](#virttest.remote_commander.remote_interface.BaseCmd.nh_stderr "Permalink to this definition")  

 `nh_stdin`[¶](#virttest.remote_commander.remote_interface.BaseCmd.nh_stdin "Permalink to this definition")  

 `nh_stdout`[¶](#virttest.remote_commander.remote_interface.BaseCmd.nh_stdout "Permalink to this definition")  

 `results`[¶](#virttest.remote_commander.remote_interface.BaseCmd.results "Permalink to this definition")  

 `single_cmd_id`*= 0*[¶](#virttest.remote_commander.remote_interface.BaseCmd.single_cmd_id "Permalink to this definition")  

 `update`(*basecmd*)[¶](#virttest.remote_commander.remote_interface.BaseCmd.update "Permalink to this definition")  
Sync local class with class moved over the messanger.

Parameters:

**basecmd** ([*BaseCmd*](#virttest.remote_commander.remote_interface.BaseCmd "virttest.remote_commander.remote_interface.BaseCmd")) – basecmd from which should be sync data to this instance

 `update_cmd_hash`(*basecmd*)[¶](#virttest.remote_commander.remote_interface.BaseCmd.update_cmd_hash "Permalink to this definition")  

 *class*`virttest.remote_commander.remote_interface.``CmdMessage`(*cmd\_id*)[¶](#virttest.remote_commander.remote_interface.CmdMessage "Permalink to this definition")  
Bases: `object`

Base cmd message class

 `cmd_id`[¶](#virttest.remote_commander.remote_interface.CmdMessage.cmd_id "Permalink to this definition")  

 `isCmdMsg`()[¶](#virttest.remote_commander.remote_interface.CmdMessage.isCmdMsg "Permalink to this definition")  

 *class*`virttest.remote_commander.remote_interface.``CmdQuery`(*\*args*, *\*\*kargs*)[¶](#virttest.remote_commander.remote_interface.CmdQuery "Permalink to this definition")  
Bases: `object`

Command-msg-request from VM to avocado-vt test.

Command for asking from VM to avocado-vt.

Parameters:

-   **args** – Something pickable. Is irrelevant for messenger.
-   **kargs** – Something pickable. Is irrelevant for messenger.

 *class*`virttest.remote_commander.remote_interface.``CmdRespond`(*respond*)[¶](#virttest.remote_commander.remote_interface.CmdRespond "Permalink to this definition")  
Bases: `object`

Command-msg-answer from avocado-test to VM.

Command for answering avocado-vt to VM.

Parameters:

**respond** – Something pickable. Is irrelevant for messenger.

 *exception*`virttest.remote_commander.remote_interface.``CmdTraceBack`(*msg*)[¶](#virttest.remote_commander.remote_interface.CmdTraceBack "Permalink to this definition")  
Bases: `exceptions.Exception`

Represent back-trace used for error tracing on remote side.

 *exception*`virttest.remote_commander.remote_interface.``CommanderError`(*msg*)[¶](#virttest.remote_commander.remote_interface.CommanderError "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_interface.MessengerError`](#virttest.remote_commander.remote_interface.MessengerError "virttest.remote_commander.remote_interface.MessengerError")

Represent error in Commnader

 *exception*`virttest.remote_commander.remote_interface.``MessengerError`(*msg*)[¶](#virttest.remote_commander.remote_interface.MessengerError "Permalink to this definition")  
Bases: `exceptions.Exception`

Represented error in messanger.

 *class*`virttest.remote_commander.remote_interface.``StdErr`(*msg*, *cmd\_id=None*)[¶](#virttest.remote_commander.remote_interface.StdErr "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_interface.StdStream`](#virttest.remote_commander.remote_interface.StdStream "virttest.remote_commander.remote_interface.StdStream")

Represent message from stderr string data from remote client

 `cmd_id`[¶](#virttest.remote_commander.remote_interface.StdErr.cmd_id "Permalink to this definition")  

 `msg`[¶](#virttest.remote_commander.remote_interface.StdErr.msg "Permalink to this definition")  

 *class*`virttest.remote_commander.remote_interface.``StdOut`(*msg*, *cmd\_id=None*)[¶](#virttest.remote_commander.remote_interface.StdOut "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_interface.StdStream`](#virttest.remote_commander.remote_interface.StdStream "virttest.remote_commander.remote_interface.StdStream")

Represent message from stdout string data from remote client

 `cmd_id`[¶](#virttest.remote_commander.remote_interface.StdOut.cmd_id "Permalink to this definition")  

 `msg`[¶](#virttest.remote_commander.remote_interface.StdOut.msg "Permalink to this definition")  

 *class*`virttest.remote_commander.remote_interface.``StdStream`(*msg*, *cmd\_id=None*)[¶](#virttest.remote_commander.remote_interface.StdStream "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_interface.CmdMessage`](#virttest.remote_commander.remote_interface.CmdMessage "virttest.remote_commander.remote_interface.CmdMessage")

Represent message string data from remote client

 `msg`[¶](#virttest.remote_commander.remote_interface.StdStream.msg "Permalink to this definition")  

virttest.remote\_commander.remote\_master module[¶](#module-virttest.remote_commander.remote_master "Permalink to this headline")
---------------------------------------------------------------------------------------------------------------------------------

Created on Dec 6, 2013

author:

jzupka, astepano

contact:

Andrei Stepanov \<[astepano@redhat.com](mailto:astepano%40redhat.com)\>

 *class*`virttest.remote_commander.remote_master.``CmdEncapsulation`(*master*, *obj\_name*, *name*)[¶](#virttest.remote_commander.remote_master.CmdEncapsulation "Permalink to this definition")  
Bases: `object`

Class parse command name cmd.nohup.shell -\> [“nohup”, “shell”]

 *class*`virttest.remote_commander.remote_master.``CmdMaster`(*commander*, *name*, *\*args*, *\*\*kargs*)[¶](#virttest.remote_commander.remote_master.CmdMaster "Permalink to this definition")  
Bases: `object`

Representation of BaseCmd on master side.

Params commander:

 

Commander from which was command started.

Params name:

Name parsed to string representation

Parmas args:

list to arguments to cmd.

Params kargs:

{}

 `basecmd`[¶](#virttest.remote_commander.remote_master.CmdMaster.basecmd "Permalink to this definition")  
Property basecmd getter

 `getbasecmd`()[¶](#virttest.remote_commander.remote_master.CmdMaster.getbasecmd "Permalink to this definition")  
Property basecmd getter

 `getstderr`()[¶](#virttest.remote_commander.remote_master.CmdMaster.getstderr "Permalink to this definition")  
Property stderr getter

 `getstdout`()[¶](#virttest.remote_commander.remote_master.CmdMaster.getstdout "Permalink to this definition")  
Property stdout getter

 `send_stdin`(*msg*)[¶](#virttest.remote_commander.remote_master.CmdMaster.send_stdin "Permalink to this definition")  
Send data to stdin

 `set_commander`(*commander*)[¶](#virttest.remote_commander.remote_master.CmdMaster.set_commander "Permalink to this definition")  
For nohup commands it allows connect cmd to new created commander.

 `setbasecmd`(*value*)[¶](#virttest.remote_commander.remote_master.CmdMaster.setbasecmd "Permalink to this definition")  
Property basecmd setter \_resuls\_cnt identify if value was change from last reading.

 `setstderr`(*value*)[¶](#virttest.remote_commander.remote_master.CmdMaster.setstderr "Permalink to this definition")  
Property stderr setter \_stderr\_cnt identify if value was change from last reading.

 `setstdout`(*value*)[¶](#virttest.remote_commander.remote_master.CmdMaster.setstdout "Permalink to this definition")  
Property stdout setter \_stdout\_cnt identify if value was change from last reading.

 `stderr`[¶](#virttest.remote_commander.remote_master.CmdMaster.stderr "Permalink to this definition")  
Property stderr getter

 `stdout`[¶](#virttest.remote_commander.remote_master.CmdMaster.stdout "Permalink to this definition")  
Property stdout getter

 `wait`()[¶](#virttest.remote_commander.remote_master.CmdMaster.wait "Permalink to this definition")  
Wait until command return results.

 `wait_response`()[¶](#virttest.remote_commander.remote_master.CmdMaster.wait_response "Permalink to this definition")  
Wait until command return any cmd.

 *exception*`virttest.remote_commander.remote_master.``CmdTimeout`(*msg*)[¶](#virttest.remote_commander.remote_master.CmdTimeout "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_interface.MessengerError`](#virttest.remote_commander.remote_interface.MessengerError "virttest.remote_commander.remote_interface.MessengerError")

Raised when waiting for cmd exceeds time define by timeout.

 *class*`virttest.remote_commander.remote_master.``Commander`[¶](#virttest.remote_commander.remote_master.Commander "Permalink to this definition")  
Bases: `object`

Commander representation for transfer over network.

 *class*`virttest.remote_commander.remote_master.``CommanderMaster`(*stdin*, *stdout*, *debug=False*)[¶](#virttest.remote_commander.remote_master.CommanderMaster "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.Messenger`](#virttest.remote_commander.messenger.Messenger "virttest.remote_commander.messenger.Messenger")

Class commander master is responsible for communication with commander slave. It invoke commands to slave part and receive messages from them. For communication is used only stdin and stdout which are streams from slave part.

 `close`()[¶](#virttest.remote_commander.remote_master.CommanderMaster.close "Permalink to this definition")  

 `cmd`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.cmd "Permalink to this definition")  
Invoke command on client side.

 `listen_cmds`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.listen_cmds "Permalink to this definition")  
Manage basecmds from slave side.

 `listen_errors`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.listen_errors "Permalink to this definition")  
Listen for errors raised from slave part of commander.

 `listen_messenger`(*timeout=60*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.listen_messenger "Permalink to this definition")  
Wait for msg from slave side and take care about them.

 `listen_queries`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.listen_queries "Permalink to this definition")  
Manage queries from slave side.

 `listen_streams`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.listen_streams "Permalink to this definition")  
Listen on all streams included in Commander commands.

 `set_responder`(*responder*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.set_responder "Permalink to this definition")  
Warning:

Users’s helper becomes a part of a remote\_commander. remote\_commander is treated as a session. All sessions are part of BaseVM object. If you provide unpickable helper then your BaseVM also becomes unpickable. You can catch something like:

    File "/usr/lib64/python2.7/copy_reg.py", line 74, in _reduce_ex
    getstate = self.__getstate__
    KeyError: '__getstate__'

For more info see:

    https://github.com/avocado-framework/avocado-vt/issues/455

 `wait`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.wait "Permalink to this definition")  
Wait until command return results.

 `wait_response`(*cmd*)[¶](#virttest.remote_commander.remote_master.CommanderMaster.wait_response "Permalink to this definition")  
Wait until command return any cmd.

 `virttest.remote_commander.remote_master.``getsource`(*obj*)[¶](#virttest.remote_commander.remote_master.getsource "Permalink to this definition")  

 `virttest.remote_commander.remote_master.``wait_timeout`(*timeout*)[¶](#virttest.remote_commander.remote_master.wait_timeout "Permalink to this definition")  

virttest.remote\_commander.remote\_runner module[¶](#module-virttest.remote_commander.remote_runner "Permalink to this headline")
---------------------------------------------------------------------------------------------------------------------------------

Created on Dec 6, 2013

author:

jzupka, astepano

contact:

Andrei Stepanov \<[astepano@redhat.com](mailto:astepano%40redhat.com)\>

 *class*`virttest.remote_commander.remote_runner.``CmdFinish`(*parent=False*)[¶](#virttest.remote_commander.remote_runner.CmdFinish "Permalink to this definition")  
Bases: `object`

Class used for communication with child process. This class

 `pid`[¶](#virttest.remote_commander.remote_runner.CmdFinish.pid "Permalink to this definition")  

 *class*`virttest.remote_commander.remote_runner.``CmdSlave`(*baseCmd*)[¶](#virttest.remote_commander.remote_runner.CmdSlave "Permalink to this definition")  
Bases: `object`

Representation of BaseCmd on slave side.

Parameters:

**baseCmd** – basecmd for encapsulation.

 `close_pipes`()[¶](#virttest.remote_commander.remote_runner.CmdSlave.close_pipes "Permalink to this definition")  
Close command communication pipe.

 `finish`(*commander*)[¶](#virttest.remote_commander.remote_runner.CmdSlave.finish "Permalink to this definition")  
Remove cmd from commander commands on finish of process.

 `parse_func_name`(*func\_name*, *commander*)[¶](#virttest.remote_commander.remote_runner.CmdSlave.parse_func_name "Permalink to this definition")  
Parse name sended from master.

format: `["manage|async|nohup| ", "fnname1", "fnname2", ...]`

Parameters:

-   **func\_name** – Function name
-   **commander** – Where to execute the command (remote or local)

 `recover_fds`()[¶](#virttest.remote_commander.remote_runner.CmdSlave.recover_fds "Permalink to this definition")  
Helper function for reconnect to daemon/nohup process.

 `recover_paths`()[¶](#virttest.remote_commander.remote_runner.CmdSlave.recover_paths "Permalink to this definition")  
Helper function for reconnect to daemon/nohup process.

 `work`()[¶](#virttest.remote_commander.remote_runner.CmdSlave.work "Permalink to this definition")  
Wait for message from running child process

 *class*`virttest.remote_commander.remote_runner.``CommanderSlave`(*stdin*, *stdout*, *o\_stdout*, *o\_stderr*)[¶](#virttest.remote_commander.remote_runner.CommanderSlave "Permalink to this definition")  
Bases: [`virttest.remote_commander.messenger.Messenger`](#virttest.remote_commander.messenger.Messenger "virttest.remote_commander.messenger.Messenger")

Class commander slace is responsible for communication with commander master. It invoke commands to slave part and receive messages from them. For communication is used only stdin and stdout which are streams from slave part.

 `cmd_loop`()[¶](#virttest.remote_commander.remote_runner.CommanderSlave.cmd_loop "Permalink to this definition")  
Wait for commands from master and receive results and outputs from commands.

 *class*`virttest.remote_commander.remote_runner.``CommanderSlaveCmds`(*stdin*, *stdout*, *o\_stdout*, *o\_stderr*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds "Permalink to this definition")  
Bases: [`virttest.remote_commander.remote_runner.CommanderSlave`](#virttest.remote_commander.remote_runner.CommanderSlave "virttest.remote_commander.remote_runner.CommanderSlave")

Class extends CommanderSlave and adds to them special commands like shell process, interactive python, send\_msg to cmd.

 `add_function`(*f\_code*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.add_function "Permalink to this definition")  
Adds function to client code.

Parameters:

**f\_code** (*str.*) – Code of function.

 `copy_file`(*name*, *path*, *content*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.copy_file "Permalink to this definition")  
Really naive implementation of copping files. Should be used only for short files.

 `exit`()[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.exit "Permalink to this definition")  
Method for killing command slave.

 `import_src`(*name*, *path=None*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.import_src "Permalink to this definition")  
Import file to running python session.

 `interactive`()[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.interactive "Permalink to this definition")  
Starts interactive python.

 `python_file_run_with_helper`(*test\_path*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.python_file_run_with_helper "Permalink to this definition")  
Call run() function at external python module.

Parameters:

**test\_path** – Path to python file. Call run() at this module.

Returns:

module.run().return

 `register_cmd`(*basecmd*, *basecmd\_cmd\_id*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.register_cmd "Permalink to this definition")  
Second side of set\_commander cmd from master. It register existing cmd to CommandSlave dict.

Parameters:

-   **basecmd** ([*BaseCmd*](#virttest.remote_commander.remote_interface.BaseCmd "virttest.remote_commander.remote_interface.BaseCmd")) – cmd which should be added to CommandSlave dict
-   **basecmd\_cmd\_id** (*int*) – number under which should be stored

 `send_msg`(*msg*, *cmd\_id*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.send_msg "Permalink to this definition")  
Send msg to cmd with id == cmd\_id

Parameters:

-   **msg** (*str*) – message passed to cmd over the stdin
-   **cmd\_id** – id of cmd.

 `shell`(*cmd*)[¶](#virttest.remote_commander.remote_runner.CommanderSlaveCmds.shell "Permalink to this definition")  
Starts shell process. Stdout is automatically copyed to basecmd.stdout

Parameters:

**cmd** – Command which should be started.

Returns:

basecmd with return code of cmd.

 *class*`virttest.remote_commander.remote_runner.``Helper`(*messenger*)[¶](#virttest.remote_commander.remote_runner.Helper "Permalink to this definition")  
Bases: `object`

Passed to external test on VM.

 `flush_buf`()[¶](#virttest.remote_commander.remote_runner.Helper.flush_buf "Permalink to this definition")  

 `info`(*\*args*, *\*\*kargs*)[¶](#virttest.remote_commander.remote_runner.Helper.info "Permalink to this definition")  

 `messenger`[¶](#virttest.remote_commander.remote_runner.Helper.messenger "Permalink to this definition")  

 `query_master`(*\*args*, *\*\*kargs*)[¶](#virttest.remote_commander.remote_runner.Helper.query_master "Permalink to this definition")  
Read CmdRespond from master.

 `virttest.remote_commander.remote_runner.``clean_tmp_dir`(*path*)[¶](#virttest.remote_commander.remote_runner.clean_tmp_dir "Permalink to this definition")  
Clean up directory.

 `virttest.remote_commander.remote_runner.``close_unused_fds`(*fds*)[¶](#virttest.remote_commander.remote_runner.close_unused_fds "Permalink to this definition")  
Close all file descriptors which are not necessary anymore.

Parameters:

**fds** (*builtin.list*) – file descriptors

 `virttest.remote_commander.remote_runner.``create_process_cmd`()[¶](#virttest.remote_commander.remote_runner.create_process_cmd "Permalink to this definition")  
Create child process without clean process data thanks that it is possible call function and classes from child process.

 `virttest.remote_commander.remote_runner.``daemonize`(*pipe\_root\_path='/tmp'*)[¶](#virttest.remote_commander.remote_runner.daemonize "Permalink to this definition")  
Init daemon.

Parameters:

**pipe\_root\_path** – path to directory for pipe.

Returns:

[True if child, stdin\_path, stdou\_path, stderr\_path]

 `virttest.remote_commander.remote_runner.``gen_tmp_dir`(*root\_path*)[¶](#virttest.remote_commander.remote_runner.gen_tmp_dir "Permalink to this definition")  
Try to create tmp dir with special name.

 `virttest.remote_commander.remote_runner.``remote_agent`(*in\_stream\_cls*, *out\_stream\_cls*)[¶](#virttest.remote_commander.remote_runner.remote_agent "Permalink to this definition")  
Connect file descriptors to right pipe and start slave command loop. When something happend it raise exception which could be caught by cmd master.

Params in\_stream\_cls:

 

Class encapsulated input stream.

Params out\_stream\_cls:

 

Class encapsulated output stream.

 `virttest.remote_commander.remote_runner.``sort_fds_event`(*fds*)[¶](#virttest.remote_commander.remote_runner.sort_fds_event "Permalink to this definition")  

Module contents[¶](#module-virttest.remote_commander "Permalink to this headline")
----------------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.remote\_commander package](#)
    -   [Submodules](#submodules)
    -   [virttest.remote\_commander.messenger module](#module-virttest.remote_commander.messenger)
    -   [virttest.remote\_commander.remote\_interface module](#module-virttest.remote_commander.remote_interface)
    -   [virttest.remote\_commander.remote\_master module](#module-virttest.remote_commander.remote_master)
    -   [virttest.remote\_commander.remote\_runner module](#module-virttest.remote_commander.remote_runner)
    -   [Module contents](#module-virttest.remote_commander)

#### Previous topic

[virttest.qemu\_devices package](virttest.qemu_devices.html "previous chapter")

#### Next topic

[virttest.staging package](virttest.staging.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.remote_commander.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.html "virttest.staging package") |
-   [previous](virttest.qemu_devices.html "virttest.qemu_devices package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
