# OpenCode Go 指示器

一个 GNOME Shell 扩展，在顶栏以圆形指示器显示 OpenCode Go 订阅使用量。

## 功能

- **外环** = 滚动使用量（5h 滚动窗口）
- **内圆** = 周使用量
- **指针** = 环绕外环旋转，指示当前滚动窗口进度（0% 开始 → 100% 重置）
- **弹出菜单** = 显示滚动/周/月使用量精确百分比、重置倒计时、手动刷新按钮
- 点击指示器打开菜单

## 配置

1. 打开扩展偏好设置。
2. 将**用量页面 URL** 设置为你的 OpenCode Go 工作区用量页面（如 `https://opencode.ai/workspace/wrk_xxx/go`）。
3. 设置 **Cookie (auth)** — 从浏览器开发者工具中复制 `auth` cookie 的值（Network 标签 → 请求头 → Cookie → 提取 `auth=...` 的值）。
4. 按需配置颜色、尺寸、位置和更新间隔。

## 安装

```bash
make all
./package.sh
# 通过 GNOME 扩展管理器安装 zip，或：
gnome-extensions install go-usage.zip
```

## 许可证

见 [LICENSE](LICENSE)。