# lec08实验操作说明
## 基础知识
- CSR格式 [CSR format](http://netlib.org/linalg/html_templates/node91.html) 
- 稀疏矩阵库 [SuiteSparse Matrix Collection](https://sparse.tamu.edu/)
## 样例数据
- data目录下
## 编译
假设你的PE文件夹目录在 ~/PE

`cd ~/PE/src/code/lec08-spMV`

`make`

## 运行
非对称矩阵
`./pe data/mtxfile`

对称矩阵
`./pe data/mtxfile symmetric`