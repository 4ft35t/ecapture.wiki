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
1. find your libssl.so.1.1 path with `ldd $(which ssh) | fgrep ssl`
2. replace `/lib/x86_64-linux-gnu/libssl.so.1.1` in `user/probe_ssldump.go` with your libssl.so.1.1 path