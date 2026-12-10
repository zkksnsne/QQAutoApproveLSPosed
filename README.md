# QQ 自动同意入群 LSPosed 模块（适配 QQ 9.2.55 探测增强版）

本工程针对 **QQ 9.2.55 (NTQQ 架构)** 做了两项关键增强：
1. **自动捕获服务实例**：利用 `DexKit` 自动查找 `IKernelGroupService` 和 `IKernelProfileService` 的实现类并 Hook 构造函数，无需手动寻找 `KernelService` 入口即可捕获运行实例。
2. **测试模式自动打印真实签名与字段**：首次运行开启「测试模式」后，模块会在 LSPosed 日志中自动输出 QQ 9.2.55 的 `IKernelGroupService`、`IKernelProfileService`、`GroupNotifyMsg`、`UserDetailInfo` 的精确方法签名与字段内容。

## 使用流程

1. 用 Android Studio 打开本工程并编译安装 APK。
2. 在 LSPosed 管理器中启用模块，勾选作用域 **QQ (`com.tencent.mobileqq`)**。
3. 强行停止并重启 QQ，打开 LSPosed 日志查看 `[QQAutoApprove] [探测]` 输出的方法签名。
4. 根据日志中打印出的 `getUserDetailInfo` 与 `operateSysMsg` 签名，补全 `GroupJoinAutoApproveHook.kt` 中的参数构造并重新编译即可。
