# Z80LtyFx 1.4

努比亚 Z80 Ultra（NX741J / Android 16 / NebulaAIOS 2.0）用的独立 LSPosed 模块。

- 作者：**依帧之后**
- AI 协作：**DeepSeek Harness**

功能：

- 让系统设置里出现并使用“洛天依”指纹样式
- 启用系统内置的洛天依充电动画
- 让系统设置里出现并使用“洛天依”息屏显示样式
- App 内“一键安装开机动画模块”：通过 KernelSU 安装内置的洛天依开机动画
- App 内“隐藏桌面应用图标 / 显示桌面应用图标”按钮：控制本应用是否出现在桌面

LSPosed 部分不刷入整套洛天依系统，不替换系统分区，不改主题名、壁纸、图标或字体。模块只作用于：

- `com.android.systemui`
- `com.fingerprint.sensorservice`
- `com.zte.fingerprints`

开机动画安装是 App 内的独立按钮，只在你点击并授予 Root 权限后执行。

## 当前状态

已在 NX741J、Android 16、LSPosed 2.2.2 (7954)、KernelSU 上验证：

- 指纹、充电动画、息屏显示三项可用
- 自定义、预置、洛天依的 AOD 样式可以自由切换并生效
- 指纹样式可以在系统设置里切换
- 1.1 修复了 1.0 中 AOD / 指纹样式被强制固定、设置改不了的问题
- 1.3 增加“一键安装开机动画模块”按钮；按钮会调用内置的 KernelSU 模块安装命令
- 1.4 增加隐藏/显示桌面应用图标按钮；隐藏后仍可从 LSPosed 管理器进入模块设置，再点按钮恢复

模块不会锁定样式，只打开系统里原本就有的洛天依选项和充电分支：

| 作用域 | Hook | 作用 |
|---|---|---|
| `com.android.systemui` | `com.zte.utils.KeyguardUtils.iSIpLTYFeatureEnable()` → `true` | 打开原生洛天依充电帧路径，并让洛天依 AOD 样式出现在列表里；不覆盖当前选中的 AOD 样式 |
| `com.fingerprint.sensorservice` | `com.fingerprint.sensorservice.config.OperatorConfig.isCustomizeForLTY()`、`...utils.Utils.isCustomizeForLTY()` → `true` | 让渲染器保留原生洛天依分支，但按设置里选中的样式渲染 |
| `com.zte.fingerprints` | `com.zte.fingerprint.theme.FingerprintAnimProcess.isCustomizeForLTY()`、`com.zte.fingerprint.config.OperatorConfig.isCustomizeForLTY()` → `true` | 让指纹样式选择页显示原生“洛天依”选项 |

这些资源原本就在星空版固件里：

- 指纹：`fp_animal_lty`，原生 style `19`
- 充电：`/system/etc/custom_config/app/systemUI/charge/ip_lty_charge_*.webp`、`ip_lty_fast_charge_*.webp`
- 息屏：`/system/etc/custom_config/app/systemUI/aod/lty_style*.webp`，AOD type `19`
- 厂商变体：星空版 `IP_VG_CN`，洛天依版 `IP_LTY_CN`

## 安装和更新

当前 APK：

```text
dist/Z80LtyFx-1.4.apk
```

首次安装：

1. 安装 APK。
2. 在 LSPosed 管理器中启用“洛天依特效”（包名 `com.dsh.ltyfx`）。
3. 勾选三个作用域：
   - `com.android.systemui`
   - `com.fingerprint.sensorservice`
   - `com.zte.fingerprints`
4. 重启手机。

更新已有模块：

- 安装新 APK 后不需要重启手机，强制结束上面三个应用的进程，让 LSPosed 重新加载模块即可。
- 如果 LSPosed 管理器提示模块信息或作用域未刷新，再重开管理器或重启。

### 一键安装开机动画模块

App 说明页里有按钮“一键安装开机动画模块”。使用步骤：

1. 打开 KernelSU 管理器，进入“超级用户”，找到“洛天依特效”并授予 Root 权限（本机 KernelSU 需要手动添加应用，不会自动弹窗）。
2. 回到 App，点击“一键安装开机动画模块”。
3. 安装完成后按提示重启手机，重启后生效。

模块 zip 已内置在 APK 的 `assets/luotianyi_bootanim-v1.0.zip`，不需要把文件单独拷到手机。按钮执行的是：

```text
/data/adb/ksud module install <缓存目录>/luotianyi_bootanim-v1.0.zip
```

本机 KernelSU 3.x 已验证该模块安装命令可用。

### 隐藏桌面图标

在 App 内点“隐藏桌面应用图标”后，本应用不会再出现在桌面；应用本身没有被卸载。

- 恢复方式：打开 LSPosed 管理器 → 模块 → 洛天依特效 → 模块设置，进入本应用后点“显示桌面应用图标”。
- 本应用保留了 `CATEGORY_INFO` 入口，方便 LSPosed 管理器在图标隐藏后继续打开模块设置。
- 隐藏/显示桌面图标不需要 Root 权限。

如果同时启用了红魔Duo / LS_Augment 等其他模块，可以并存；两者可能会同时处理指纹/充电。如果以后升级其中一方后出现效果异常，先停用另一方里重复的“联名指纹/联名充电”功能。

## 恢复

- 在 LSPosed 中禁用或卸载本模块即可去掉洛天依选项和充电分支。
- 开机动画是独立的 KernelSU 模块 `luotianyi_bootanim`；在 KernelSU 管理器里卸载它，或删除 `/data/adb/modules/luotianyi_bootanim` 后重启即可。
- 本模块不改系统分区，也不改写指纹/AOD 的持久设置；当前选择的样式由系统设置保存。
- 之前手动应用过的 `default_theme_59.zip` 主题、壁纸、图标等是独立内容，需要另行恢复原主题。

## 源码与重建

```text
z80_lty_fx/
├─ AndroidManifest.xml
├─ assets/xposed_init
├─ assets/luotianyi_bootanim-v1.0.zip          ← 内置开机动画模块
├─ src/com/dsh/ltyfx/LtyEffectsModule.java     ← 全部 Hook 逻辑
├─ src/com/dsh/ltyfx/MainActivity.java         ← 说明页、署名、开机动画安装按钮
├─ stubs/de/robv/android/xposed/...            ← 仅编译用的 Xposed API 声明
├─ build.ps1                                   ← JDK + Android SDK 手动构建脚本
├─ .gitignore                                  ← 忽略签名密钥和本地构建文件
├─ LICENSE                                     ← MIT
└─ dist/Z80LtyFx-1.4.apk
```

需要 JDK 17+、Android SDK Build-Tools、7-Zip。Android SDK 默认取 `ANDROID_SDK_ROOT` / `ANDROID_HOME`，没有设置时使用 `%LOCALAPPDATA%\Android\Sdk`。

签名密钥、口令**不在仓库里**。本地构建时二选一：

1. 设置环境变量 `LTYFX_KEYSTORE`、`LTYFX_STORE_PASS`、`LTYFX_KEY_PASS`、`LTYFX_KEY_ALIAS`；
2. 在项目根目录放一个 `signing.local.ps1`（已被 `.gitignore` 忽略），内容示例：

```powershell
$env:LTYFX_KEYSTORE = 'C:\path\to\ltyfx.jks'
$env:LTYFX_STORE_PASS = '你的口令'
$env:LTYFX_KEY_PASS = '你的口令'
$env:LTYFX_KEY_ALIAS = 'ltyfx'
```

构建：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

> 升级已安装的模块必须继续使用同一份签名密钥；请自行妥善保存 `ltyfx.jks` 和口令，不要提交到仓库。

## 不包含的内容

- 星空版/洛天依版完整固件镜像
- 洛天依主题包 `default_theme_59.zip`
- 签名密钥、口令
- 系统分区文件

APK 中会包含用于“一键安装开机动画模块”的 `luotianyi_bootanim-v1.0.zip`。

## 资产说明

开机动画及主题素材来自设备/用户提供的文件，相关角色与美术素材的权利归原权利人所有。本项目用于个人设备自定义和技术交流；如权利人要求，请联系删除相关素材。

## 许可证

本项目使用 [MIT License](LICENSE)。

## 参考

- 红魔Duo / LS_Augment：https://github.com/liligit1815/LS_Augment
- 对照了其 `CollabPolicy` 和联名 Hook 思路；它当前的联名变体表尚未包含 NX741J，因此本模块保持独立实现。
