# mac-tools

Mac mini 桌面外设工具集。三个工具各自独立成库，这里以 Git 子模块汇总。

| 子模块 | 作用 |
| --- | --- |
| [ROGFn](https://github.com/arloor/ROGFn) | macOS 菜单栏工具，把 ROG 夜魔（Azoth）的实体 Fn 键转成原生 Fn 修饰键，用于触发微信输入法语音输入 |
| [DisplayKeys](https://github.com/arloor/DisplayKeys) | `Ctrl + Shift + Esc` 手动息屏；KVM 切回 Mac mini 黑屏时，`Ctrl + Win + Shift + B` 执行 60 Hz → 120 Hz 恢复 |
| [DellAudio](https://github.com/arloor/DellAudio) | 面向 Apple Silicon Mac mini 与 DELL U2725QE 的音频驱动离线工程 |

## 使用

```sh
git clone --recurse-submodules https://github.com/arloor/mac-tools.git
# 已克隆但未拉取子模块时
git submodule update --init --recursive
```

安装与使用说明见各子模块的 README。

## 更新子模块游标

```sh
cd ROGFn && git pull --ff-only && cd ..
# 其余子模块同理
git add . && git commit -m "chore: update submodules"
git push
```
