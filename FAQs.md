### open /lib/x86_64-linux-gnu/libssl.so.1.1: no such file or directory
```bash
2022/03/16 14:56:22 couldn't start bootstrap manager: error:4 errors occurred:
	* error:error:open file '/lib/x86_64-linux-gnu/libssl.so.1.1': open /lib/x86_64-linux-gnu/libssl.so.1.1: no such file or directory , couldn't enable uprobe probe_entry_SSL_write, {UID:, EbpfFuncName:probe_entry_SSL_write}
	* error:error:open file '/lib/x86_64-linux-gnu/libssl.so.1.1': open /lib/x86_64-linux-gnu/libssl.so.1.1: no such file or directory , couldn't enable uprobe probe_ret_SSL_write, {UID:, EbpfFuncName:probe_ret_SSL_write}
	* error:error:open file '/lib/x86_64-linux-gnu/libssl.so.1.1': open /lib/x86_64-linux-gnu/libssl.so.1.1: no such file or directory , couldn't enable uprobe probe_entry_SSL_read, {UID:, EbpfFuncName:probe_entry_SSL_read}
	* error:error:open file '/lib/x86_64-linux-gnu/libssl.so.1.1': open /lib/x86_64-linux-gnu/libssl.so.1.1: no such file or directory , couldn't enable uprobe probe_ret_SSL_read, {UID:, EbpfFuncName:probe_ret_SSL_read}

, probes activation validation failed
```
__Workaround__
1. find libssl.so.1.1 path with `ldd $(which ssh) | fgrep ssl`
2. replace `/lib/x86_64-linux-gnu/libssl.so.1.1` in `user/probe_ssldump.go` with libssl.so.1.1 path


### cannot resolve /bin/bash library call 'readline', consider providing the offset via options: not supported
Linux distribution has different offset for bash.

__Workaround__

`rm user/probe_bash.go` to disable bash moudle.