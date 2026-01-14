# DEEPX Docker 构建问题记录与解决方案

> **测试环境:** Rockchip RK3588, Ubuntu 20.04, 8GB RAM, aarch64  
> **测试日期:** 2026-01-14  
> **Docker 版本:** 24.x+  

本文档记录了在 ARM 平台构建 DEEPX Docker 镜像时遇到的关键问题、完整错误日志及解决方案。

---

## 快速修改参考

如果你急于解决问题，请直接参考以下修改：

### 必须修改的文件

#### 1. `docker/Dockerfile.dx-runtime`

**位置 1 - 第 17-19 行（防 OOM）：**
```dockerfile
ENV CMAKE_BUILD_PARALLEL_LEVEL=4  # 8GB RAM 用 2，12GB+ 用 4
ENV MAKEFLAGS="-j4"
```

**位置 2 - 第 128 行（Python 编译）：**
```dockerfile
make -j${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)} && \
```

**位置 3 - 第 212-216 行（修复 Ubuntu 18.04）：**
```dockerfile
RUN apt-get update && \
    apt-get --fix-broken install -y || true && \
    apt-get install -y vim && \  # 移除了 fim
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

#### 2. 宿主机配置

```bash
# 创建 8GB Swap
sudo fallocate -l 8G /swapfile && sudo chmod 600 /swapfile && \
sudo mkswap /swapfile && sudo swapon /swapfile && \
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 停止宿主机 dxrtd（如果已安装）
sudo systemctl stop dxrt.service
```

---

## 目录

- [问题 1: OOM 导致系统卡死](#问题-1-oom-导致系统卡死)
- [问题 2: Ubuntu 18.04 依赖问题](#问题-2-ubuntu-1804-依赖问题)
- [代码修改总览](#代码修改总览)

---

## 问题 1: OOM 导致系统卡死

### 问题描述
在 8GB RAM 的 ARM 开发板上构建 Docker 镜像时，系统完全卡死，需要强制重启。

### 错误日志

```
# 构建日志突然停止，系统无响应
[12/28] RUN set -x &&     . /venv-dxnn/bin/activate &&     echo "Build dx_rt..." &&     cd dx_rt &&     sudo ./build.sh --skip-tests --install
#0 245.6 + . /venv-dxnn/bin/activate
#0 245.7 ++ deactivate nondestructive
... (系统卡死，无后续日志)
```

### 根本原因

1. **并行编译消耗过多内存**: 默认使用 `make -j$(nproc)`，在 RK3588（8核）上会启动 8 个并行编译进程
2. **C++ 编译器内存消耗高**: 每个 `g++` 进程可能占用 1-2GB 内存
3. **无 swap 或 swap 不足**: 8GB RAM + 2GB Swap 不足以支撑 8 个并行编译

### 解决方案

#### Step 1: 创建足够的 Swap 空间（宿主机操作）

在宿主机上执行以下命令：

```bash
# 检查当前 swap
free -h

# 创建 8GB swap
sudo swapoff -a
sudo rm -f /swapfile
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 持久化配置
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 验证
free -h
# 输出示例：
#               total        used        free      shared  buff/cache   available
# Mem:           7.6Gi       2.1Gi       3.2Gi       100Mi       2.3Gi       5.2Gi
# Swap:          8.0Gi          0B       8.0Gi
```

#### Step 2: 限制编译并行度（Dockerfile 修改）

**文件路径:** `dx-all-suite/docker/Dockerfile.dx-runtime`

##### 修改 1: 添加全局环境变量（第 17-19 行）

```dockerfile
ARG DEBIAN_FRONTEND=noninteractive
ENV PATH="/usr/local/bin:${PATH}"

# ========== 添加以下内容 ==========
# Limit parallel compilation to avoid OOM on low-memory systems (e.g., 8GB ARM boards)
ENV CMAKE_BUILD_PARALLEL_LEVEL=4
ENV MAKEFLAGS="-j4"
# ==================================
```

**说明:**
- `CMAKE_BUILD_PARALLEL_LEVEL`: 控制 CMake 构建的并行数
- `MAKEFLAGS="-j4"`: 控制 Make 构建的并行数
- 8GB RAM 建议使用 `-j2` 或 `-j3`
- 12GB+ RAM 可以使用 `-j4`

##### 修改 2: Python 源码编译使用环境变量（约第 128 行）

找到 Python 源码编译的 `make` 命令：

```dockerfile
# 原代码：
make -j$(nproc) && \

# 修改为：
make -j${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)} && \
```

**完整上下文（第 124-132 行）：**

```dockerfile
wget --no-check-certificate https://www.python.org/ftp/python/${TARGET_INSTALL_PY_VERSION}/Python-${TARGET_INSTALL_PY_VERSION}.tgz && \
tar xzf Python-${TARGET_INSTALL_PY_VERSION}.tgz && \
cd Python-${TARGET_INSTALL_PY_VERSION} && \
./configure --enable-optimizations && \
make -j${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)} && \  # <-- 修改此行
make altinstall && \
cd .. && \
rm -rf Python-${TARGET_INSTALL_PY_VERSION}* && \
DX_PYTHON_EXEC="python${PY_MAJOR_MINOR}"; \
```

**说明:**
- `${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)}` 会优先使用环境变量，否则使用 `nproc`
- 确保 Python 编译也遵循统一的并行度限制

### 内存配置建议

| 系统内存 | Swap 大小 | 并行度 | 预计编译时间 |
|---------|----------|-------|------------|
| 4GB     | 8GB      | `-j1` | 4-6 小时    |
| 8GB     | 8GB      | `-j2` | 2-3 小时    |
| 12GB    | 4GB      | `-j4` | 1-1.5 小时  |
| 16GB+   | 4GB      | `-j6` | 30-60 分钟  |

### 验证修改

```bash
# 1. 确认 Dockerfile 修改
head -n 20 dx-all-suite/docker/Dockerfile.dx-runtime | grep -A 2 "CMAKE_BUILD_PARALLEL_LEVEL"
# 预期输出：
# ENV CMAKE_BUILD_PARALLEL_LEVEL=4
# ENV MAKEFLAGS="-j4"

# 2. 确认 Python 编译修改
sed -n '128p' dx-all-suite/docker/Dockerfile.dx-runtime
# 预期输出：
# make -j${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)} && \

# 3. 确认 Swap 配置
free -h
# 预期输出：Swap 8.0Gi

# 4. 清理并重新构建
sudo docker buildx prune -af
sudo ./docker_build.sh --target=dx-runtime --ubuntu_version=20.04 --no-cache

# 5. 在另一个终端监控内存（可选）
watch -n 1 free -h
```

---

## 问题 2: Ubuntu 18.04 依赖问题

### 问题描述
构建 Ubuntu 18.04 镜像时，安装 `fim` 包失败。

### 错误日志

```
=> ERROR [24/28] RUN apt-get update && apt-get install -y vim fim && apt-get clean && rm -rf /var/lib/apt/lists/*
------
 > [24/28] RUN apt-get update && apt-get install -y vim fim && apt-get clean && rm -rf /var/lib/apt/lists/*:
1.225 Hit:1 http://ports.ubuntu.com/ubuntu-ports bionic InRelease
1.425 Hit:2 http://ports.ubuntu.com/ubuntu-ports bionic-updates InRelease
1.479 Hit:3 http://ppa.launchpad.net/deadsnakes/ppa/ubuntu bionic InRelease
1.655 Hit:4 http://ports.ubuntu.com/ubuntu-ports bionic-backports InRelease
1.886 Hit:5 http://ports.ubuntu.com/ubuntu-ports bionic-security InRelease
2.607 Reading package lists...
3.888 Reading package lists...
5.049 Building dependency tree...
5.266 Reading state information...
5.304 vim is already the newest version (2:8.0.1453-1ubuntu1.13).
5.304 You might want to run 'apt --fix-broken install' to correct these.
5.304 The following packages have unmet dependencies:
5.443  fim : Depends: libaa1 (>= 1.4p5) but it is not going to be installed
5.443        Depends: libdjvulibre21 (>= 3.5.27.1) but it is not going to be installed
5.443        Depends: libsdl1.2debian (>= 1.2.11) but it is not going to be installed
5.445  libyuv0 : Depends: libgcc-s1 (>= 3.0) but it is not installable
5.467 E: Unmet dependencies. Try 'apt --fix-broken install' with no packages (or specify a solution).
------
failed to solve: process "/bin/sh -c apt-get update && apt-get install -y vim fim && apt-get clean && rm -rf /var/lib/apt/lists/*" did not complete successfully: exit code: 100
```

### 根本原因

1. `libyuv0` 包（在 dx_stream 构建时下载）依赖 `libgcc-s1`
2. `libgcc-s1` 是 Ubuntu 20.04+ 的包名，18.04 中叫 `libgcc1`
3. dpkg 强制安装导致系统处于 broken 状态
4. `fim` 包依赖复杂，在 broken 状态下无法安装

### 解决方案

**文件路径:** `dx-all-suite/docker/Dockerfile.dx-runtime`  
**修改位置:** 第 212-216 行（安装 vim 和辅助工具阶段）

#### 代码修改

```dockerfile
# ========== 修改前 ==========
RUN apt-get update && \
    apt-get install -y \
    vim fim && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# ========== 修改后 ==========
RUN apt-get update && \
    apt-get --fix-broken install -y || true && \
    apt-get install -y vim && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

#### 修改说明

| 修改项 | 原因 | 效果 |
|--------|------|------|
| 移除 `fim` | 终端图像查看器，非核心功能，依赖复杂 | 避免触发 `libaa1`、`libdjvulibre21` 等依赖问题 |
| 添加 `--fix-broken install` | 尝试修复之前步骤（libyuv0）留下的依赖问题 | 清理系统 broken 状态 |
| 添加 `\|\| true` | 即使 fix-broken 失败也继续 | 避免因修复失败导致整个构建终止 |
| 保留 `vim` | 基本编辑器，必需工具 | 容器内文件编辑需要 |

### 验证修改

```bash
# 1. 确认 Dockerfile 修改
sed -n '212,216p' dx-all-suite/docker/Dockerfile.dx-runtime
# 预期输出：
# RUN apt-get update && \
#     apt-get --fix-broken install -y || true && \
#     apt-get install -y vim && \
#     apt-get clean && \
#     rm -rf /var/lib/apt/lists/*

# 2. 清理缓存
sudo docker buildx prune -af

# 3. 构建 Ubuntu 18.04
sudo ./docker_build.sh --target=dx-runtime --ubuntu_version=18.04 --no-cache

# 4. 检查镜像
docker images | grep ubuntu-18.04
# 预期输出：
# dx-runtime   ubuntu-18.04   xxxxxxxxxxxx   X minutes ago   X.XGB

# 5. 验证容器可以正常启动
docker run --rm dx-runtime:ubuntu-18.04 vim --version
# 应该显示 vim 版本信息
```

---

## 代码修改总览

### 修改文件清单

```
dx-all-suite/
└── docker/
    └── Dockerfile.dx-runtime  ← 修改（3处）
```

---

### 详细修改列表

#### docker/Dockerfile.dx-runtime

| 修改位置 | 修改内容 | 解决问题 |
|---------|---------|---------|
| **第 17-19 行** | 添加 `CMAKE_BUILD_PARALLEL_LEVEL=4` 和 `MAKEFLAGS="-j4"` | 问题 1: OOM |
| **第 128 行** | `make -j$(nproc)` → `make -j${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)}` | 问题 1: OOM |
| **第 212-216 行** | 移除 `fim`，添加 `--fix-broken install` | 问题 2: Ubuntu 18.04 依赖 |

**完整修改后的关键部分：**

```dockerfile
# 第 14-19 行
ARG DEBIAN_FRONTEND=noninteractive
ENV PATH="/usr/local/bin:${PATH}"

# Limit parallel compilation to avoid OOM on low-memory systems (e.g., 8GB ARM boards)
ENV CMAKE_BUILD_PARALLEL_LEVEL=4
ENV MAKEFLAGS="-j4"

# 第 128 行（Python 编译）
make -j${CMAKE_BUILD_PARALLEL_LEVEL:-$(nproc)} && \

# 第 212-216 行（工具安装）
RUN apt-get update && \
    apt-get --fix-broken install -y || true && \
    apt-get install -y vim && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

---

### 修改文件快速定位

```bash
# 查看 Dockerfile 修改
cd ~/dx-all-suite
git diff docker/Dockerfile.dx-runtime

# 或直接查看关键行
sed -n '17,19p' docker/Dockerfile.dx-runtime
sed -n '128,128p' docker/Dockerfile.dx-runtime
sed -n '212,216p' docker/Dockerfile.dx-runtime
```

---

### 构建参数调整建议

根据你的硬件配置，修改 `Dockerfile.dx-runtime` 第 18-19 行：

| 内存配置 | 推荐设置 | 修改值 |
|---------|---------|--------|
| 8GB RAM + 8GB Swap | 保守 | `CMAKE_BUILD_PARALLEL_LEVEL=2` `MAKEFLAGS="-j2"` |
| 8GB RAM + 8GB Swap | 当前配置 | `CMAKE_BUILD_PARALLEL_LEVEL=4` `MAKEFLAGS="-j4"` |
| 12GB RAM | 推荐 | `CMAKE_BUILD_PARALLEL_LEVEL=4` `MAKEFLAGS="-j4"` |
| 16GB+ RAM | 高性能 | `CMAKE_BUILD_PARALLEL_LEVEL=6` `MAKEFLAGS="-j6"` |

---

## 构建前检查清单

在执行构建前，请确认以下修改已完成：

```bash
# ===== 检查清单 =====

# ✅ 1. 检查 Dockerfile 环境变量（第 18-19 行）
grep -A 1 "CMAKE_BUILD_PARALLEL_LEVEL" ~/dx-all-suite/docker/Dockerfile.dx-runtime
# 预期输出：ENV CMAKE_BUILD_PARALLEL_LEVEL=4

# ✅ 2. 检查 Python 编译行（第 128 行）
sed -n '128p' ~/dx-all-suite/docker/Dockerfile.dx-runtime | grep "CMAKE_BUILD_PARALLEL_LEVEL"
# 预期输出：包含 ${CMAKE_BUILD_PARALLEL_LEVEL}

# ✅ 3. 检查 vim 安装行（第 214 行）
sed -n '214p' ~/dx-all-suite/docker/Dockerfile.dx-runtime
# 预期输出：apt-get install -y vim（不含 fim）

# ✅ 4. 检查 Swap 空间
free -h | grep Swap
# 预期输出：Swap: 8.0Gi (或更大)

# ✅ 5. 检查 dxrtd 服务（如果宿主机已安装）
systemctl is-active dxrt.service 2>/dev/null || echo "未安装"
# 预期输出：inactive 或 未安装

# ===== 开始构建 =====
```

---

## 构建命令模板

```bash
# 1. 准备环境
cd ~/dx-all-suite

# 2. 确认 Swap（首次需创建）
free -h
# 如果 Swap < 8GB，执行：
# sudo fallocate -l 8G /swapfile && sudo chmod 600 /swapfile && \
# sudo mkswap /swapfile && sudo swapon /swapfile && \
# echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 3. 停止宿主机 dxrtd（如果已安装）
sudo systemctl stop dxrt.service 2>/dev/null || true

# 4. 清理缓存（推荐）
sudo docker buildx prune -af

# 5. 构建
sudo ./docker_build.sh --target=dx-runtime --ubuntu_version=20.04 --no-cache

# 6. 验证镜像
docker images | grep dx-runtime
# 预期输出：dx-runtime:ubuntu-20.04

# 7. 测试镜像
docker run --rm dx-runtime:ubuntu-20.04 python3 --version
docker run --rm dx-runtime:ubuntu-20.04 dxrt-cli --version

# 8. 启动容器
./docker_run.sh --target=dx-runtime --ubuntu_version=20.04

# 9. 验证容器
docker ps | grep dx-runtime
docker exec -i dx-runtime-ubuntu-20.04 bash -c 'dxrt-cli -s'
```

---

## 快速诊断命令

### 检查系统资源

```bash
# 内存和 swap
free -h

# 磁盘空间
df -h

# CPU 核心数
nproc

# 系统版本
lsb_release -a
uname -m
```

### 检查 Docker 状态

```bash
# Docker 版本
docker version

# 磁盘使用
docker system df

# 运行的容器
docker ps -a

# dxrtd 进程（如果宿主机已安装）
ps aux | grep dxrtd | grep -v grep
systemctl is-active dxrt.service 2>/dev/null || echo "未安装"
```

### 清理 Docker 环境

```bash
# 停止所有容器
docker stop $(docker ps -aq) 2>/dev/null || true

# 删除所有容器
docker rm $(docker ps -aq) 2>/dev/null || true

# 清理构建缓存
sudo docker buildx prune -af

# 清理系统（谨慎！会删除所有未使用的镜像）
sudo docker system prune -af
```

---

## 总结

### 关键配置要求

- [x] 内存 ≥ 8GB（推荐 12GB+）
- [x] Swap ≥ 8GB（8GB RAM 系统）
- [x] 磁盘空间 ≥ 20GB
- [x] Dockerfile 中设置 `CMAKE_BUILD_PARALLEL_LEVEL`
- [x] Python 编译使用环境变量限制并行度
- [x] Ubuntu 18.04 移除 `fim` 包

### 推荐系统配置

| 组件 | 推荐值 | 最低值 |
|------|--------|--------|
| CPU 核心 | 8 核 | 4 核 |
| 内存 | 16GB | 8GB |
| Swap | 8GB | 4GB |
| 存储 | 50GB | 20GB |
| 编译并行度 | `-j4` | `-j2` |

### 支持的 Ubuntu 版本

| 版本 | 状态 | 备注 |
|------|------|------|
| 18.04 | ⚠️ EOL | 需要额外修复 fim 依赖问题 |
| 20.04 | ✅ 推荐 | 稳定，完全支持 |
| 22.04 | ✅ 推荐 | 最新 LTS，完全支持 |
| 24.04 | ✅ 支持 | 最新版本，完全支持 |

---

> **文档版本:** v2.0  
> **维护者:** DEEPX FAE Team  
> **最后更新:** 2026-01-14  
> **变更记录:** 
> - v2.0: 移除 GPG Key 相关内容，简化为核心构建问题
> - v1.1: 添加详细的代码修改位置和行号标注
> - v1.0: 初始版本
