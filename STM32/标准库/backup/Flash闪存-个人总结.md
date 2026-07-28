---
tags: [STM32, 标准库, 个人笔记]
status: active
---

Flash和看门狗一样，也是要去解锁的，输入特定的键值，先输入key1，再输key2。
 
当然开完锁后也要及时上锁，lock位置1即可再次锁上

volatile防止编译器优化，除去冗余代码 Io即宏定义了volatile，

读取可以直接读，写入需要进行解锁，如这里用指针读取地址，以及写入时对其的修改

**程序全擦除**
MER位置1  erase擦除
Start置1 触发条件
判断busy位是否为1

**页擦除的流程**
PER置1
start置1
然后还是判断busy是否为1
然后擦除页

**存储器编程或者说写入操作**
PG位为1
指定地址写入半字（16位）       
这里补充32位是中字   16位是半字     8位是字节
使用指针在指定地址写入（如图）
![](../Assets/Pasted%20image%2020251202193528.png)
还是判断busy是否为1


选项字节部分了解即可
其实和前面的程序类似，只是改成OPT而已

器件电子签名（了解即可，可用于加密）

在进行写或擦除操作时，不能进行读操作，因为会锁住总线，只有结束了才能正确地读


![](../Assets/Pasted%20image%2020251202195301.png)
0才是实施写保护，1是不实施


**代码部分**
Flash_Unlock   解锁部分
Flash_Lock   加锁部分
flash_erasepage  显然是页擦除
flash_eraseallpage   这个就是全擦除
选项字节的就中间有个option；
Flash_programword写入字   显然得写两次吧，前面已经有说了
halfword半字
最后是最常见的flash_Itconfig 中断使能
flash——getflagstatus获取标志位
Flash——clearflag清除标志位

---

> **相关笔记**：[[Flash闪存-课堂笔记]]