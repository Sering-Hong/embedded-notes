---
tags:
  - Linux
  - ARM
  - 驱动开发
  - Regmap
  - I2C
  - SPI
  - 寄存器映射
status: 已完成
---

# Regmap API实验

## 实验目标

学习Linux **Regmap API**，掌握统一的寄存器访问接口，简化I2C/SPI驱动开发。

> [!tip] 前置知识
> 本篇基于 [[73_Linux PWM驱动实验]] 的内容，假设你已经掌握：
> - I2C驱动
> - SPI驱动
> - 寄存器操作

---

## 一、Regmap简介

### 1.1 什么是Regmap？

Regmap是Linux内核提供的**统一寄存器访问框架**，它抽象了I2C/SPI/MMIO等不同总线的读写操作。

| 特性 | 说明 |
|------|------|
| 统一接口 | 同一API访问I2C/SPI |
| 缓存机制 | 减少总线访问次数 |
| 调试支持 | 自动生成debugfs |
| 字节序处理 | 自动处理大小端 |

### 1.2 对比传统方式

```c
/* 传统I2C读写 */
i2c_smbus_read_byte_data(client, reg);
i2c_smbus_write_byte_data(client, reg, val);

/* 传统SPI读写 */
spi_write_then_read(spi, &reg, 1, &val, 1);

/* Regmap统一接口 */
regmap_read(map, reg, &val);
regmap_write(map, reg, val);
```

---

## 二、Regmap初始化

### 2.1 I2C Regmap

```c
static const struct regmap_config xxx_regmap_config = {
    .reg_bits = 8,      // 寄存器地址位数
    .val_bits = 8,      // 数据位数
    .max_register = 0xFF,
};

static int xxx_probe(struct i2c_client *client)
{
    struct regmap *map;

    /* 创建Regmap */
    map = devm_regmap_init_i2c(client, &xxx_regmap_config);

    /* 使用Regmap读写 */
    regmap_read(map, 0x00, &val);
    regmap_write(map, 0x00, 0x12);

    return 0;
}
```

### 2.2 SPI Regmap

```c
static int xxx_probe(struct spi_device *spi)
{
    struct regmap *map;

    /* 创建Regmap */
    map = devm_regmap_init_spi(spi, &xxx_regmap_config);

    return 0;
}
```

---

## 三、Regmap API

### 3.1 基本读写

```c
/* 单寄存器读 */
int regmap_read(struct regmap *map, unsigned int reg, unsigned int *val);

/* 单寄存器写 */
int regmap_write(struct regmap *map, unsigned int reg, unsigned int val);

/* 读取多字节 */
int regmap_bulk_read(struct regmap *map, unsigned int reg,
                     void *val, int val_count);

/* 写入多字节 */
int regmap_bulk_write(struct regmap *map, unsigned int reg,
                      const void *val, int val_count);
```

### 3.2 位操作

```c
/* 设置指定位 */
int regmap_update_bits(struct regmap *map, unsigned int reg,
                       unsigned int mask, unsigned int val);
```

---

## 四、调试支持

### 4.1 debugfs

```bash
# 查看Regmap缓存
cat /sys/kernel/debug/regmap/0-001c/registers

# 查看Regmap配置
cat /sys/kernel/debug/regmap/0-001c/range
```

---

## 相关笔记

- [[73_Linux PWM驱动实验]] - PWM驱动
- [[61_Linux I2C驱动实验]] - I2C驱动
- [[62_Linux SPI驱动实验]] - SPI驱动
- [[75_Linux IIO驱动实验]] - IIO驱动
