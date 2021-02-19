https://adbshell.com/commands/adb-shell-screencap
____
~$ adb connect <ipaddress>

~$ adb shell

~$ adb push test.lic ~
adb: error: failed to copy 'test.lic' to '/home/pa': remote Permission denied
test.lic: 0 files pushed. 0.0 MB/s (1465 bytes in 0.055s)
$ adb push test.lic /home/root
adb: error: failed to copy 'test.lic' to '/home/root/test.lic': remote Permission denied
test.lic: 0 files pushed. 0.0 MB/s (1465 bytes in 0.041s)
$ adb push test.lic /tmp
test.lic: 1 file pushed. 1.1 MB/s (1465 bytes in 0.001s)
$ adb pull /var/tmp/
/var/tmp/test1.log                  /var/tmp/test2.log                   
$ adb pull /var/tmp/test1.log
/var/tmp/test1.log: 1 file pulled. 8.4 MB/s (990644 bytes in 0.112s)
~/work/logs$ adb pull /var/tmp/* .
adb: error: remote object '/var/tmp/*' does not exist
~/work/logs$ adb pull /var/tmp/*.log .
adb: error: remote object '/var/tmp/*.log' does not exist
~/work/logs$ adb pull /var/tmp/ .
/var/tmp/: 18 files pulled. 5.9 MB/s (6392488 bytes in 1.028s)
____