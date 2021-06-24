0. file or directory without wsl metadata
```
lxssattr temp

[ERROR] LXATTRB or $LXUID + $LXGID + $LXMOD not found.
```

1. normal file
```
lxssattr usr\bin\bash

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      100755 (octal)
Ownership:                 Uid: (0 / ), Gid: (0 / )
Access:                    (0755) -rwxr-xr-x
Last status change:        2021-05-13 19:34:15.213409900 +0800
Last file access:          2021-05-13 19:34:15.000000000 +0800
Last file modification:    2021-05-09 17:53:35.000000000 +0800
```

2. directory
```
lxssattr home\user1

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      40755 (octal)
Ownership:                 Uid: (1000 / ), Gid: (1000 / )
Access:                    (0755) drwxr-xr-x
Last status change:        2021-06-24 21:26:16.032890100 +0800
Last file access:          2021-06-24 21:24:56.344178000 +0800
Last file modification:    2021-06-24 21:26:16.032890100 +0800
```

3. symlink
```
ln -s lnx x

lxssattr home\user1\lnx

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      120777 (octal)
Ownership:                 Uid: (1000 / ), Gid: (1000 / )
Access:                    (0777) lrwxrwxrwx
Last status change:        2021-06-24 21:19:44.727555100 +0800
Last file access:          2021-06-24 21:19:44.727555100 +0800
Last file modification:    2021-06-24 21:19:44.727555100 +0800
Symlink:                   -> x
```

4. character device
```
sudo mknod devc c  13 14

lxssattr home\user1\devc

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      20644 (octal)
Ownership:                 Uid: (0 / ), Gid: (0 / )
Access:                    (0644) crw-r--r--
Device type:               0xd, 0xe
Last status change:        2021-06-24 21:24:24.754282600 +0800
Last file access:          2021-06-24 21:24:24.754282600 +0800
Last file modification:    2021-06-24 21:24:24.754282600 +0800
```

5. block device
```
sudo mknod devb b 37 13

lxssattr home\user1\devb

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      60644 (octal)
Ownership:                 Uid: (0 / ), Gid: (0 / )
Access:                    (0644) brw-r--r--
Device type:               0x25, 0xd
Last status change:        2021-06-24 21:24:30.867989300 +0800
Last file access:          2021-06-24 21:24:30.867989300 +0800
Last file modification:    2021-06-24 21:24:30.867989300 +0800
```

6. fifo
```
mknod devp p
mkfifo devp

lxssattr home\user1\devp

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      10644 (octal)
Ownership:                 Uid: (1000 / ), Gid: (1000 / )
Access:                    (0644) prw-r--r--
Last status change:        2021-06-24 21:24:38.030654800 +0800
Last file access:          2021-06-24 21:24:38.030654800 +0800
Last file modification:    2021-06-24 21:24:38.030654800 +0800
```

7. af_unix socket https://devblogs.microsoft.com/commandline/windowswsl-interop-with-af_unix/
```
lxssattr home\user1\af_unix_wsl\server.sock

LxFS LXATTRB:
Flags:                     0
Version:                   1
Mode:                      140755 (octal)
Ownership:                 Uid: (1000 / ), Gid: (1000 / )
Access:                    (0755) srwxr-xr-x
Last status change:        2021-06-24 21:26:16.032890100 +0800
Last file access:          2021-06-24 21:26:16.032890100 +0800
Last file modification:    2021-06-24 21:26:16.032890100 +0800
```