# Linux 性能与 WebKitGTK 记录

## Wayland 下 GTK3/GTK4 帧率实测（同机）

压力页（80 行文本滚动 + 全屏 blur/opacity 动画，`requestAnimationFrame` 采样）：

| 构建 | 后端 | WebKit 硬件加速 | 帧率 |
| --- | --- | --- | --- |
| `-tags gtk3` | Wayland | 关闭 | 16–19 fps |
| `-tags gtk3` | `GDK_BACKEND=x11` | 开启 | 60 fps |
| `-tags gtk4` | Wayland | 关闭 | 16–21 fps |
| `-tags gtk4` | `GDK_BACKEND=x11` | 开启 | 60–61 fps |

结论：卡顿与 gtk3/gtk4 无关，是 GTK 在 Wayland 下拿不到 EGL 配置（hybrid NVIDIA + Mesa
环境常见），WebKit 退回软件渲染。需要硬件加速时给进程加 `GDK_BACKEND=x11`（走 XWayland）。

## View Transition 崩溃

WebKitGTK 拿不到加速合成时，`document.startViewTransition()` 会让 web 进程进入加速合成，
随后在空的 `AcceleratedBackingStore::update()` 上崩溃（WebKit bug 324730）。表现是整个窗口
永久留白。因此 `frontend/src/stores/appSettings.ts` 在 Linux 上走 update-only 回退。
