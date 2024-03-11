# lec06 课件实验说明
## 编译
 假设位于目录 PE下，

 `cd ./src/code/lec06-peak-cpu`

 `make`

 可以看到输出

`g++ -O3 -march=native -D __AVX512F__ -g  example1.cpp -o example1`

`g++ -O3 -march=native -D __AVX512F__ -g  example1-unroll.cpp -o example1-unroll`

`g++ -O3 -march=native -D __AVX512F__ -g  example2.cpp -o example2`

`g++ -O3 -march=native -D __AVX512F__ -g  example3.cpp -o example3`

`g++ -O3 -march=native -D __AVX512F__ -g  example4.cpp -o example4`

`g++ -O3 -march=native -D __AVX512F__ -g  example5.cpp -o example5`

`g++ -O3 -march=native -D __AVX512F__ -g  example6.cpp -o example6`  
注意CPU需要支持AVX512指令

***

## 执行
由于使用了perf，执行时需要sudo权限才能够读取硬件计数器。注意同一CPU上每次运行结果会有些微区别，  
在不同的CPU上区别较大。  
### 实验一
`sudo .\example1`  
输出如下: 
![image](https://github.com/PAA-NCIC/PE/assets/18586060/522a97ef-978f-4e63-a98d-c1d4fe482d7e)

### 实验二
`sudo .\example2`  
![image](https://github.com/PAA-NCIC/PE/assets/18586060/6c50f0e5-0dc5-416d-86a2-6224dd964c13)

### 实验三
`sudo .\example3`  
![image](https://github.com/PAA-NCIC/PE/assets/18586060/5c84ce0e-c6eb-4026-8e80-4254da526db7)

### 实验四
`sudo .\example4`   
![image](https://github.com/PAA-NCIC/PE/assets/18586060/89bda53a-e800-4cfe-ae0e-1739e8441398)

### 实验五
`sudo .\example5`   
![image](https://github.com/PAA-NCIC/PE/assets/18586060/57483f66-9d90-4aa2-8650-d62596ab373b)

### 实验六  
`sudo .\example6`  
![image](https://github.com/PAA-NCIC/PE/assets/18586060/0a126ae4-33ce-4c4a-a56a-4eeef2015f88)
