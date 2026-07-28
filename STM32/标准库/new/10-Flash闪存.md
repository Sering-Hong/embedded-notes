---
tags:
  - STM32
  - 标准库
  - Flash
  - 闪存
status: 已完成
---

# 10 - Flash闪存

## Flash简介

### 什么是Flash

STM32F1系列的FLASH包含程序存储器、系统存储器和选项字节三个部分，通过闪存存储器接口（外设）可以对程序存储器和选项字节进行擦除和编程。

### Flash的用途

1. **利用程序存储器的剩余空间**：保存掉电不丢失的用户数据
2. **通过在程序中编程（IAP）**：实现程序的自我更新

### 编程方式

- **在线编程（ICP）**：用于更新程序存储器的全部内容，通过JTAG、SWD协议或BootLoader下载程序
- **在程序中编程（IAP）**：可以使用微控制器支持的任一种通信接口下载程序

---

## 闪存模块组织

### 存储器结构

```
程序存储器：0x08000000 开始（用于存储程序代码）
系统存储器：0x1FFFF000 开始（BootLoader区域）
选项字节：0x1FFFF800 开始（配置读写保护等）
```

### 闪存存储器接口

闪存存储器接口寄存器是闪存的管理员，擦除和编程通过对这些寄存器操作来完成。而读取只需要使用指针直接读取即可。

---

## Flash基本结构

### 主要组件

```
CPU/DMA → 总线矩阵 → 闪存存储器接口 → 程序存储器
                                ↓
                            选项字节
```

### 操作流程

1. **读取**：使用指针直接读取指定地址
2. **写入**：通过闪存存储器接口进行擦除和编程

---

## Flash操作

### Flash解锁

**FPEC共有三个键值**（防止误操作）：
- RDPRT键：0x000000A5
- KEY1：0x45670123
- KEY2：0xCDEF89AB

**解锁流程**：
1. 复位后，FPEC被保护，不能写入FLASH_CR
2. 在FLASH_KEYR先写入KEY1，再写入KEY2，解锁
3. 错误的操作序列会在下次复位前锁死FPEC和FLASH_CR

**加锁流程**：
- 设置FLASH_CR中的LOCK位锁住FPEC和FLASH_CR

```c
// 解锁
void Flash_Unlock(void)
{
    FLASH->KEYR = 0x45670123;
    FLASH->KEYR = 0xCDEF89AB;
}

// 加锁
void Flash_Lock(void)
{
    FLASH->CR |= CR_LOCK_Set;
}
```

### 使用指针访问存储器

**读取指定地址**：
```c
uint16_t Data = *((__IO uint16_t*)(0x08000000));
```

**写入指定地址**：
```c
*((__IO uint16_t*)(0x08000000)) = 0x1234;
```

**说明**：
- `__IO` 是 `volatile` 的宏定义，防止编译器优化
- 读写Flash所需权限比较大
- 读写RAM比较容易，因为在程序运行过程中是可读可写的

### 程序存储器编程流程

```
解锁 → 擦除（全擦除或页擦除）→ 等待BSY位为0 → 写入数据 → 验证
```

### 全擦除流程

```c
void Flash_EraseAll(void)
{
    // 解锁
    Flash_Unlock();
    
    // 等待BSY位为0
    while(FLASH->SR & FLASH_FLAG_BSY);
    
    // 全擦除
    FLASH->CR |= CR_PER_Set;
    FLASH->AR = 0x08000000;
    FLASH->CR |= CR_STRT_Set;
    
    // 等待擦除完成
    while(FLASH->SR & FLASH_FLAG_BSY);
    
    // 清除标志位
    FLASH->CR &= CR_PER_Reset;
    
    // 加锁
    Flash_Lock();
}
```

### 页擦除流程

```c
void Flash_ErasePage(uint32_t Page_Address)
{
    // 解锁
    Flash_Unlock();
    
    // 等待BSY位为0
    while(FLASH->SR & FLASH_FLAG_BSY);
    
    // 页擦除
    FLASH->CR |= CR_PER_Set;
    FLASH->AR = Page_Address;
    FLASH->CR |= CR_STRT_Set;
    
    // 等待擦除完成
    while(FLASH->SR & FLASH_FLAG_BSY);
    
    // 清除标志位
    FLASH->CR &= CR_PER_Reset;
    
    // 加锁
    Flash_Lock();
}
```

### 写入操作

**注意事项**：
1. 写入操作只能以半字（16位）写入
2. 检测到擦除之后，才执行写入操作
3. 写入0即为擦除，写入1可能会产生错误

**写入流程**：
```c
void Flash_WriteHalfWord(uint32_t Address, uint16_t Data)
{
    // 解锁
    Flash_Unlock();
    
    // 等待BSY位为0
    while(FLASH->SR & FLASH_FLAG_BSY);
    
    // 编程
    FLASH->CR |= CR_PG_Set;
    *(__IO uint16_t*)Address = Data;
    
    // 等待写入完成
    while(FLASH->SR & FLASH_FLAG_BSY);
    
    // 清除标志位
    FLASH->CR &= CR_PG_Reset;
    
    // 加锁
    Flash_Lock();
}
```

### 写入32位数据

```c
void Flash_WriteWord(uint32_t Address, uint32_t Data)
{
    Flash_WriteHalfWord(Address, (uint16_t)Data);
    Flash_WriteHalfWord(Address + 2, (uint16_t)(Data >> 16));
}
```

---

## 选项字节

### 选项字节简介

选项字节用于配置Flash的读写保护、看门狗等参数。

**名称前边都带着一个n**：表示在写入X数据时，要同时在nX写入数据的反码，这是一种安全保障措施。

### 选项字节功能

- **RDP**：写入RDPRT键（0x000000A5）后解除读保护（默认可读）
- **USER**：配置硬件看门狗和进入停机/待机模式是否产生复位
- **Data0/1**：用户可自定义使用
- **WRP0/1/2/3**：配置写保护，每一个位对应保护4个存储页（中容量）

### 选项字节编程

1. 检查FLASH_SR的BSY位，确认没有其他正在进行的编程操作
2. 解锁FLASH_CR的OPTWRE位
3. 设置FLASH_CR的OPTPG位为1
4. 写入要编程的半字到指定的地址
5. 等待BSY位变为0
6. 读出写入的地址并验证数据

---

## 器件电子签名

### 什么是电子签名

电子签名存放在闪存存储器模块的系统存储区域（BootLoader区域），包含的芯片识别信息在出厂时编写，不可更改。

### 主要签名

**闪存容量寄存器**：
- 基地址：0x1FFFF7E0
- 大小：16位

**产品唯一身份标识寄存器**：
- 基地址：0x1FFFF7E8
- 大小：96位

### 读取电子签名

```c
uint16_t Flash_ReadCapacity(void)
{
    return *((__IO uint16_t*)(0x1FFFF7E0));
}

uint32_t Flash_ReadID(void)
{
    uint32_t id = 0;
    id |= *((__IO uint32_t*)(0x1FFFF7E8));
    id |= *((__IO uint32_t*)(0x1FFFF7EC)) << 8;
    return id;
}
```

---

## 注意事项

### Flash操作限制

1. **在编程过程中，任何读写内存的操作都会使CPU暂停**，直到此次闪存编程结束
2. **内存闪存弊端**：在忙的时候，代码会暂停执行
3. **影响**：如果中断频繁执行，在读写闪存时，中断就无法及时响应

### 使用建议

1. **避免在中断中进行Flash操作**
2. **大块数据写入时，分批次进行**
3. **写入前务必擦除**
4. **注意写保护配置**

---

## 案例实践

### 案例1：读写内部Flash

**功能**：向内部Flash写入数据并读取验证

**代码要点**：
```c
#define FLASH_SAVE_ADDR  0x0800F000  // 保存地址（最后一页）

void Flash_SaveData(uint16_t *data, uint16_t len)
{
    // 擦除页
    Flash_ErasePage(FLASH_SAVE_ADDR);
    
    // 写入数据
    for(int i = 0; i < len; i++)
    {
        Flash_WriteHalfWord(FLASH_SAVE_ADDR + i * 2, data[i]);
    }
}

void Flash_ReadData(uint16_t *data, uint16_t len)
{
    for(int i = 0; i < len; i++)
    {
        data[i] = *((__IO uint16_t*)(FLASH_SAVE_ADDR + i * 2));
    }
}
```

### 案例2：读取芯片ID

**功能**：读取芯片的唯一ID

**代码要点**：
```c
void ReadChipID(void)
{
    uint32_t id0 = *((__IO uint32_t*)(0x1FFFF7E8));
    uint32_t id1 = *((__IO uint32_t*)(0x1FFFF7EC));
    uint32_t id2 = *((__IO uint32_t*)(0x1FFFF7F0));
    
    // 显示到OLED
    OLED_ShowHexNum(1, 1, id0, 8);
    OLED_ShowHexNum(2, 1, id1, 8);
    OLED_ShowHexNum(3, 1, id2, 8);
}
```

---

## 相关笔记

- [[09-BKP备份与RTC实时时钟]]
- [[07-WDG看门狗]]
- [[01-中断与NVIC]]
