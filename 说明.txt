# MHGU 自由幻化 / Free Transmog v1.11.0-Recomp

[安装包 / Download](https://github.com/Akumi-xu/MHGU-Free-Transmog/releases/download/v1.11.0-Recomp/MHGU_Free_Transmog_v1.11.0-Recomp.zip) · [发布页 / Release](https://github.com/Akumi-xu/MHGU-Free-Transmog/releases/tag/v1.11.0-Recomp)

## 中文

与房间管家对话打开自由幻化。支持整套防具、猎猫外观和可持续新增的幻化组合。五个防具部位各自保存配色，读取原版装备个人组合后仍保留。旧幻化组合沿用当前配色，重新保存即可补存。

解压后将 `MHGU_Free_Transmog` 合并到 Recomp 的 `mods/` 并重启。可用附带工具从自己的 Switch 日版 MHXX ROMFS 导入 84 个补充模型。

Windows Recomp 0.21.7 / Forge 2.0.0 验证了原版换装、配色组合切换、重启和选档预览。手机版与联机未测。

## English

Open Equipment Appearance by talking to the housekeeper. This release includes whole armor sets, Prowler appearances, expandable preset groups, and independent pigment for all five armor slots. Native equipment loadouts no longer overwrite the mod's pigments. Legacy appearance presets keep the current pigments until you resave them.

Extract and merge `MHGU_Free_Transmog` into the Recomp `mods/` folder, then restart. The included importer can add 84 optional models from your own Japanese Switch MHXX RomFS.

Tested native loadouts, switching pigment presets, restart persistence, and the character-select preview on Windows Recomp 0.21.7 / Forge 2.0.0. Mobile and multiplayer were not tested.

## 构建与卸载 / Build and uninstall

使用 Rustup、cargo-forge 和 PATH 中的 arm-none-eabi-gcc，运行 `cargo forge build --release`。运行 `python import_mhxx_models.py PATH_TO_MHXX_ROMFS` 可导入补充外观。卸载前先在管家菜单解除用本 MOD 创建的原生装备幻化，再移除 MOD 文件夹。角色配置位于 Recomp 的 `save_0`。

Install Rustup and cargo-forge, add arm-none-eabi-gcc to PATH, then run `cargo forge build --release`. Run `python import_mhxx_models.py PATH_TO_MHXX_ROMFS` to import the optional models. Undo native equipment fusions created by this mod before removing its folder. Character settings are stored in Recomp's `save_0`.

开发与测试使用 OpenAI Codex 协助。 Development and testing were assisted by OpenAI Codex. [Forge](https://github.com/Lawrence-al/forge).
