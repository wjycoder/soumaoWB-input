# 1.3.4 实施计划

**目标：** 完成 feat.md 的翻页提示与状态窗透明圆角，输出新安装包。

**技术：** Swift、AppKit、InputMethodKit；沿用离线构建脚本。

- [x] 在 `Tests/ClientTests.swift` 增加真实控制器分页可见性检查，在 `Tests/PreferencesSmoke.swift` 增加圆角背景像素检查。旧版分页得到预期失败；白框在本机未复现，像素检查原实现已通过，详见验收记录。
- [x] 在 `Sources/InputController.swift` 从完整匹配结果计算 `hasPreviousPage` 和 `hasNextPage`，传给 `CandidatePanel.show`；在 `Sources/CandidatePanel.swift` 将对应 `◀` / `▶` 标签加入横向 stack，并从候选可用宽度中扣除标签宽度和间距。
- [x] 在 `Sources/ModeIndicator.swift` 使用非不透明视图绘制 `NSBezierPath(roundedRect:xRadius:yRadius:)`，保留 label、窗口行为和隐藏计时。
- [x] 扩展 AppKit 检查覆盖双箭头、长词边界、明暗模式像素和原生截图；运行 `bash scripts/test.sh`，328 项检查通过。
- [x] 将 `Resources/Info.plist`、`Resources/Distribution.xml`、`Resources/Installer/ReadMe.html`、`Sources/Preferences.swift`、`scripts/build.sh` 和 README 更新为 1.3.4（构建号 7），运行 `bash scripts/build.sh`。
- [x] 自审相对 HEAD 的修改；展开 pkg，核对通用架构、签名、版本、脚本、资源与构建文件；写入 `SHA256SUMS.txt` 和 `docs/验收记录-1.3.4.md`。
