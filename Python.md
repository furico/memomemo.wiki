## ソースコードからビルドする（Ubuntu）

```sh
$ wget https://www.python.org/ftp/python/2.7.10/Python-2.7.10.tgz
$ tar xvzf Python-2.7.10.tgz
$ cd Python-2.7.10
$ LDFLAGS="-L/usr/lib/x86_64-linux-gnu" ./configure --prefix=/opt/python2.7.10
$ make
$ sudo make install
```
