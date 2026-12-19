---
title: "CentOS-7 编译过程中的问题，排查方法"
date: 2026-10-25 15:23:17 +0800
categories: ["misc"]
math: true
published: true
media_subpath: /assets/img/posts/misc
---

在修复问题后，我把修复过程丢给 AI，让他帮助我总结了一下在编译 git-2.56 的过程中存在的问题与解决方法。其中，readelf 与 patchelf 起到了用户态下更换 glibc 的重要作用。编译过程中的 include 顺序也非常重要。

## 〇、系统概览

```shell
$ cat /etc/os-release
NAME="CentOS Linux"
VERSION="7 (Core)"
ID="centos"
ID_LIKE="rhel fedora"
VERSION_ID="7"
PRETTY_NAME="CentOS Linux 7 (Core)"
ANSI_COLOR="0;31"
CPE_NAME="cpe:/o:centos:centos:7"
HOME_URL="https://www.centos.org/"
BUG_REPORT_URL="https://bugs.centos.org/"

CENTOS_MANTISBT_PROJECT="CentOS-7"
CENTOS_MANTISBT_PROJECT_VERSION="7"
REDHAT_SUPPORT_PRODUCT="centos"
REDHAT_SUPPORT_PRODUCT_VERSION="7"

$ strings /usr/lib/libc.so.6 | grep -E "^GLIBC"
...
GLIBC_2.17
...
```

很古老了。

## 一、问题分类与症状对照

整个排查过程遇到的错误，本质上可以归为 **5 类**，每类都有典型报错和独立修复手段。

| 类别 | 典型症状 | 根因 |
| :--- | :--- | :--- |
| **A. 头文件版本缺失** | `fatal error: sys/random.h: No such file or directory` | 系统 glibc 太旧（2.17），缺少新头文件 |
| **B. 启动文件/符号不匹配** | `undefined reference to __libc_csu_init / __libc_csu_fini` | 链接器用了系统 `crt1.o`，与新 glibc 符号不兼容 |
| **C. 头文件被“抢占”** | `invalid use of undefined type 'struct ustar_header'` | 自定义 `-I` 路径排在 Git 源码目录 `-I.` 之前，`tar.h` 命中错误版本 |
| **D. 外部库版本过低** | `implicit declaration of ASN1_STRING_get0_data`、`CURLOPT_* undeclared` | 系统 OpenSSL 1.0.2 / libcurl 版本不满足要求 |
| **E. 运行时找不到库/loader** | `libssl.so.3: cannot open shared object file`、`GLIBC_2.35 not found` | RPATH 缺目录，或 INTERP 指向系统旧 loader |

---

## 二、每类的诊断与修复

### A. 头文件版本缺失

**诊断**

```csh
ls ${GLIBC_ROOT}/include/sys/random.h   # 确认新 glibc 里有
gcc -E -v -x c /dev/null 2>&1 | grep -A20 'search starts here'  # 看实际搜索顺序
```

**修复**：`CPPFLAGS` 加 `-I${GLIBC_ROOT}/include`，并重新 `./configure`。若不想动 glibc，也可用 `make CSPRNG_METHOD=urandom` 绕过对该头文件的依赖。

---

### B. 启动文件/符号不匹配

**诊断**

```csh
gcc -print-file-name=crt1.o          # 看 gcc 默认用的是哪个
readelf -d conftest | grep -E 'NEEDED|RPATH'
```

**修复**：`LDFLAGS` 加 `-B${GLIBC_ROOT}/lib/`，让 gcc 优先在新 glibc 目录找 `crt1.o / crti.o / crtn.o`。这是最关键的一行，缺了它后面所有 `-L/-rpath` 都白搭。

---

### C. 头文件被“抢占”

**诊断**

```csh
echo '#include "tar.h"' | gcc ${CPPFLAGS} -H -E - 2>&1 | grep tar.h
# 输出 . 开头的路径 → 命中 Git 自带；输出 .../glibc-2.44/include/... → 命错
```

**修复**：`CPPFLAGS` 开头加 `-iquote .`（只影响 `#include "..."`），或直接 `-I.`。同时 `make clean` 清除已用错头文件编译的 `.o`。

---

### D. 外部库版本过低

**诊断**

```csh
openssl version -a                    # 看系统版本
curl-config --version
ldconfig -p | grep -E 'libssl|libcurl'
```

**修复**：从源码编译新版 OpenSSL 和 curl 到用户态目录，然后：
- `PATH` 最前面放 `${CURL_ROOT}/bin`，让 `curl-config` 命中新版
- `PKG_CONFIG_PATH` 加 `${OPENSSL_ROOT}/lib64/pkgconfig`
- `CPPFLAGS` / `LDFLAGS` 加对应 `-I` / `-L`
- 构建 OpenSSL 时注意它是 `lib64` 布局
- 若暂时不想升级，可 `make NO_CURL=1 NO_OPENSSL=YesPlease NO_IMAP=1` 精简构建

---

### E. 运行时找不到库/loader

**诊断（关键：不要用 ldd）**

```csh
readelf -l <bin> | grep 'Requesting program interpreter'   # INTERP 对不对
readelf -d <bin> | grep -E 'RPATH|RUNPATH'                 # rpath 全不全
readelf -d <bin> | grep NEEDED                             # 需要哪些 .so
${GLIBC_ROOT}/lib/ld-linux-x86-64.so.2 --list <bin>        # 用对的 loader 列依赖
```

**修复**

```csh
patchelf --set-interpreter ${GLIBC_ROOT}/lib/ld-linux-x86-64.so.2 \
         --set-rpath "<自定义目录>:${GLIBC_ROOT}/lib:/usr/lib64:/lib64" \
         <bin>
```
- `--set-interpreter`：改 loader，解决 `GLIBC_2.xx not found`
- `--set-rpath`：**覆盖**搜索路径，必须把自定义目录和系统目录一起写全
- 临时替代：`LD_LIBRARY_PATH` 最前面加缺失目录

---

## 三、通用排查流程（建议按顺序）

```
1. 看报错归属哪一类（对照上表）
2. 先确认环境变量在当前 shell 生效：
      echo $CPPFLAGS; echo $LDFLAGS; echo $PKG_CONFIG_PATH
      which gcc; which make; which curl-config; pkg-config --modversion openssl
3. 头文件问题 → gcc -H / -E -v 查搜索顺序
   链接问题   → gcc -print-file-name=crt1.o 查启动文件
   运行问题   → readelf -l / -d，禁用 ldd
4. 改环境变量后必须：make clean && rm -f config.mak.autogen && ./configure
   （增量编译会保留用错头文件/库的 .o，必须清干净）
5. 每修好一层依赖，验证一层：
      openssl version -a → curl --version → git --version
   逐层通过再往上走，避免问题叠加
```

---

## 四、几条贯穿全程的原则

1. **`-B` 比 `-L` 更底层**：`-L` 只管库，`-B` 管启动文件。自定义 glibc 必须两者都有。
2. **`--sysroot` 慎用**：glibc 安装时 `--prefix` 用绝对路径，`libc.so` 里写的是绝对路径，`--sysroot` 会二次拼接导致路径套娃。用 `-B + -L + --dynamic-linker` 更稳。
3. **`-iquote .` 优于 `-I.`**：只影响双引号 include，不会干扰 `<...>` 系统头文件。
4. **`ldd` 对自定义 loader 的程序不可信**：它是用系统 loader 模拟的，必然报 `GLIBC_2.xx not found`。用 `readelf` 或 `${GLIBC_ROOT}/lib/ld-linux-x86-64.so.2 --list`。
5. **`--set-rpath` 是覆盖不是追加**：系统路径 `/usr/lib64:/lib64` 必须手写回去。
6. **逐层验证**：glibc → OpenSSL → curl → Git，每层用 `readelf` 确认 INTERP/RPATH 正确后再进入下一层，比一次性全部编译完再排查高效得多。
7. **构建系统对 `-Wl` 参数的保留度不同**：OpenSSL 的 `./config` 容易丢 `--dynamic-linker`/`-rpath`，autoconf 系的 curl/Git 保留得好。编译完都要 `readelf` 复查一次。
