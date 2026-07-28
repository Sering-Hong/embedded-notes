---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 块设备
  - block_device
  - gendisk
status: 已完成
---

# Linux块设备驱动实验

## 实验目标

学习Linux **块设备驱动**开发，掌握块设备驱动框架。

> [!tip] 前置知识
> 本篇基于 [[67_Linux USB驱动实验]] 的内容，假设你已经掌握：
> - 字符设备驱动
> - 文件系统基础

---

## 一、块设备简介

### 1.1 块设备 vs 字符设备

| 特性 | 字符设备 | 块设备 |
|------|----------|--------|
| 访问方式 | 字节流 | 按块(512B/4KB) |
| 缓冲 | 无 | 有缓冲区 |
| 随机访问 | 不支持 | 支持 |
| 示例 | 串口、LED | 硬盘、SD卡 |

---

## 二、块设备驱动框架

### 2.1 核心结构体

```c
struct gendisk {
    int major;              // 主设备号
    int first_minor;        // 起始次设备号
    int minors;             // 次设备号数量
    char disk_name[32];     // 磁盘名称
    struct block_device_operations *fops;  // 操作函数集
    struct request_queue *queue;           // 请求队列
    /* ... */
};
```

### 2.2 注册流程

```c
static int __init xxx_init(void)
{
    /* 1. 分配gendisk */
    xxx_disk = alloc_disk(1);  // 1个分区

    /* 2. 设置gendisk */
    xxx_disk->major = BLOCK_MAJOR;
    xxx_disk->first_minor = 0;
    xxx_disk->fops = &xxx_fops;
    strcpy(xxx_disk->disk_name, "xxx");

    /* 3. 设置容量 */
    set_capacity(xxx_disk, xxx_size);  // 扇区数

    /* 4. 添加gendisk */
    add_disk(xxx_disk);

    return 0;
}
```

---

## 三、Ramdisk示例

### 3.1 内存磁盘驱动

```c
/* Ramdisk大小 */
#define RAMDISK_SIZE (2 * 1024 * 1024)  // 2MB

/* 块设备操作函数 */
static struct block_device_operations xxx_fops = {
    .owner = THIS_MODULE,
};

/* 请求处理函数 */
static void xxx_request(struct request_queue *q)
{
    struct request *req;

    while ((req = blk_fetch_request(q)) != NULL) {
        /* 处理读写请求 */
        if (rq_data_dir(req) == READ) {
            memcpy(req->buffer, ramdisk_buf + blk_rq_pos(req) * 512,
                   blk_rq_bytes(req));
        } else {
            memcpy(ramdisk_buf + blk_rq_pos(req) * 512,
                   req->buffer, blk_rq_bytes(req));
        }

        __blk_end_request_all(req, 0);
    }
}
```

---

## 四、测试块设备

```bash
# 查看块设备
lsblk

# 格式化
mkfs.ext4 /dev/ramdisk

# 挂载
mount /dev/ramdisk /mnt

# 测试读写
echo "hello" > /mnt/test.txt
cat /mnt/test.txt
```

---

## 相关笔记

- [[67_Linux USB驱动实验]] - USB驱动
- [[69_Linux_网络驱动实验]] - 网络驱动
