没有特殊的编译环境需求，正常的环境应该都能编译。

一般来说，将整个项目下载到一个文件夹下，编译 `solve.cpp` 即可。

推荐的编译选项如下

```bash
g++ solve.cpp -o solve -std=c++17 -O3 -ffast-math
```