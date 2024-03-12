
本节课实验目的是绘制给定CPU的roofline模型，目前暂时只支持x86平台。原理上可以在测试kernel那里自由扩展到其它平台。

代码在[cpufp](https://github.com/pigirons/cpufp)基础上修改而来。

## 编译：
`./build.sh`

***

## 运行：
`./pe_bench --thread_pool=[xx-xx]`  

下述命令表示在CPU core0-core15供16核上进行测试。  
`./pe_bench --thread_pool=[0-15]`  

如果机器上分numa节点，则需要指定在某一个numa上测试以消除内存带宽的影响.如下所示：  
`numactl -m 0 ./pe_bench --thread_pool=[0-15]`

***
### 结果样例  
![image](https://github.com/PAA-NCIC/PE/assets/18586060/93ad983c-a35c-45fa-ac86-a9ff7c591c66)

## roofline绘制
参考 [likwid](https://github.com/RRZE-HPC/likwid/wiki/Tutorial%3A-Empirical-Roofline-Model)
