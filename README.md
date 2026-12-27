# Free Transmog_for_switch

**MHGU 自由幻化 Free Transmog v1.11.0 · yuzu / Forge 兼容补丁**（Code-Icey）

上游 Free Transmog：[Akumi-xu/MHGU-Free-Transmog](https://github.com/Akumi-xu/MHGU-Free-Transmog)

## 下载

前往本仓库的 [Releases](../../releases/latest) 下载：

- **Free.Transmog_for_switch.zip**（兼容补丁完整文件夹；GitHub 附件名会把空格显示为点）
- `Free.Transmog_for_switch.zip.sha256`（校验值）

ZIP SHA-256：

```text
E66DF577CDAC196E0390AB09AF2560BC13CFABE5717235E14C18EB73458560B6
```

兼容版 NRO SHA-256：

```text
758695CA88F8C5E3F401A0573C29D12B2E18B99D49978291D603C2B352A91477
```

## 适用环境

- yuzu 1734
- MHGU 1.4.0（Title ID `0100770008DD8000`）
- 标准 Forge 2.0.0（Fexty 上游版）
- Windows

## 修复内容

原版 Free Transmog v1.11.0-Recomp 的 NRO 使用了部分 Recomp Forge 专用符号，标准 Forge 2.0.0 没有导出：

- `realloc` 不存在 → 在自带的 `mhgu-forge` 分配器中使用 `malloc + 拷贝 + free` 实现。
- `nnosLockMutex` / `nnosUnlockMutex` 不存在 → 改用 Forge 2.0.0 导出的 `forge_nnosInitializeMutex` / `forge_nnosLockMutex` / `forge_nnosUnlockMutex`。
- 原版通用关闭入口 `main+0x66_549c` 开头是 `mov r1,#1; b ...` 的 PC 相对跳转；Forge Hook 跳板原样复制该 `b` 会导致返回时跳到未映射地址并卡死。本补丁在安装 Hook 前解析真实跳转目标，直接以 `r1=1` 调用真实关闭函数，并保留原生幻化页清理逻辑。

其余功能、存档格式、界面和原生幻化逻辑与上游 v1.11.0 一致。

## 安装

1. 退出 yuzu，备份存档和旧的 `MHGU_Free_Transmog` 文件夹。
2. 将 ZIP 中的 `MHGU_Free_Transmog` 文件夹放到：

   ```text
   %APPDATA%\yuzu\load\0100770008DD8000\MHGU_Free_Transmog
   ```

   已有同名文件夹时覆盖即可。
3. 在 yuzu 附加项中启用 Forge 和 `MHGU_Free_Transmog`。
4. 在游戏内与房间管家对话打开自由幻化。

## 已验证范围

- 标准 Forge 2.0.0 上成功加载并初始化。
- Palico / Prowler 幻化配置可读取；从原生装备幻化页返回、从管家其他页面返回主页面均正常，界面清理正常、不卡死。
- 可与本账号的 `MHGU_WORLD_RISE_STYLES_YUZU_COMPAT_v1.0.0` 共存整合包同时启用。
- 未测试其他 yuzu 版本、实机、Android、联机。

## 卸载注意事项

请保留上游说明中的卸载步骤：移除模组前先在游戏内还原原生幻化。本补丁只替换兼容性 NRO，不包含或修改游戏存档、ARC 外观资源。

## 相关整合包

- 世界风格 + 崛起风格共存整合包：
  [Code-Icey/MHGU_WORLD_RISE_STYLES_YUZU_COMPAT_v1.0.0](https://github.com/Code-Icey/MHGU_WORLD_RISE_STYLES_YUZU_COMPAT_v1.0.0)

## 署名与许可证

- 上游 Free Transmog：Akumi-xu（[MHGU-Free-Transmog](https://github.com/Akumi-xu/MHGU-Free-Transmog)），上游开发/测试使用 OpenAI Codex 协助。
- yuzu / 标准 Forge 兼容补丁：Code-Icey。
- 许可证：MulanPSL-2.0（见 `LICENSE`、`NOTICE.md`）。
- 游戏及其素材权利归 CAPCOM 或相应权利人所有。本仓库不包含游戏本体、存档或 Forge 本体。
