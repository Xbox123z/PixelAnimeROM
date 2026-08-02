# PixelAnimeROM (Google Pixel Custom Flashable ROM - Anime Edition)

✨ **PixelAnimeROM** 是全网首款针对 **Google Pixel 旗舰机型** 深度定制的二次元动漫美少女 **Custom Flashable ROM (可刷机系统包)**。

![Anime Pixel ROM Wallpaper](system/etc/wallpapers/anime_wallpaper_pixel.jpg)

---

## 🌟 刷机包核心特性 (ROM Features)

1. **一刷机即沉浸的二次元系统 (Anime System Overlay)**:
   * 默认集成 4K 级 **Google Pixel 动漫美少女全屏壁纸** (`anime_wallpaper_pixel.jpg`)。
   * Material You 全局二次元粉青配色 (`#FF69B4`, `#00F0FF`)。
   * 专属二次元 Aether-Chan 开机动画 (`bootanimation.zip`)。
2. **底层基于 AOSP Android 14**:
   * 支持 Google Pixel 全系旗舰机型 (Pixel 6/7/8/9 Pro)。
   * 包含标准 TWRP `updater-script` 安装脚本与 Fastboot 刷机镜像支持。

---

## ⚡ 刷机教程 (Flashing Guide)

### 方法一：TWRP Recovery 刷机（推荐）
1. 解锁手机 Bootloader，刷入 TWRP Recovery。
2. 将 `PixelAnimeROM.zip` 放入手机 `/sdcard` 存储根目录。
3. 进入 TWRP Recovery -> 点击 `Install` -> 选择 `PixelAnimeROM.zip` -> 滑动确认刷机。
4. 刷机完成后点击 `Reboot System`，开机即直接进入全新的二次元 Pixel 操作系统！

### 方法二：Fastboot 命令行刷机
```bash
# 解锁 Bootloader
fastboot flashing unlock

# 刷入系统分区与引导镜像
fastboot flash boot boot.img
fastboot flash system system.img
fastboot flash vendor vendor.img

# 清除缓存并重启
fastboot -w
fastboot reboot
```

---

## 📜 许可与署名
本项目全量由 Xbox123z 独立设计、架构与开源，基于 MIT 许可证。
