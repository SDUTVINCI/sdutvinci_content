---
vinciId: 6605e10a-d824-52a2-be6a-a848864e992b
title: docker容器里的程序的图形界面弹不出来
description: （等你成功创建容器后，再回来搞这个操作）
authors:
  - dongjiahui
publishedAt: 2024-10-03T00:00:00.000Z
updatedAt: 2026-08-12T11:38:55.710Z
---

（等你成功创建容器后，再回来搞这个操作）

在宿主机的图形桌面登录后，运行以下命令，允许本地 root 用户访问当前的 X11 或 XWayland 显示服务。

```bash
xhost +SI:localuser:root
```

如需在每次登录桌面时自动授权，请将以下脚本保存为 `docker_x11.bash`，并按[自启应用与脚本](/wiki/2024-03-30-linux-jiao-cheng/0600-qi-ta-ke-xuan-pei-zhi#自启应用与脚本)添加登录脚本。脚本会检查 `xhost` 和 `xset`，每隔 1 秒尝试一次，最多尝试 30 次。

```bash
#!/usr/bin/env bash

# 等待 X11 / XWayland 就绪，最多尝试 30 次
MAX_RETRIES=30

# 检查必要命令
for cmd in xhost xset; do
    if ! command -v "$cmd" >/dev/null 2>&1; then
        echo "Error: $cmd is not installed." >&2
        exit 1
    fi
done

# 等待显示服务就绪
for ((i = 0; i < MAX_RETRIES; i++)); do
    if [[ -n "${DISPLAY:-}" ]] && xset q >/dev/null 2>&1; then
        # 允许本地 root 用户访问 X11 / XWayland
        if xhost +SI:localuser:root; then
            echo "X Server access granted to local root."
            exit 0
        fi
    fi

    sleep 1
done

echo "Error: X Server is unavailable or authorization failed." >&2
exit 1
```

教程部分如下：

![](https://cdn.tungchiahui.cn/tungwebsite/assets/images/2024/10/03/image11.webp)

![](https://cdn.tungchiahui.cn/tungwebsite/assets/images/2024/10/03/image12.webp)

![](https://cdn.tungchiahui.cn/tungwebsite/assets/images/2024/10/03/image13.webp)
