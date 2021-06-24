0. file or directory without wsl metadata
```
lxssattr temp

[ERROR] LXATTRB or $LXUID + $LXGID + $LXMOD not found.
```

1. normal file
```
lxssattr usr\bin\bash
$LXUID:                    Uid: (0 / )
$LXGID:                    Gid: (0 / )
$LXMOD:                    Mode: 100755 (octal) Access: (0755) -rwxr-xr-x
```

2. directory
```
lxssattr home\user1
$LXUID:                    Uid: (1000 / )
$LXGID:                    Gid: (1000 / )
$LXMOD:                    Mode: 40700 (octal) Access: (0700) drwx------
```

3. symlink
```
ln -s lnx x

lxssattr home\user1\lnx

WslFS reparse point:       SYMLINK
$LXGID:                    Gid: (1000 / )
$LXUID:                    Uid: (0 / )
$LXMOD:                    Mode: 120777 (octal) Access: (0777) lrwxrwxrwx
Symlink:                   -> x

fsutil reparsePoint query:
重分析标记值 : 0xa000001d
标记值: Microsoft
标记值: Name Surrogate
重新分析数据长度: 0x5
重分析数据:
0000:  02 00 00 00 78                                    ....x
```

4. character device
```
sudo mknod devc c  13 14

lxssattr home\user1\devc

WslFS reparse point:       CHR
$LXUID:                    Uid: (0 / )
$LXGID:                    Gid: (0 / )
$LXMOD:                    Mode: 20644 (octal) Access: (0644) crw-r--r--
$LXDEV:                    Device type: 0xd, 0xe

fsutil reparsePoint query:
重分析标记值 : 0x80000025
标记值: Microsoft
重新分析数据长度: 0x0
```

5. block device
```
sudo mknod devb b 37 13

lxssattr home\user1\devb

lxssattr:
WslFS reparse point:       BLK
$LXUID:                    Uid: (0 / )
$LXGID:                    Gid: (0 / )
$LXMOD:                    Mode: 60644 (octal) Access: (0644) brw-r--r--
$LXDEV:                    Device type: 0x25, 0xd

fsutil reparsePoint query:
重分析标记值 : 0x80000026
标记值: Microsoft
重新分析数据长度: 0x0
```

6. fifo
```
mknod devp p
mkfifo devp

lxssattr home\user1\devp

lxssattr:
WslFS reparse point:       FIFO
$LXUID:                    Uid: (1000 / )
$LXGID:                    Gid: (1000 / )
$LXMOD:                    Mode: 10644 (octal) Access: (0644) prw-r--r--

fsutil reparsePoint query:
重分析标记值 : 0x80000024
标记值: Microsoft
重新分析数据长度: 0x0
```

7. af_unix socket https://devblogs.microsoft.com/commandline/windowswsl-interop-with-af_unix/
```
lxssattr home\user1\af_unix_wsl\server.sock

WslFS reparse point:       AF_UNIX
$LXUID:                    Uid: (1000 / )
$LXGID:                    Gid: (1000 / )
$LXMOD:                    Mode: 140755 (octal) Access: (0755) srwxr-xr-x

fsutil reparsePoint query:
重分析标记值 : 0x80000023
标记值: Microsoft
重新分析数据长度: 0x0
```