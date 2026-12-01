# 变更日志归档（v0.2.0 起）

> 早期版本的全部条目。近期版本见根目录 [CHANGELOG.md](../../CHANGELOG.md)。

## [5.87.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第八监控周期进度更新（20 run 半程 / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.86.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第八监控周期进度更新（17 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.85.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第八监控周期进度更新（14 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.84.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第八监控周期进度更新（11 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.83.0] - 2026-11-30

### Added

（下一版攒着）

### Fixed

- 第八监控周期起点时区修正：613 轮把 610 终判的 CST 时间当 UTC 落盘（06:16Z 实为 22:05:38Z 前一日）——与 531 轮同款错误二犯；修正后首读 8 run / 代码面 0 失败；教训固化：周期起点一律取 git log 的 UTC 时间戳。

## [5.82.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第八监控周期启动（610 第七周期终判 0% 满分——连续第三个满分后从 main run 2026-11-30T06:16:00Z 起从零累计）：首读待 main run 落账；监控命令落 platform-pitfalls（规则不变：代码面连续 2 次超 3% 回五源清单复盘）。

## [5.81.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第七监控周期终判（样本满 40 run：**代码面 0.0% 满分——第七周期通过 ✓**；与第五、六周期构成连续三个满分周期（三/五/六/七共四个满分）；「连续 2 次超 3% 回清单」全程未触发；下一监控周期从本终判起算）。

- 依赖升级（Dependabot github-actions 组）：ossf/scorecard-action 2.5.0→2.6.0（Scorecard v5.7.0 + Go 1.27.4）、github/codeql-action upload-sarif 最新——CI 12/12 全绿后合入（PR #1741）。

## [5.80.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（39 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 1 run 满 40 出第七周期终判）。

## [5.79.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（36 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 4 run 满 40 出第七周期终判）。

## [5.78.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（33 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 7 run 满 40 出第七周期终判）。

## [5.77.0] - 2026-11-30

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（30 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.76.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（27 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）；**第六百轮整数关口**：四百轮债本清账、五百轮四周期里程碑、六百轮全绿收官——三个百位关口全部以健康状态跨过，抖动治理制度从运动变成常态。

## [5.75.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（24 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.74.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（21 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.73.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（18 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.72.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（15 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.71.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（12 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.70.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（9 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.69.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期进度更新（6 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.68.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第七监控周期启动（582 第六周期终判 0% 满分后从 main run 2026-11-29T02:00:00Z 起从零累计）：首读 3 run / 代码面 0 失败——开局干净；监控命令落 platform-pitfalls（规则不变：代码面连续 2 次超 3% 回五源清单复盘）。

## [5.67.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期终判（样本满 40 run：**代码面 0.0% 满分——第六周期通过 ✓**；与第五周期连续两个满分（三/五/六共三个满分周期）；「连续 2 次超 3% 回清单」全程未触发；下一监控周期从本终判起算）。

## [5.66.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（38 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 2 run 满 40 出第六周期终判）。

## [5.65.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（35 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 5 run 满 40 出第六周期终判）。

## [5.64.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（32 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.63.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（29 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.62.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（26 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.61.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（23 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.60.0] - 2026-11-29

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（20 run 半程 / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.59.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（17 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.58.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（14 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.57.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（11 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.56.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第六监控周期进度更新（8 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.55.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第六监控周期启动（556 第五周期终判 0% 满分后从 main run 2026-11-28T05:27:00Z 起从零累计）：首读 5 run / 代码面 0 失败——开局干净；监控命令落 platform-pitfalls（规则不变：代码面连续 2 次超 3% 回五源清单复盘）。

## [5.54.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期终判（样本满 40 run：**代码面 0.0% 满分——第五周期通过 ✓**；五个周期第二个满分（第三个之后再次）；「连续 2 次超 3% 回清单」全程未触发；下一监控周期从本终判起算）。

### Fixed

- bcastfilter298 ③ B 流等待窗口 8→30s（Windows CI 第 4 次同断言失败 556-PR1603：20×400ms 在全量挤兑下不够——demochain 执行+广播可 > 8s；本地验证时发现并修正一处误删：2400ms 节流等待必须保留——sysinfo 与 demochain 广播同为 notifications/message 共享节流键，删掉则 demochain 广播被节流丢弃；教训已注释固化在测试里）。

## [5.53.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（37 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 3 run 满 40 出第五周期终判）。

### Fixed

- 553 轮事故收尾：.gitignore 排除 zerokit-功能总览/（个人交付文件夹）防 git add -A 再卷入——上轮只改了本地未落库。

## [5.52.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（34 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 6 run 满 40 出第五周期终判）。

## [5.51.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（31 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发；差 9 run 满 40 出第五周期终判；第五百五十轮整数关口——500 轮后的第五十个整轮，沿用 400/500 复盘节奏不作额外盘点）。

## [5.50.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（28 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.49.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（25 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.48.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（22 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.47.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（19 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.46.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（16 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.45.0] - 2026-11-28

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（13 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.44.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（10 run / 代码面 0 失败——534b bcastfilter 窗口根修后含新窗口的 run 全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.43.0] - 2026-11-27

### Added

（下一版攒着）

### Fixed

- bcastfilter298 信号等待窗口 30→120s（Windows CI 第三次同断言失败 534-PR1546：428 设的 60×500ms 窗口在全量挤兑时不足——sysinfo 执行可 > 30s，filtered 信号晚于窗口落盘；扩到 150×800ms=120s 并降轮询粒度减请求压力；本地三连跑全绿）。

## [5.42.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第五监控周期进度更新（4 run / 代码面 0 失败）+ 起点时区修正：531 落盘的 17:18:00Z 误把北京时间当 UTC——GitHub createdAt 是 UTC，正确起点 2026-11-27T09:18:00Z（含 531/532 的 run）；「连续 2 次超 3% 回清单」未触发。

## [5.41.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第五监控周期启动（530 双数里程碑发布后从发布链 main run 1a8968d 起从零累计，起点 2026-11-27T17:18:00Z）：首读 0 run 待积累；监控命令落 platform-pitfalls（规则不变：代码面连续 2 次超 3% 回五源清单复盘）。

## [5.40.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期终判（样本满 40 run：代码面 **2.5% < 3% 达标线——第四周期通过 ✓**；唯一失败 3d0aedd 为修复前残留，509 修复后子样本 0 失败；「连续 2 次超 3% 回清单」未触发；四个监控周期全通过——制度化运转稳定；下一监控周期从本终判起算）。

## [5.39.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（37 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿；差 3 run 满 40 出第四周期终判）。

## [5.38.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（22 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.37.1] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（34 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿；差 6 run 满 40 出第四周期终判）。

## [5.37.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（19 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.36.1] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 依赖周检（464 轮后历经多轮发布补检）：audit 官方源 0 vulnerabilities；verify-remote main 对齐（远端确认 0573a13——v5.35.1 发布后例行）；outdated 无新增。历史表追加。

## [5.36.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（16 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.35.1] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（28 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.35.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（13 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已加重试+退避——修复后后续 run 全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.34.1] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（25 run / 代码面失败 1 = 3d0aedd actionlint CDN 504，509 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.34.0] - 2026-11-27

### Added

（下一版攒着）

### Fixed

- actionlint 下载 504 抖动修复（第四监控周期首个代码面失败 3d0aedd：工作流静态检查 job 的 actionlint 从 GitHub releases CDN 下载遇 504→tar 断流 exit 2——纯网络抖动非 YAML 问题；安装步骤加三层防护：curl --retry 3 --retry-all-errors + 外层 3 次退避 10/20/30s + 落盘再解压）。

## [5.33.0] - 2026-11-27

### Added

（下一版攒着）

### Changed

- 第四监控周期进度更新（7 run / 代码面 0 失败——「连续 2 次超 3% 回清单」未触发）。

## [5.32.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第四监控周期启动（503 三周期终判后从 c7cd44a 起从零累计，起点 2026-11-26T12:09:10Z）：首读 4 run / 代码面 0 失败——开局干净；监控命令落 platform-pitfalls（规则不变：代码面连续 2 次超 3% 回五源清单复盘）。

## [5.31.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期终判（样本满 40 run：**代码面 0 失败——0% < 3% 达标线，监控周期第三次通过 ✓**；唯一整体失败 cf4f83a 为平台面 cancelled 剔分不计；「连续 2 次超 3% 回清单」整个周期从未触发；三个监控周期全通过——抖动治理制度化运转稳定；下一监控周期从本终判起算）。

## [5.30.1] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（36 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发；差 4 run 满 40 出第三周期终判）。

## [5.30.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（33 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.29.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（30 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.28.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（27 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.27.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（24 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.26.1] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（21 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.26.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（18 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.25.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（15 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.24.1] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（12 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.24.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（9 run / 代码面 0 失败：仅 cf4f83a 平台面 cancelled 剔分不计——「连续 2 次超 3% 回清单」未触发）。

## [5.23.1] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期进度更新（6 run / 代码面 0 失败：cf4f83a 整体 fail 为 macos 平台面 cancelled——非聚合 job 全 cancelled、剔分不计，「连续 2 次超 3% 回清单」未触发）。

## [5.23.0] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第三监控周期启动（477 第二周期终判后从 938b042 起从零累计，起点 2026-11-25T16:30:40Z）：首读 3 run / 代码面 0 失败——开局干净；监控命令落 platform-pitfalls（规则不变：代码面连续 2 次超 3% 回五源清单复盘）。

## [5.22.1] - 2026-11-26

### Added

（下一版攒着）

### Changed

- 第二个监控周期终判（样本满 40 run：代码面 **2.5% < 3% 达标线——监控周期再次通过 ✓**；唯一失败 174af7c 为 extras 预算误伤修复前残留，458 修复后子样本 0 失败；「连续 2 次超 3% 回清单」从未触发；下一监控周期从本终判起算）。

## [5.22.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（36 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修——修复后后续 run 持续全绿；差 4 run 满 40 出监控周期终判）。

## [5.21.1] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（33 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.21.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（30 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.20.1] - 2026-11-25

### Added

（下一版攒着）

### Fixed

- mcp-smoke 二波③ search 慢盘抖动重试（v5.20.0 release Windows CI 偶发 37/38：collectTools 一次读插件目录不完整→hits=0 输出「命中 0」，同 run --json 断言独立调用即过——纯抖动；本地三连跑全绿；加一次重试，373 stdio 探针同判据）。

## [5.20.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（24 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.19.1] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（21 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.19.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 依赖周检（435 轮后例行）：audit 官方源 0 vulnerabilities；verify-remote main 对齐（远端确认 0526403——v5.18.1 发布后例行）；outdated 无新增。新监控期进度 18 run / 修复后全绿。历史表追加。

## [5.18.1] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（15 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修——修复后后续 run 持续全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.18.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（12 run / 代码面失败 1 = 174af7c extras 预算误伤，458 已修 50→120ms——修复后后续 run 全绿，「连续 2 次超 3% 回清单」未触发）。

## [5.17.1] - 2026-11-25

### Added

（下一版攒着）

### Fixed

- extras-smoke resultQuery 10k 预算加宽 50→120ms（新监控期首个代码面失败 174af7c：CI macOS 高载时首次 JIT+GC 暂停可超 50ms；本地三连跑 <10ms 全绿——397「时间预算误伤」同源；权威断言 rq.length>7000 不变）。

## [5.17.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 新监控期进度更新（452 终判后 6 run / 代码面 0 失败——开局干净；样本 <40 待积累，规则不变）。

## [5.16.4] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 抖动治理新监控周期启动（452 终判后从终判 PR 6353adb 起从零累计，起点 2026-11-24T21:01:43Z）：首读 3 run / 代码面 0 失败；监控命令更新落 platform-pitfalls（代码面连续 2 次超 3% 回五源清单复盘规则不变）。

## [5.16.3] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 抖动治理监控周期终判（样本满 40 run：代码面 2.5% < 3% 达标线——**监控周期通过 ✓**；fe9ffc5 为修复前残留，修复后子样本 0 失败；下一监控周期从本终判起算，继续按「代码面连续 2 次超 3% 回清单」规则监控）。

## [5.16.2] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 38 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿；差 2 run 满 40 出监控周期终判）。

## [5.16.1] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 35 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.16.0] - 2026-11-25

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 32 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.15.5] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 29 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.15.4] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 26 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.15.3] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 23 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.15.2] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 20 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.15.1] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 17 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.15.0] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 依赖周检（416 轮后历经 8 轮发布补检）：audit 官方源 0 vulnerabilities；verify-remote main 对齐（远端确认 ad197a2——v5.14.1 发布后例行）；outdated 无新增。历史表追加。

## [5.14.1] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（监控期 10 run / 代码面失败 1 = fe9ffc5 那次 bcast 时序残留，PR #1275 已修——修复后的后续 run 连续全绿，「连续 2 次超 3% 回清单」未触发，继续观察）。

## [5.14.0] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 例行健康全查（405 红线治理后首个：guard/test/lint/FFFD 全绿）+ 抖动监控期样本 7 run（fe9ffc5 代码面失败 1 次=bcastfilter298 时序边界残留，PR #1275 已修——427 规则的「连续 2 次超 3% 回清单」在验证中）。

## [5.13.1] - 2026-11-24

### Added

（下一版攒着）

### Fixed

- bcastfilter298 等待窗口二次修正（428 轮 Windows CI 抓到 426 修正的边界残留）：广播发生在 tool 执行完成后（mcp.ts 成功路径），Windows 慢机 sysinfo 全量扫描可超 12s——426 的等待循环 40×300ms=12s 不够，超时即回退到老 bug（第二次距第一次广播 <2000ms 被节流丢弃）。扩到 60×500ms=30s。

## [5.13.0] - 2026-11-24

### Added

（下一版攒着）

### Changed

- 抖动治理监控周期启动（426 终判后新周期从终判 PR merge 2026-11-23T22:22Z 起从零累计）：首检 1 run / 代码面 0 失败；监控命令 node scripts/flaky-stats.mjs 2026-11-23T22:22:04Z 落 platform-pitfalls——代码面连续 2 次超 3% 即回五源清单复盘，平台面 cancelled 持续剔除不计入。

## [5.12.1] - 2026-11-24

### Added

（下一版攒着）

### Changed


- 抖动治理正式终判（flaky-stats 样本满 40 run：整体 5.0% / **代码面 2.5% < 3% 终判线——压降被数据证实 ✓**，对照治理前基线 8.5% 降幅约 70%）；分类计：代码面 1（b98d562=第五源，408 修复后 0 失败）+ 平台面 cancelled 1（不计入）；后续规则——代码面连续 2 次超 3% 再复盘，平台面持续剔除。


### Fixed

- bcastfilter298 时序根因修正（PR #1265 Windows run 抓到 408 修复的边界残留）：节流窗从**服务端第一次广播时刻**起算，测试从**发出**起等固定 3200ms——Windows runner 上 sysinfo 处理可超 1200ms，第二次到达时距第一次广播 <2000ms 仍被丢。改为**等到 filteredBroadcasts ≥1（第一次广播确已发生）再等 2400ms（窗口+20%）**——不靠猜处理耗时；本地连跑 3 次全绿。

## [5.12.0] - 2026-11-24

### Added

（下一版攒着）

### Changed

- CI 并发取消策略评估落地（422 归因的第六源——实为消抖特性非缺陷）：ci.yml 已有 concurrency（group=ref, cancel-in-progress），abandoned 语义即「过时 run 被取消」；**消费侧修正**——release-chain.sh 的 poll 把 abandoned 视为过时继续轮询（真正的 fail 仍硬失败，v1.59.1 防线不变），CI 总览不再因消抖误报 CI-FAIL；六源清单升级（第六源标记为「消抖特性」）+ 判据落 platform-pitfalls。

## [5.11.0] - 2026-11-23

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（flaky-stats 样本 33 run / 1 失败 = 3.0%——正好贴 <3% 终判线，差 7 run 满 40；408 第五源修复后连续 0 失败）。

## [5.10.0] - 2026-11-23

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（flaky-stats 样本 30 run / 1 失败 = 3.3%——逼近 <3% 终判线，差 10 run 满 40；408 第五源修复后连续 0 失败）。

## [5.8.0] - 2026-11-23

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（flaky-stats 样本 27 run / 1 失败 = 3.7%——已逼近 <3% 终判线；408 第五源修复后连续 0 失败；仍 <40 run，下轮有望终判）。

## [5.7.1] - 2026-11-23

### Added

（下一版攒着）

### Changed

- 抖动治理进度更新（flaky-stats 样本 23 run / 1 失败 = 4.3%——408 第五源修复后连续 0 失败；仍 <40 run 未终判；样本更新随纯文档轮顺手记录，不专门立轮）。

## [5.7.0] - 2026-11-23

### Added

（下一版攒着）

### Fixed

- 入库现场残留审计（405 红线治理的全仓复核——git ls-files 扫 /Users/liangyuxiang、installedAt、D:\ 全量）：命中全部为合法引用（代码逻辑运行时写入落用户数据目录/帮助文案里的 Windows 示例路径/判据文档事故记录），**真违规 0 处**；405 的 guard146 红线扩入库 JSON 保持现状（按字符串值开头判定不误伤帮助文案）；.zerokit-source.json 已 gitignore 兜底——本机现场残留清零，审计结论落 platform-pitfalls。

## [5.6.0] - 2026-11-23

### Added

（下一版攒着）



### Fixed

- 抖动第五源修复（flaky-stats 样本 15 run / 1 失败——b98d562 归因）：bcastfilter298 的 demochain 广播被**默认节流 2000ms** 丢弃——测试等 2600ms 后发第二次 tool-call，CI 慢机实际间隔可缩到 <2000ms → B 永远收不到（397 四源清单外的**跨请求节流竞态**）；节流余量 2600→3200ms（>2000 窗口 +50%）；platform-pitfalls 四源清单升级**五源**（标题与表格同步）

- changelog-add 写条目工具（308/405/408 三次「锚点误插已发布段」人工事故的机器化根治）：node scripts/changelog-add.mjs <分类> '条目'——只在 [Unreleased] 段内操作（先切出段再找分类段，绝不匹配已发布版本）；新段按分类顺序插入；占位行自动替换；changelogadd409 4 断言（占位替换/段内新建/旧段不动/追加空行分隔）。

## [5.5.0] - 2026-11-23

### Added

（下一版攒着）

### Fixed

- .zerokit-source.json 漂移治理（404 收尾线索深查出的存量红线违规）：`plugins/quick/.zerokit-source.json` 自 119 轮入库——**HEAD 版本含本机绝对路径 `/Users/liangyuxiang/...`**（「不提交本机路径」一票否决红线，guard146 只查 Markdown 没查入库 JSON，存量漏网）；且 `type:dev/path/installedAt` 全是本机安装现场（scaffold README 自己都建议加 .gitignore——quick 当初漏了）。修复：从 git 移除（保留本地）+ `.gitignore` 加 `plugins/*/.zerokit-source.json`；**guard146 红线扩到入库 JSON**（`git ls-files *.json` 扫 `/Users/` `D:` `C:\` 一票否决——自测 staged 一个含路径的 evil JSON 被当场拦下 exit=1，清理后恢复）；guard146-smoke +2 断言（红线扩 JSON / gitignore 兜底），顺带把补断言时自己差点写出的 `|| true` 恒真改成 node --check 真语法断言——401 护栏自查通过；基线 3602→3605。

## [5.4.0] - 2026-11-23

### Added

- 抖动治理数据验收基建（400 复盘「后续三条」之二落地）：scripts/flaky-stats.mjs 统计口径固化——**严格按 createdAt 切分**（本轮实证人工按行序 awk 切分会误判：gh run list 只保证整体倒序，锚点 commit 不在窗口内就整段算错——第一遍把 397 之前的 4 个失败误算成「之后」，时间戳切分纠正为 397 后 8 run 零失败）；基线落盘 platform-pitfalls：**治理前 106 run / 9 失败 = 8.5%**，治理后 8 run / 0 失败（样本不足不终判）；待办标记——满 40 run 后重跑终判，<3% 才算压降证实，未达标回四源清单找第五源。
（下一版攒着）

## [5.3.0] - 2026-11-23

### Added

- 恒真断言 lint 护栏（400 复盘「后续三条」第一条兑现——398 的清理不可回退化）：scripts/true-assert-scan.mjs 扫 test/ 的 check(…, true) 模式；**白名单按「文件+断言名+条数」三元组**（非行号——内容挪动不碎；现存 24 处恒真 = 20 条白名单条目，全部为 398 分类过的合法平台占位）；**新增即 FAIL** 并给出处置指引（能写真断言就写；确属占位才登记白名单且断言名须写明「占位——原因」）；白名单条目消失仅提示不失败（可清理）；lint.sh 第十线接线（CI 同源）；自测验证——临时加一处恒真被当场抓到、删除后恢复。
- 400 轮复盘（第四百轮整数关口——前几次盘点交付，这次盘点**债**）：v4-outlook「400 轮复盘」节——三十轮分层（数据面收官 7 / 发布与年检 11 / 测试质量 3 / 例行巡检 7——**全部干净轮**）；**产出结构自检不粉饰**（功能轮只占 19%，394 后数据面探到清单表达边界、边际价值下降；维护节奏惯性真实存在——连续 7 个干净巡检轮说明周检频率可能高于必要，下个月度例跑评估降双周）；**债的诚实账本四项**（恒真断言 29→6 显式但**无自动护栏**；CI 抖动四源有对策但**治理后未再统计失败率**——没数据不算压降；版本号账目已清；里程碑命名规则未成文）；路线图四审（三候选 72 轮无诉求——稳态维持，**稳态意味着少做也是正确选项**）；给后续三条（恒真断言加 lint 护栏 / 40 run 后统计失败率 / 里程碑命名成文）；快照刷新 211/3597；round400review 5 断言；基线 3597→3602。
（下一版攒着）

## [5.2.0] - 2026-11-23

### Fixed

- 恒真断言清理（397 盘点的收尾——check(..., true) 29 处分类处置）：**4 处懒恒真补成真断言**——devweb86⑧（Caller 含 dev + dev caller 写 source:dev——原注释指向 audit.ts 有误，类型与写入点实在 runner.ts）、docs134⑧（self-referential 恒真改为实数本文件 check( 调用数）、selfcheck137⑦（起 ui 常驻命令超时后什么都没验→真验 SelfcheckResult 结构 pluginId/probe/ok/ms/at）、watch79⑥（ui --port 0 阻塞没验任何东西→源码断言 /api/watch GET+PUT 路由在契约面）；**2 处合法占位显式标注**（smokeinst343④ .git/hooks 不入 CI、panelsmoke341① 降级一致性同数——355 判据）；其余为合法平台占位（win 无 bash/无 Chrome/降级路径）不动。
- main CI 抖动治理（4/40 失败率≈10% 全量归因——每类靠重跑绕过从未系统处理）：**四源清单**——①CDP 冷启动/残例竞态（341/342/363/387 已修）②stdio 探针竞速（373 已修）③退出码时序（383 已修）④**纯函数/过滤时间预算**（本轮：perf-guard 重测取较优 + load 3 次采样中位豁免；extras filterRows 失败重试一次——**真退化两次都超仍硬失败**，重试只救环境不救代码）；「先重试再降级」通用判据 + 「权威面永不降级」边界落 platform-pitfalls「CI 抖动四源清单」节；perf-guard load 单点改 3 次中位（runner 调度尖峰漏判豁免修复）。
### Added

（下一版攒着）

## [5.1.0] - 2026-11-23

### Added

- stats distinct 基数统计（去重计数——error code 有几种、user 有几个的多样性语义）：ops 加 distinct（该列不同值个数——数值与 string 列都支持）；白名单同步（355 判据）；**与 where/window 组合**（筛选/窗口内基数——distinct 在 vals 生效后计算）；string 列 gate 放行（distinct 与 top/count 同列合法）；data-pipelines.md 补基数统计示例；statsdistinct394 3 断言（code 3 种/ms 4 种/window=3 内 3 种）；基线 3594→3597。
（下一版攒着）

## [5.0.0] - 2026-11-22

> **v5.0.0 = 版本号自然进位（v4.99 之后），非路线图「v5 大改」**——发布链不变、无破坏性变更；路线图 v5 主题（opt-in 上报 / DSL 进阶 / 桌面启用）继续等真实诉求触发。

### Added

- read limit 取头 N 行（读侧四轴补完——「最近 5 条」语义直达）：read params 加 limit（正整数——**where/sort 之后**截取头 N 行；_rows 为截断后行数）；与 sort desc 组合（「最近 5 条」= sort ts:desc + limit 5 直达——此前要在模板层切片）；无 limit 行为不变（向后兼容）；data-pipelines.md 补取头 N 行示例；readlimit390 3 断言（desc+limit 首行=500 rows=2/全表兼容/asc+limit）；基线 3591→3594。
（下一版攒着）

## [4.98.0] - 2026-11-22

### Added

- read sort 行序控制（读侧最后一块拼图——排序后首行语义由用户掌控）：read params 加 sort（「列名」升序 / 「列名:desc」降序；列不存在报错）；数值列按数值、string 列按字典序；**与 where/columns 组合（先 where 后 sort——筛选行内排序）**；排序后首行捷径 {r.data.列} 与 _all 同步重排；审查期抓掉行索引 bug（idx 误用列数组索引——两列时只排 [0,1]；改为行索引全排）；dashsignal326 boot 门控加固（readyState 轮询替代固定 4s——全量偶发 NO-EL 根修）；data-pipelines.md 补行序控制示例；readsort387 5 断言；基线 3586→3591。
（下一版攒着）

## [4.95.0] - 2026-11-22

### Added

- export select 写侧选列（append 模式的列级追加——旧文件 10 列只追加 2 列，其余保留旧值）：export 加 select（逗号分隔列名——只写声明的这些列；**select 列不在 columns 声明中报错**）；append 合并语义：select 内的列追加新值，**旧文件多出的列整列保留旧值 + 新行 null 占位**；无 select 行为不变（向后兼容）；data-pipelines.md 补写侧选列示例（与 359 rename 并列）；exportselect384 3 断言（select append a=[1,2]/c 旧值保留/报错）；基线 3583→3586。
（下一版攒着）

## [4.90.0] - 2026-11-22

### Added

- stats percol 逐列 ops（复数形态表达力补完——ms 算分位、level 算 top 一条链路搞定）：stats 加 percol 参数（「列名:ops」逗号分隔——逐列覆盖全局 ops；被覆盖列只算覆盖后的 ops）；无 percol 行为不变（向后兼容）；data-pipelines.md 补逐列 ops 示例；statspercol379 3 断言（覆盖 ms 只 median=20/level 只 top=info、兼容、幂等）；基线 3580→3583。
- where 多值 OR（筛选表达力补完——错误行想同时看 error+warn 不用两次查询）：read/stats/MCP 三面的 where 全部支持多值（「level=error,warn」逗号分隔任一匹配——Set 化比较）；单值行为不变（向后兼容——单值是多值特例）；data-pipelines.md 更新多值语法示例；readwhere360 5 断言（+error,warn → rows=3）/ statswhere366 6 断言（+info,error=全表 count=4）/ mcpstatstool346 8 断言（builtinStats 掩码同步）；基线 3578→3580。
（下一版攒着）

## [4.86.0] - 2026-11-22

### Added

- MCP zerokit_stats 加 where/window 参数（366/320 语义对 AI 客户端开放——工具面与链路内建步完全同构）：inputSchema 加 where（「列=值」筛选统计）与 window（最近 N 行——先 where 后 window）；builtinStats 支持掩码+窗口（数值列与 string 列同步筛）；CLI cmdTools 元数据同步（331 同源判据——两处 schema 一致）；mcpstatstool346 8 断言（+where avg=500/+window=1/+schema 含新参）；基线 3575→3578。
（下一版攒着）

## [4.82.0] - 2026-11-22

### Added

- v4.80.0 里程碑（第 80 个 minor——数据面收束盘点）：v4-outlook「80 版本里程碑」节——十轮分层（数据四件套 358/359/360/361/366/369×6 / UI 消费 365×1 / 维护+发布 362-364/367/368×4）；**数据面能力矩阵定稿**（read columns·where / export rename / stats window·median·p90·where·_where / 全家族 rows——8 行参数全景 + CLI --tail 与 UI 窗口切换三端同构标注）；路线图三审（v5.0.0 三候选二十余轮无真实诉求——「维护节奏是稳态」终审确认）；健康快照刷新（205 文件/3571 级/370 轮标记）；v4snap323 与 v60milestone348 历史断言对齐（快照数字与断言解耦判据延续——历史断言锚 outlook 量化节不变文本）；v80milestone370 4 断言；基线 3571→3575。
- stats _where 摘要（366 的可追溯补完——统计结果自带筛选条件）：带 where 的统计输出 data.stats._where（筛选条件原文）；模板 {s.data.stats._where} 可引用（消费端拿到 avg=700 知道是 error 行不是全表）；单数/复数形态都带；无 where 不输出该字段（向后兼容——模板引用不存在字段会炸的严格语义反而保证了误用即发现）；data-pipelines.md 补「筛选可追溯」说明；statswhere366 5 断言（+_where 引用 w=level=error / 无 where 无泄漏）；基线 3570→3571。
（下一版攒着）

## [4.77.0] - 2026-11-22

### Added

- stats where 筛选统计（与 read 同语义——先筛行再统计，少一步中间文件）：stats params 加 where（「列=值」——报错与 read/stats 列检查同文案）；**行掩码同步筛所有列**（数值列与 string 列都对齐——where=level=error 后 avg 只算 error 行、level top=error）；与 window 组合（先 where 后 window——筛选行内取尾 N 行）；无 where 行为不变（向后兼容）；data-pipelines.md 补筛选统计示例；statswhere366 4 断言（avg=700 count=2 top=error/全表兼容/列报错/幂等）；基线 3566→3570。
- dashboard 信号卡片窗口切换（364 CLI --tail 的 UI 对位——三端窗口语义齐同构）：卡片头加窗口切换组（全部 / 最近 20 / 最近 50，active 高亮）；点击后 __sigWin 全局 + fetch 带 window 参数重新渲染；**30s 刷新保持当前窗口**（不弹回全表）；/api/stats/top-actions 加 window 参数（0/缺省=全表——向后兼容；与 CLI --tail 同 clamp 语义 1-1000）；dashsignal326 9 断言（CDP +3：按钮组渲染/点击切换 __sigWin=20/卡片重渲染；降级 +2 同数）；基线 3564→3566。
- CLI stats --tail N（最近 N 次窗口视图——与 320 链路 window / 361 分位打通，实时 SLA）：cmdStats 加 --tail N（1-1000，非法值钳到 1——clamp 语义不炸）；窗口内重新统计（分位数/最常用/最慢都是窗口语义）；输出头部「⏱ 窗口视图 最近 N 次」+ --action 单动作视图带窗口标注 + --json 透传 window 字段；无 --tail 行为不变（向后兼容）；statstail364 4 断言（窗口头/兼容/json window/钳位）；基线 3560→3564。
（下一版攒着）

## [4.72.0] - 2026-11-22

### Added

- stats median/p90 分位数（监控尾部语义——avg 被长尾拉高，P90 才是 SLA 语义）：ops 加 median（偶数行取中间两值平均）与 p90（90 分位线性插值）；**白名单同步**（355 判据兑现——白名单与功能同 commit）；window 组合正常（最近 N 行的分位）；309 的「非法 ops」断言样例 median→bogus（median 现已合法——旧断言用真非法值）；data-pipelines.md 补分位数示例；statstop345 7 断言（+median=3/p90）；基线 3559→3560。
- zerocol-read where 行过滤（读侧行筛选——与 358 列投影组成完整读侧投影面）：read params 加 where（「列=值」单条件字符串精确匹配；列不存在报错与 stats 同文案）；筛选后 _rows 为匹配行数、_all 只含匹配行；**与 columns 可组合（先 where 后投影——错误行只看 msg 一眼可查）**；无 where 行为不变（全表——向后兼容）；审查期修掉双重过滤 bug（原地过滤后 map 再过滤一次会索引错位）；data-pipelines.md 补行筛选示例；readwhere360 4 断言（筛选 rows=2/组合/全表兼容/列不存在）；基线 3555→3559。
- zerocol-export rename（写侧列改名——与 358 读侧投影对称）：export params 加 rename（「旧名:新名」逗号分隔多条；旧名不存在忽略该条）；rename 后下游 stats/read 按新名引用（列元数据一致）；无 rename 行为不变（向后兼容）；data-pipelines.md 补写侧改名示例（与 358 读侧投影并列成对）；exportrename359 4 断言（改名生效/数据集列名/无 rename 兼容/幂等）；基线 3551→3555。
- zerocol-read columns 投影（读侧列裁剪——宽表只看部分列时输出与心智负担都小）：read params 加 columns（逗号分隔，只输出指定列，**列序按参数序**）；列不存在报错与 stats 同文案（「列 x 不存在（有：…）」）；无 columns 时行为不变（全列——向后兼容）；stdout 附「投影自 N」提示；data-pipelines.md 补读侧投影示例；readproj358 4 断言（投影 _columns=2/无 columns 全列 3/列不存在报错/列序按参数）；基线 3547→3551。
- 协作操作可追溯（mcp-sessions 快照含 ops 日志——filters/unlock 留痕）：mcp serve 加 opsLog 环形数组（最近 20 条 { ts, op, target }）；POST /mcp/sessions/filters 与 /unlock 成功时记入（404 失败不记——只有真实生效的操作留痕）；快照透传 ops[]（倒序——最新在前）；协作面板「最近操作」段（时间/操作/目标三列表格）；collaboration.md 补「操作可追溯」节；mcpops356 3 断言（404 不记/404 filters/快照可读）；基线 3544→3547。
（下一版攒着）

## [4.59.0] - 2026-11-21

### Added

- watch 面板数据集行数展示（351 rows 恒全表的 UI 消费端——监控语义完善）：有 chain 的监控条目行「N 次采样」旁加「· 数据集 M 行」（M=lastChainRun.stats 各列 count 取 max——无 window 时即全表行数；无 chain 条目保持原形态）；liveRefresh 与首渲两处同构（352 判据：动态字段与首渲不分裂）；dashsignal326 CDP 卡片等待改「轮询元素出现」（boot 慢时固定 sleep 不够——偶发 NO-EL 根修）；panelsmoke341 +2 断言（CDP 路径 + 降级路径各一）；基线 3543→3544。
- stats rows 恒全表（监控语义完善——总行数跨形态统一）：`{s.data.rows}` 恒为全表行数——复数形态此前恒 0（rows 只在单数分支赋值）、string 列分支不计行——修为**三形态统一**（单数/复数/string 均更新 rows=Max(当前, 列全表行数)；window 只裁 vals 不影响 rows）；MCP zerokit_stats 的 rows 返回同步统一；模板示例入 data-pipelines.md（`{s.data.rows}` 用法）；statstop345 6 断言（+rows 复数形态=6）+ mcpstatstool346 5 断言（+rows:3）；基线 3541→3543。
- 文档巡检第二季（331 先例延续——341-349 十轮积累后的全面体检）：①内链校验（docs/ 全部相对链接存在性——0 失效）；②**i18n whitelist 正则级审计**（1469 行逐行 re.compile 全仓试配——**真死 81 行清除**，1392 行保留；无-match 行用「去转义字面量子串」二次确认防误杀）；③平台判据落盘复核（341-349 新增 8 条全落盘——CDP 五条已有，**补「配置同步/工具面」四条**：restoreWatches 只写不读/恢复条目翻页误杀/ops 白名单与功能脱节/typecheck 假绿）；④活文档过时计数扫描（0 处——50/60 里程碑历史节保留）；docaudit350 4 断言；基线 3537→3541。
- v4.60.0 里程碑（第 60 个 minor——第二次整数关口）：v4-outlook「60 版本里程碑」节——十轮分层（烟测制度 341-343×3 / 数据消费 344-346×3 / 维护节奏 338-340+347×4）；**信号面五层全景定稿表**（写侧 306 / API 324-325 / UI 326+336 / 导航 327 / MCP 346——写→存→查→看→跳闭环全同源）；量化（断言→3533、文件→197、minor 60；烟测体系从无到有；判据遗产新增 ops 白名单同步/typecheck 本地化/CDP host 校验/降级一致性）；路线图复核（v5.0.0 三候选十轮内无真实诉求——「稳态不是等待态」再确认）；健康快照刷新（197 文件/3533 级/主题分布新值/348 轮标记）；v4snap323 与 v50milestone337 断言随刷新对齐（337 历史断言改锚 outlook 量化节不变文本——快照数字与断言解耦的 335 判据延续）；v60milestone348 4 断言；基线 3533→3537。
（下一版攒着）

## [4.58.0] - 2026-11-21

### Added

- MCP zerokit_stats 工具（zerocol-stats 的 MCP 面——AI 客户端可直接查数据集统计）：tools/list 加 zerokit_stats（file/column/ops 参数与 chain 内建步同构）；CallTool 分流调 builtinStats 导出函数（复用 345 统计逻辑——含 string top-frequency）；错误面与 chain-stats-* 同文案（缺参/列不存在/ops 非法）；**CLI cmdTools 同步加 zerokit_statsTool**（331 判据「CLI 与 server 同源」——二波① tools --plugin 断言抓出 builtinStatsTool 错进过滤分支——修为无条件分支才加入）；mcp-smoke serverPath 默认 src/mcp.ts（直接跑不传参不炸）；mcpstatstool346 4 断言（tools/list/统计返回/列不存在/缺参）；基线 3533→3530→3533（346 增 4 + mcp-smoke 修 −4+38→38）。
- stats top-frequency（数据消费端第三块——字符串列可统计了）：ops 加 "top"（出现次数最高值/次数/占比 top_value/top_count/top_ratio）；数值列 top=mode（最高频数值）；string 列带 top 合法（importZeroCol 解码 utf8——字节操作复用内核路径，341 判据兑现）；多列形态带 top 的 string 参与统计（315 的静默跳过收敛为分形态）；空列/单值列边界（null/占比 1.0）；**单数形态平铺+分组双写**（模板任取 stats.min 或 stats.列名.min——317 兼容不破坏）；ops 白名单含 top（旧 gate 报错的根因——白名单过滤把 top 丢掉致 opsHasTop=false）；statstop345 5 断言；基线 3524→3529。
- 信号面板周检（344 轮——dashboard 信号卡片数据链完整回归）：dashsignal326 升级双路径（本地 CDP 真渲染卡片：Chrome headless 起 ui server + dashboard 渲染 + dashSignalBody 元素级抓取；CI 降级源码断言补 2 与 CDP 同数——与 panelsmoke341 降级一致性模式同款）；活体验证市场安装计数（installs=1+last30d 数组）与执行热度 Top（gen×3）双端点数据真实进卡片；执行项跳转 openDetail 链路源码级固化；dashsignal326 7 断言（CDP 路径 6 + 降级 2）；基线 3522→3524。
- 面板烟测制度化（341/342 挖七 bug 后——真渲染验证进日常流程）：scripts/pre-push-smoke.sh（web/src 有改动才跑——panelsmoke 三面板 + cdp-smoke 12 面板两个真渲染验证；无改动秒跳过）；.git/hooks/pre-push 幂等安装（无 husky——exec 脚本）；CDP 判据五条落 platform-pitfalls（DevTools host 校验拒 127.0.0.1→localhost / target 类型漂移按 /devtools/page/ 挑 / 冷启动 20×800ms 重试+pkill 残实例 / 代理劫持回环删 proxy env / **降级一致性**——CI 降级断言数必须与本地 CDP 版同数否则基线拦截 3513<3517 实战）；smokeinst343 5 断言（脚本存在可执行/跳过路径/判据五条/panelsmoke 活体 7 断言）；基线 3517→3522。
- 341 遗留两已知问题清偿（watch 读回 + collab 深链——挖出三个更深的真 bug）：①**restoreWatches 定义了却从未被调用**（79 轮的 watch.json 持久化只写不读——重启页面监控全丢！接通进 load() boot 链）②**读回漏 chain/lastChainRun 字段**（295 写侧有读侧漏——补进 reg 条目重建）③**恢复条目被「翻页自动停」误杀**（boot 时无 detail 上下文 → 首轮 tick 即 stopWatch——加 __restored 首轮宽限标记）；collab 深链根因确认 = 341①（deps 未传）已随上轮修复消失；watch 面板**首渲行也带 ⛓/看统计/趋势段**（此前只有 liveRefresh 动态字段有——首渲与动态同构）；CDP 排障终章：Chrome 111+ 的 DevTools host 校验拒 127.0.0.1 → fetch URL 换 localhost（200+HTML 假响应的真相）；panelsmoke341 升级 7 断言全绿（三面板完整验证）；基线 3514→3517。
- 三面板运行时烟测（CDP 真渲染——首抓四个真 bug 全修）：panelsmoke341 起 ui server + headless Chrome CDP 抓 dashboard/watch/collab 三面板——**首跑即抓出四个潜伏真 bug**：①collab.js 工厂声明 deps 却没传参（showCollab 运行时 ReferenceError——311 轮以来 #/collab 从未真实渲染过）②dashboard 信号卡片点击绑定放在 renderSignal 函数外的 try 块顶层（body 局部变量引用——ReferenceError）③④panels.js renderList 的 deps 漏注入 perfStats 与 renderListInner（243 轮迁出遗漏——**每个全新环境首页都炸**「加载失败：perfStats」，老环境因缓存幸存）——四处全修后插件列表/信号卡片/双列表真实渲染验证通过；CDP 排障判据沉淀（代理劫持 127.0.0.1 fetch / chrome target 选 /devtools/page/ / 冷启动重试）；watch 写盘条目读回与 #/collab 深链时序留 342（已知问题记录）；panelsmoke341 4 断言；基线 3510→3514。
（下一版攒着）

## [4.50.0] - 2026-11-20

### Added

- v4.50.0 里程碑（第 50 个 minor——整数关口）：v4-outlook「50 版本里程碑」节——四层全景表（核心落地 288-300×13 / 深化收官 301-313×13 / 信号驱动×8 / 维护节奏×15，轮段+轮数+主线）；量化（断言→3506、文件→192、minor 50、指南 5 份、信号面五层）；**里程碑路线图定稿**（v4.5x 维护节奏三判据：月度例跑/积压清零/烟测年检；v5.0.0 触发条件三选一即启——「维护节奏」是稳态不是等待态）；判据遗产五条汇总（299/304/324+325/331/335）；健康快照刷新（192 文件/3506 级/主题分布新值/内建步含 stats 多列+window/路线图指针）；v4snap323 断言随刷新对齐；v50milestone337 4 断言；基线 3507→3510。
（下一版攒着）

## [4.49.0] - 2026-11-20

### Added

- 安装热度 30d 增量（market 面板对齐 watch/CLI 趋势——信号四层同构可视）：recordInstall 加 last30d（30 天内安装时间戳数组，超出裁剪；**同版重复装也记 ts**——趋势要真实频次，与 installs 幂等语义分离）；热度徽标附「+30d ↑M」增量（M=30 天内次数；无增量只显示累计；title 注明近 30 天次数）；旧数据兼容（无 last30d 字段 doctor/market-stats 读侧不炸——增量按 0 计）；/api/market-stats 透传 last30d；hot30d336 4 断言（同版两装 last30d=2 趋势记频次/旧形态兼容/透传/徽标增量）；基线 3502→3506。安装热度从「累计」到「累计+30d 方向」——与 watch 趋势、CLI --trend 同构。
（下一版攒着）

## [4.48.0] - 2026-11-20

### Added

- watch 面板趋势列（执行热度可视进监控视图——与 334 CLI --trend 对偶）：条目子行追加趋势段——samples[] 按时间戳分窗（本周 7d vs 上周 7-14d）采样次数对比，箭头 ↑+N / ↓-N / →持平；数据不足两周显示「数据积累中（N 天）」；与 ⛓ 徽标、「看统计」链接并列呈现不互斥（liveRefresh 与首渲两处同用 trendHtml——watchtrend335 逻辑手跑断言「本周 2 / 上周 1 → ↑+1」+ 5 断言）；基线 3497→3502。监控视图从「现在状态」到「趋势方向」。
（下一版攒着）

## [4.47.0] - 2026-11-20

### Added

- 执行热度周环比（stats --trend——趋势可见）：本周（7d）vs 上周（前 7d）分窗统计，每动作箭头标记 ↑+N / ↓-N / →持平，新入榜动作标「新」（top 8）；--trend 开关默认关（保持现有输出形态）；中途吞了 92 轮「最常用」行（334 插入 anchor 撞行）——**全量测试当场抓回已修**（guard 体系有效性实证）；trendstats334 3 断言（分窗输出/新标记/默认关）；基线 3494→3497。
- 11 月依赖卫生月度例跑（dep-hygiene 清单首跑——四步留痕）：步骤 1 dep-audit 四项全过；步骤 2 outdated 分拣（@types/node 26 与 typescript 7 维持观望——运行时/生态未跟）；**步骤 3 抓出 2 条 moderate 公告并当轮修复**（@hono/node-server 2.1.4→2.1.10 + hono 4.13.19——GHSA-qv5m-9pm6-hqp3 WebSocket ECONNRESET 崩溃 + GHSA-jpvv-r467-5p4w 路径绕过；传递依赖零直用，npm audit fix --omit=dev 安全升）——0 vulnerabilities；判据补丁：npm audit 必须 --registry=官方源（jlc 镜像 NOT_IMPLEMENTED）；步骤 4 历史表追加 11 月例跑行；monthlyaudit333 5 断言；基线 3489→3494。
- 桌面安装包烟测（v4.40.0 aarch64.dmg 实测——「下载→装→跑」路径首次验证的只读部分）：gh release 下载 dmg 到 /tmp → sha256 与 release digest 对齐（be0b0156…两侧一致）→ hdiutil 只读挂载 → app 结构核查全过（Info.plist dev.zerokit.desktop/4.40.0、MacOS 二进制 Mach-O arm64、Resources 内嵌 web/plugins/src/node_modules）→ detach 清理；烟测记录入 updater-readiness.md 附录（「实际安装+启动」留首个真实桌面用户——避免破坏本机环境）；dmgsmoke328 3 断言（资产命名判据/Info.plist 源/烟测记录在档）；基线 3485→3489。
- 依赖卫生巡检清单（维护节奏第二轮——例行巡检标准化）：docs/reference/dep-hygiene.md——月度巡检四步（dep-audit 基线 / npm outdated 三档处理【patch 直合、major 评估、停更留 issue】/ npm audit 公告 / dependabot 评论留评估结论）+ 判据四条（lockfile 一致 / 主版本先查引用面——329 sdk 1.8 一行兜底案例 / @types/node 跟运行时 / typescript 7 观望）+ 历史处理记录表；本轮实跑：sdk 1.8→1.11、tauri-cli 2.12.6 minor 直合，@types/node 26 与 typescript 7 观望；dephyg330 4 断言（活体审计全过/清单判据/历史记录/导航）；基线 3485→3485（文档轮断言数由守护测试自证）。
（下一版攒着）

## [4.40.0] - 2026-11-20

### Added

- v4.40.0 整点复盘（v4 线第 41 轮/第 40 个 minor——整数关口）：v4-outlook「40 版本整点复盘」节——三阶段弧线（主题排定 288-300 13 轮 / 深化收官 301-313 13 轮 / 真实信号驱动 306/314 起）；量化对照表（断言 3284→3481、测试 149→186、minor 0→40、内建步 2→4 件套+window/多列、指南 0→4、信号面 0→四层）；三大判据沉淀清单（299 Chrome 严格度语义炸弹 / 304 Windows file:// / 324+325 信号双面与单 try 绑架）；下阶段定调（三候选全部等真实诉求——不再主题内推演，日常转维护节奏）；v40review328 4 断言；基线 3477→3481。
（下一版攒着）

## [4.39.0] - 2026-11-20

### Added

- watch↔dashboard 信号导航（使用信号导航收口）：watch 面板条目加「看统计」链接（#/dashboard 直达首页信号卡片——监控→触发→结果→统计一条线点到底）；⛓ 徽标升级 span + hover title（title 属性带最近统计数字 max/avg/count——不挤行内；无统计时提示触发带 stats 的链路）；dashboard 信号卡片反向导航「去监控」（空态引导 + 卡片头双入口）；signav327 3 断言（入口/徽标 title/反向导航）；基线 3474→3477。监控到信号的导航双向往返。
（下一版攒着）

## [4.38.0] - 2026-11-20

### Added

- UI 首页使用信号卡片（信号第三面——双信号可视化收口）：dashboard tiles 下加「使用信号」卡片——左安装 top（🔥N 插件名）/ 右执行 top（×N 动作名 + 败次数）双列 grid；空态引导（「装一个插件/跑一次动作后这里会有数据」）；执行项点击跳动作详情（fetch /api/plugins 找 plugin+action 对调 openDetail——无缓存依赖，已卸载静默留原地）；30s 自动刷新 + 离开面板 clearInterval；顺带补 95 轮判据（td 空占位 ps-empty 也带 role=status——polish95 抓出）；6 条中文 whitelist 登记；dashsignal326 5 断言（双列/空态/跳转/刷新/双端点联测——安装 1 + 执行 gen×3 卡片可渲染）；基线 3469→3474。信号三面齐：写（306/审计）→ API（324/325）→ UI（326）。
（下一版攒着）

## [4.37.0] - 2026-11-20

### Added

- 动作执行热度 Top（信号第二面——「装了」不等于「在用」）：zkit stats --top N 参数化（92 轮「最常用」行升级，1-20 条；成功/失败分列已在耗时表）；doctor signal 扩展 executions 维度（总次数 + topAction「gen×3」形态）+ 人读行升级「使用信号：安装侧 · 执行 N 次（最常用 X）」；**修 signal 块单 try 绑架坑**（market-stats 缺失时 JSON.parse 抛错把执行数也归零——拆独立 try，实测坑）；GET /api/stats/top-actions?n=（UI 可消费；白名单+openapi；含 count/fail 分列）；topactions325 3 断言（stats --top 2 gen×3 排首 / doctor executions+topAction / 端点 total=4 top[0] count=3）；基线 3466→3469。
（下一版攒着）

## [4.36.0] - 2026-11-20

### Added

- 安装计数读侧消费（真实信号驱动第一轮——信号看得见）：doctor 报告加 signal 字段（plugins/totalInstalls/hasData——json 出口 + 人读行「N 个插件有安装记录（累计 M 次）」；空/缺是 info 级不算 error，提示 zkit plugin install 后会有数据）；UI 市场面板热度徽标独立化（未装插件也显示 🔥N——原先只在已装徽标内）；热度排序入口（面板头「🔥 按热度排」toggle 按钮 + renderEntries 排序链替换 entries 渲染链四点）；signalread324 6 断言（有/无数据两态 + exit 0 + json 字段 + 徽标独立 + 排序入口）；基线 3460→3466。306 写侧 → 324 读侧，安装计数闭环。
（下一版攒着）

## [4.35.0] - 2026-11-20

### Added

- v4 线健康快照（323 轮定盘星——真实信号驱动阶段前的横切收束）：docs/reference/v4-health-snapshot.md——技术基线指纹（181 文件级/基线以 assertion-baseline.json 为准/内建步 4 件套/组合拳 2 条/lint 9 线）；测试主题分布五档（内核 127/数据 18/协作 15/UI 11/稳定性 9——按文件名前缀自动归类）；v4 线 36 轮清单（288-323 轮号-版本-主题对照表）；**顺带发现并记录已知债务**：overview「已完成」清单自 v4 中期起插入守卫静默跳过（anchor find -1 → if 守卫跳过），轮次行只更新「最后更新」——快照文档承担轮次清单职责；**快照与精确断言数解耦**（写死数字会与 sync-counts 每轮 +1 形成追数死循环——首轮快照 3455→3460 三次追赶后改为「以 baseline 文件为准」表述）；v4snap323 5 断言；基线 3455→3460。
（下一版攒着）

## [4.34.0] - 2026-11-20

### Added

- 协作面组合拳回顾（与 321 数据组合拳对偶——六能力单场景串验）：collabcombo322 7 断言——① B 声明 filterTools 排除 sysinfo → A 调它被滤（filteredBroadcasts≥1 且 B 流无 sysinfo）→ A 调 demochain 命中（B 收 tool-call）；③ 1s 连调两次第二次被节流（dropped +1）且 presence joined 不受影响；② A 持慢写锁 1.5s → 快照 locks 含 holder → B busy-locked → A 完成释放（**299 判据复现**：mutate 需 mcp allow 授权才走到锁——测试先 allow）；④ 快照三块同刻互证（sessions≥2 + filtered≥1 + dropped≥1）；基线 3448→3455。协作六能力（广播/摘要/频控/过滤/锁/快照）单场景收官回归。
（下一版攒着）

## [4.33.0] - 2026-11-20

### Added

- 数据工作流组合拳回顾（315 多列 × 301 append × 320 window 三轮能力单一链路串验——收官回归）：combo321 4 断言——多列 append ×5（两列各 5 行）→ window=3 多列统计（value 3..5 / score 30..50 分组各自正确）→ **全表对照防假绿**（全表 min=1 ≠ 窗口 min=3——窗口没生效时对照即拆穿）→ 数据演进（再 3 次后 8 行、窗口滚动 value 6..8）；gen 动作用计数器文件产出递增序列（value=n, score=n×10——多列演进可控）；基线 3444→3448。数据工作流主题收官回归：增量各有测试 + 组合拳一条链。
（下一版攒着）

## [4.32.0] - 2026-11-20

### Added

- stats 窗口统计（window 最近 N 行——监控语义对齐）：params window（正整数；缺省=全表兼容不变）——每列 vals 取尾 N 行再算 min/max/avg/count；count 语义明确为窗口内行数（5 行 window=3 → count=3）；超行取全表（window=99 > 5 行 → count=5）；多列每列独立取尾（列长一致同窗）；dataflow consume-detail 加窗口扩展注释（不改默认行为）；plugin-spec/guide 同步；zerocolstats309 8 断言（+窗口取尾 1..5→min=3 max=5 count=3 / 超行取全 count=5 min=1）；基线 3442→3444。滚动窗口数据集 + 窗口统计——异常恢复后告警可复位。
（下一版攒着）

## [4.31.0] - 2026-11-20

### Added

- zerocol 内建步 Windows 路径守护（304 坑的系统性后验）：静态审查全绿——三内建步路径全 pathModule.join(DATA_DIR)（三种局部名形态、零手写斜杠拼接）；读写 JSON utf8 + 字符串写（二进制走 base64 不落原始字节）；解码全 LE 后缀（readBigInt64LE/readDoubleLE——Buffer API 级字节序保证平台无关）；web/ 零 /tmp 硬编码、test/ 临时目录全 os.tmpdir；**审查判据固化为 winpaths319 守护测试 5 断言**（join 形态合计/裸读/LE-BE 计数/web tmp/test tmp——任何回归本地即拦）；基线 3437→3442。结论：内建步文件操作无 Windows 隐患，CI 全绿的信任有了静态背书。
（下一版攒着）

## [4.30.0] - 2026-11-19

### Added

- 双指南进主路径（协作/数据指南的用户触达收尾）：START-HERE「六点五、跑起来之后：三条路」——跑动作（demochain.pipe-export）/ 搭数据管道（dataflow 实操 3+1）/ 接协作（mcp serve --broadcast）各带 5 分钟第一实操直达对应指南；overview 首屏路径注（账本入口指同一三步）；startpaths318 4 断言（路径表/实操真实性——引用插件都在 market/互链）；基线 3435→3437。新用户从「跑起来」到「搭管道/接协作」有显式路径。
（下一版攒着）

## [4.29.0] - 2026-11-19

### Added

- v4 全主题进度看板更新（301-316 十六轮复盘）：v4-outlook 深化收官表（候选 1×2 / 3×3 / 2 预检 / 4×1 对照轮次版本）；数据工作流全链贯通段（append/stats 多列/stats 可读化 + 310 端到端实测 + 内建步四件套齐）；协作面 UI 收官段（311 面板 + 312 操作化——四端观察窗）；当前剩余候选三条（opt-in 匿名上报 / 管道 DSL 进阶 / 桌面启用——各带触发条件）；v4board317 6 断言；基线 3427→3433。
（下一版攒着）

## [4.28.0] - 2026-11-19

### Added

- stats 摘要进 watch（指标越界可读化——数据消费端最后一块）：tick 钩子把 chain 结果的 data.stats（309 统计步产物）摘进 lastChainRun.stats；通知文案升级「数据变化 · value max=95 avg=48」人话摘要（尊重 notify 开关）；面板 ⛓ 徽标行内带最新统计（statsBrief max）；watch.json 持久化随 lastChainRun 整体落盘；watchstats316 4 断言（钩子/通知/徽标/持久化）；基线 3423→3427。watch 通知从「数据变了」到「变成多少」——指标越界告警的人话形态。
（下一版攒着）

## [4.27.0] - 2026-11-19

### Added

- builtin.zerocol-stats 多列支持（数据消费端再看一眼）：params columns（复数逗号分隔，优先于单数 column）——一次统计多列，结果 data.stats 按列名分组（{alias.data.stats.duration.min}）；**string 列策略分形态**：多列静默跳过（混列合法）/单数保持 309 明确报错（向后兼容）；单数 column 平铺形态不变（309 行为兼容）；dataflow consume-detail 改分组形态 + 多列扩展注释；plugin-spec/管道指南同步；zerocolstats309 6 断言（+多列分组/单数兼容——string 报错断言随分形态语义保留）；基线 3421→3423。
（下一版攒着）

## [4.26.0] - 2026-11-19

### Added

- dataflow 注释升级（活教材跟上新能力）：plugin.toml 头注释三种用法（手动跑 / watch 触发无人值守——触发管道填 dataflow.append-ts + 面板 ⛓ 徽标 / consume-detail 内置统计）；append-ts 注释补触发指引与 UI 读缓存 fresh 说明；consume-detail 注释补 stats 内建步第四件说明；zkit show dataflow 输出自检（闭环描述串起）；基线不变（纯注释）。
（下一版攒着）

## [4.25.0] - 2026-11-19

### Added

- 桌面 updater 就绪度评估（300 轮盘点候选 2 的零成本预检——冻结不动）：三件套核查——插件签名链 ✅（zkit keygen 干跑通过 + export 自动签名实测 demochain.toolpack 带 sig/keyId）、tauri.conf.json updater 段 ❌ 未启用（配置缺席非损坏）、release.yml 无 latest.json 步骤 ❌（tauri-action 已 pin 在位）；解除步骤清单四步（conf 三行 + Secrets 密钥 + tauri-action 自动产 latest.json + 双通道观察）+ 风险三条（密钥保管/单发 PR/插件签名与 updater 签名两套不混用）；docs/reference/updater-readiness.md 固化评估；updater313 6 断言（三件套/步骤/冻结不动/conf 现状确认/keygen 在位/导航）；基线 3415→3421。结论：解除成本约一轮，维持冻结等真实诉求。
（下一版攒着）

## [4.24.0] - 2026-11-19

### Added

- 协作面板操作化（311 只读面板补操作面）：mcp serve 加 POST /mcp/sessions/filters（session + filters 写回会话并刷快照——在线改订阅前缀立即生效）与 POST /mcp/sessions/unlock（管理员语义手动释放锁并刷快照）；UI server 双代理 POST（转发到 MCP_HTTP_PORT 的 mcp serve，默认 31800；token 用 MCP_HTTP_TOKEN env）+ openapi；collab.js 面板操作面——会话行过滤输入框（回车提交）、锁行「释放」按钮（成功即 refresh）、标题手动刷新按钮；collabops312 6 断言（双端点/代理透传活体：过滤编辑 200+ok、unlock 无锁 404 形态）；基线 3409→3415。协作面从「看」到「管」。
（下一版攒着）

## [4.23.0] - 2026-11-19

### Added

- UI 协作面板（collab，#面）：mcp serve 运行时快照落盘 HOME/mcp-runtime.json（会话建立/断连/锁变化/频控丢弃四处挂钩——Inner 全量写 + writeLocksSnapshot 模块级锁写，双进程解耦）；GET /api/mcp-sessions 代理端点（读快照，15s 心跳超时判 running:false——白名单+openapi）；web/collab.js 面板三块（在线会话表 clientId/连于/过滤、持锁表 tool/holder/since、频控计数 dropped/filtered）+ 三态渲染（未运行引导 zkit mcp serve --broadcast / 读取失败 / 运行中心跳）；#/collab 路由（applyHash + hashchange 双侧）+ 3s 轮询；collabpanel311 7 断言（端点/挂钩×5/三块三态/引导/路由/空态/伪造快照透传）；基线 3396→3409。协作面 UI 收官：CLI、MCP、桌面三端之外，浏览器也成为协作状态的一等观察窗。
（下一版攒着）

## [4.22.0] - 2026-11-19

### Added

- watch × dataflow 端到端闭环验证（定时积累实战定稿）：watchdfe2e310 6 断言——watch.json chain 持久化、UI server /api/run 真实执行 append-ts（**三次触发行数 0→3 实测**）、tick 钩子 lastChainRun 形态、指南 5b 节（dataflow 组合样例 + **/api/run 读缓存坑**：10s TTL 内 cacheHit 直回缓存，POST body 必须 fresh:true 才真跑）；**架构判据沉淀**：/api/*（runChainQuiet 的目标端点）在 zkit ui 的 server（startServer），mcp serve 只有 /mcp 面——watch 触发场景本就是 UI 起着的场景；UI token 随机生成注入页面（__TOKEN__ 替换），测试从首页 HTML 抠取；基线 3396→3402。
（下一版攒着）

## [4.21.0] - 2026-11-19

### Added

- builtin 统计步（dataflow consume-detail 的内置化——数据消费端补强）：use = "builtin.zerocol-stats"（plan 放行 + 执行特判，与 export/read 同模式）；params file + column + ops（min/max/avg/count 逗号分隔——非法 ops/string 列明确报错 chain-stats-*）；int/double 8B LE 解码复用 308 轮经验（列起点=前面 bytes 之和）；结果 data.stats.* 模板直取（{s.data.stats.min}）；dataflow consume-detail 重写为 stats 步（删手写解码 node 脚本）；plugin-spec stats 行 + 管道指南统计快捷方式节；zerocolstats309 4 断言 + dataflow308 断言随新文案更新；基线 3392→3396。
（下一版攒着）

## [4.20.0] - 2026-11-19

### Added

- dataflow 端到端实战插件（数据工作流五件套的组合示例）：gen-ts（产时间戳样本）→ append-ts（mode=append + rowsLimit=20 积累）→ consume-ts（read 汇总行数——**引 {back.data._rows} 不引 {agg.rows}**：导出统计行数与数据行数同名撞车，模板要从读步行数取）→ consume-detail（int 列 8B LE 解码参考实现——**列起点=前面各列 bytes 之和**）；market.json 登记（source=path:plugins/dataflow）；新插件入驻顺带更新 4 个计数断言测试（api164/authordx153 计数 13→14 + deps87/distro 因缺 source 修 market.json）；dataflow308 5 断言（5 次 append 5 行/汇总/明细/登记/指南注释）；基线 3387→3392。

## [4.19.0] - 2026-11-19

### Added

- 协作指南（协作面六步文档化收尾）：docs/guide/collaboration.md——接入五步（token/x-client-id/initialize/SSE）→ 广播载荷（tool-call/summary 脱敏分档真实样例）→ 过滤订阅（clientInfo.filterTools 前缀）→ 频率控制与静默窗口（config.toml 两键 + dropped/filtered 计数）→ 协作锁（busy-locked 结构化处理 + 退避策略 + 三路释放）→ 会话查询；plugin-spec / data-pipelines / platform-pitfalls 互链 + docs/README 导航；collabguide307 4 断言（五节/载荷形态/接入清单/互链）；基线 3383→3387。协作面六步全部有正式指南——外部客户端作者照单接入。

## [4.18.0] - 2026-11-19

### Added

- 市场安装计数（300 轮盘点候选 4 首项——真实使用信号）：~/.zerokit/market-stats.json（installs/lastInstallAt/lastVersion）；installFromMarket 成功即计数——**同版本重复装幂等不重复计**（版本变化才 +1）；uninstall 不减（历史累积语义）；zkit market list --by-installs 热度视图（跨集市降序）；GET /api/market-stats 端点（白名单+openapi）；UI market 面板已装徽标附 🔥N；marketstats306 5 断言（幂等/卸载不减/排序视图/端点/UI）；基线 3378→3383。议题池新陈代谢第一步：项目方从此看得到「用户装了什么、升级了几次」。

## [4.17.0] - 2026-11-19

### Added

- 平台差异判据手册（300 轮盘点候选 3 第三项，稳定性长跑③）：docs/reference/platform-pitfalls.md——Windows 五坑（file:// ESM/tmp/CRLF/路径分隔符/execFileSync 相对 cwd）+ Chrome 表（getter 误用/跨版本语法炸弹/固定 sleep）+ 防线三层（本地静态→本地全量→三平台 CI 唯一防线），每坑带判据/修复/战役对照（291/299/303/304）；web-strict-check 扩 RAW_DYN_IMPORT 线（动态 import(path.join…) Windows 炸弹静态可判——现库 0 处）；全量 test/*.mjs 的 /tmp 硬编码排查——4 处均无害（报错用例/字面量/mock/样例）不修记入手册；START-HERE + docs/README 判据索引；platformpit305 7 断言；基线 3371→3378。

## [4.16.0] - 2026-11-19

### Added

- perf 阈值机器自适应（300 轮盘点候选 3 第二项，稳定性长跑②）：perf-guard 先测本机基线（预热 3 次 JIT/文件缓存 + 取样 5 次取中位 b），阈值 = max(300 硬线, b×2.5)——健康机 b≈100ms 仍守 300 真回归；慢机/CI x86 b≈180-200 放宽到 450-500（机器差异不算回归，实测本机 load≈3 下基线 197→493 线全过）；load>3 抢占豁免保留（环境非代码）；报告行带基线/实测/阈值来源（「自适应 493ms（本机基线 197×2.5）」/「300ms 硬线」两态）；perfadaptive304 5 断言（基线采样/阈值公式/豁免保留/报告信息/活体不误伤）；基线 3366→3371。299 的粗豁免升级为精细自校准。

## [4.15.0] - 2026-11-19

### Added

- 跨浏览器语法差异巡检（300 轮盘点候选 3 第一项，稳定性长跑①）：全量扫 web/*.js 的 V8 严格度敏感模式（getter 误用当 setter / 语句位置裸解构赋值）——**当前 0 处残留**（299 轮已清 logs.js 重灾区）；**正本清源**：X.get(k) = v 是 MemberExpression 赋值——语法合法但语义错误（给 getter 返回的临时对象赋值，store 永不更新→静默失效；CI 的 SyntaxError 归因 logs.js 是模块级连锁，4 处 getter 误用是 0/12 面板的真因）；新增 scripts/web-strict-check.mjs（语义正则 .get(k) = 精确命中、成员赋值与比较不误报、注释行跳过——注入样本自证 exit≠0）；lint.sh 挂载新审计线（第九线）；webstrict303 5 断言（注入可抓/全量 0 处/logs 修复保持/cdp URL 捕获保持/lint 挂载）；基线 3361→3366。

## [4.14.0] - 2026-11-19

### Added

- 管道 DSL 指南（300 轮盘点候选 1 第二项，数据深化收尾②）：docs/guide/data-pipelines.md——chain 基础（params 传值/引用规则）→ pipe（stdout 直通 stdin）→ export（mode/rowsLimit/from 路径与类型）→ read（首行捷径/_rows/_all）→ watch 调度（触发管道配置）全链一图 + 每节可运行示例（全部来自 demochain 真实动作）+ 组合模式速查表四行（取数→变换→落盘 / 读回→回写 / 定时积累 / 读回再加工）；plugin-spec 互链 + docs/README 导航；pipedsl302 6 断言（五节齐全/实例引用/速查表/互链/导航/闭环可跑）；基线 3355→3361。数据深化收尾完成（300 轮盘点候选 1 两项全清）。

## [4.13.0] - 2026-11-19

### Added

- zerocol 多行导出（300 轮盘点候选 1 第一项，数据深化收尾①）：export 步 mode = "append"（默认 overwrite 保持现状）+ rowsLimit（默认 1000——**kebab 不过 PARAM_RE**，参数名用 camelCase）；append 实现——读旧文件按新列声明对齐合并（**行对齐补 null**：旧行在新列上占位——初版漏此导致旧行丢失，最小复现定位）；回报带 mode 与合并后行数；demochain pipe-append 示例（跑三次 3 行）；plugin-spec mode/rowsLimit 行；zerocolappend301 4 断言（append/上限截断/新列补空/回报）；292/294 回归全绿；基线 3351→3355。时序数据集成形：watch（295）触发 + append 积累 + read 端 _all 消费。

## [4.12.0] - 2026-11-19

### Added

- 第三百轮盘点（v4 深化收官 + 旅程 + 展望）：v4-outlook 深化阶段表（298 过滤订阅 + 299 协作锁——含 Chrome 158 暴露 247 轮笔误的战果记录；建议 2 待续）；三百轮旅程摘要（v3 287 轮 79 minor + v4 13 轮 12 minor；160 文件 3346 断言；发布链全自动 + 生态三链 + 双主题闭环）；下一百轮候选四条（数据深化收尾 M / 真实用户驱动按需 / 稳定性长跑——跨浏览器巡检+perf 自适应 / 议题池新陈代谢）；docs/README 三百轮锚点；round300 5 断言；基线 3346→3351。

## [4.11.0] - 2026-11-19

### Added

- 协作锁（297 复盘建议 1 第二项，v4 协作面深化）：coopLocks 模块级注册表（key → sid/clientId/since；--broadcast 开启才启用；read 不锁）；CallTool 授权闸前检查——同 key 已被他会话持有返回 busy-locked（含 holder clientId + since）+ 结构化 error；**修两个真缺陷**：①授权拒绝路径不释放锁（泄漏——299 排障定位：B busy 但 A 的 handler 从未进 runAction，链路工具未 allow 提前 return）②同 sid 重入不重置锁（SDK POST 重放）；释放三路：完成/失败 finally（闭包捕获 mySid——模块级 currentSid 被并发请求覆盖的坑）+ 授权拒绝 + DELETE 断连批量释放；sessions 端点带 locks 视图；mcplock299 8 断言（互斥/持锁/轮询释放/重试/read 并发/断连）；**perf-guard 加 load>3 降级豁免**（本机外部进程 45% CPU 抢占时冷启动 300-410ms 间歇红——CI 干净机仍守 300ms 真回归）；基线 3338→3346。

## [4.10.0] - 2026-11-15

### Added

- 广播过滤订阅（297 复盘建议 1 第一项，v4 协作面深化）：SessionEntry 加 filters（tool 名前缀集，空=全收）；客户端声明走 initialize params.clientInfo.filterTools（string[]——标准 MCP 握手参数内携带，无需扩展协议）；notifyOthers 发送前按 tool 名前缀匹配（不匹配跳过该会话）；presence 豁免（joined/left 永远全发）；filtered 单列计数进 /mcp/sessions（filteredBroadcasts）；bcastfilter298 4 断言（活体：B 声明只收 demochain → sysinfo 被滤、demochain 命中、filtered≥1、presence 不受影响）；基线 3334→3338。

## [4.9.0] - 2026-11-14

### Added

- v4 双主题阶段复盘（第 297 轮）：v4-outlook 加「v4 线进度」节——协作面 4/4（广播/presence/摘要/频控）+ 数据工作流 4/4（pipe/导出端/读取端/调度面）双表对照（步/轮/交付/版本 v4.1.0–v4.8.0）；下一阶段建议四条（协作深化 M：广播过滤订阅+协作锁 / 数据深化 M：zerocol 多行+管道 DSL 文档化 / 桌面冻结重审 S：首个桌面用户出现时插 / 新议题征集常开——298 轮起 1→2 交替）；docs/README 进度锚点；v4mid297 5 断言；基线 3329→3334。

## [4.8.0] - 2026-11-14

### Added

- 广播频率控制与静默窗口（v4 协作面第四步——防 watch+chain 高频刷屏）：节流（同 method 最小间隔 min-interval-ms 默认 2000——config [broadcast] 节；**presence 豁免**：joined/left 不占 tool-call 配额，开发中靠 gate 日志定位「A 的 join 占用配额致首个 tool-call 被拦」）；静默窗口 quiet = "22:00-07:00"（跨午夜窗口解析；窗口内非 presence 广播丢弃）；丢弃计数 dropped 进 /mcp/sessions（droppedBroadcasts 字段）；zkit mcp sessions 显示「频率控制丢弃 N 条 + 可调提示」；readBroadcastConfig 最小 TOML 解析；broadcastthrottle296 4 断言（活体 500ms 节流只广播 1 次 + dropped≥1 + 窗口/豁免源码面）；修复过程顺带回归验证 289/290/293 全绿；基线 3325→3329。

## [4.7.0] - 2026-11-14

### Added

- watch 触发 chain 管道（v4 数据工作流调度面——无人值守数据流）：watch 配置加 chain 字段（详情页 watch 表单「触发管道」输入 插件.动作；reg 条目与 persistWatch 均持久化 chain + lastChainRun）；浏览器 tick 引擎——采样后数据变化且声明 chain → runChainQuiet 静默执行（/api/run 同款信封 token 头）；lastChainRun 记录 ok/ts/key/err；UI watch 面板徽标（⛓ chain 名 + ✓/✗/待触发三态）；恢复侧（GET /api/watch）带 chain；watchchain295 5 断言；基线 3320→3325。「指标越界→自动跑管道→落盘新 zerocol」调度闭环成形。

## [4.6.0] - 2026-11-14

### Added

- zerocol 读回 chain step（v4 数据工作流第三步——读取端闭环）：内建伪引用 use = "builtin.zerocol-read"（plan 放行 + 执行特判）；params file（data_dir 下的 zerocol 文件）；importZeroCol 读回 → data 带全列首行捷径（{alias.data.value} 直接取）+ _rows/_columns/_all/_file 元数据；错误两态明确（chain-read-missing 提示先跑 export 生成 / chain-read-bad-format 含 JSON 与列解码两层）；demochain pipe-roundtrip 示例（read → export 回写，**往返 checksum 全等实测**——开发中发现并修正 from 路径漏 .data 层）；plugin-spec 读回步行；zerocolread294 4 断言；基线 3316→3320。数据跨 run 流转成形：昨天的导出今天的管道源。

## [4.5.0] - 2026-11-14

### Added

- 广播内容增强——结果摘要下发（v4 协作面第三步）：tool-call 广播载荷升级 { type, tool, ok, ms, summary }——summary 先过 maskSensitive 脱敏再分档（≤4KB 紧凑 JSON 全量直放；>4KB 走 { _truncated, head: 600 字首段, fields: fieldStats }——与 MCP 响应同款 48 轮策略复用 summarizeJson）；观察者在 SSE 流直接看到执行结果（value=21 级别），大结果 token 友好不发全文；demochain gen 描述补广播演示注记；broadcastsummary293 5 断言（载荷结构/小结果全量含 value/大结果分档实现/实收 summary）；基线 3311→3316。

## [4.4.0] - 2026-11-14

### Added

- zerocol 导出 chain step 化（v4 数据工作流第二步——管道末端原语）：内建伪引用 use = "builtin.zerocol-export"（无需真实插件动作；plan 静态校验放行 + 执行循环特判）；params file（落 data_dir）+ columns（name/type/from 取值路径——dots 寻址到前步 alias.data.字段 或 alias.stdout）；导出结果回报路径与行列数（data: path/rows/columns）；**修依赖收集真缺陷**：builtin 伪引用曾被当插件依赖致 doctor 报「缺少插件依赖：builtin」——collectDeps 跳过 builtin.*；demochain pipe-export 示例（gen 21 → pipe 计数 → zerocol 落盘 2 列）；plugin-spec 导出步行；zerocolstep292 6 断言；基线 3305→3311。数据工作流闭环成形：取数→pipe 变换→zerocol 落盘。

## [4.3.0] - 2026-11-14

### Added

- chain pipe 管道原语（v4 主题②「数据工作流」起步）：ChainStep 加 pipe = true（清单语法 + parseChainSteps 解析）；RunOptions.stdinData → execArgv stdio pipe（写入后 end——下游读 EOF 即处理完）；chain 执行循环 pipe 步拿上一步 stdout 作 stdin（无上一步输出空串）；审计成功 reason 标注 pipe 步数（chain-ok (N pipe 步)）；错误传播沿用既有链停语义（断在第 N 步，后续不执行——291④ 实测 SHOULD-NOT-RUN 未出现）；demochain 加 pipe-count 示例（gen 14 字符 → count-stdin 数回 14）；plugin-spec pipe 行；chainpipe291 6 断言；基线 3299→3305。

## [4.2.0] - 2026-11-13

### Added

- 协作状态同步 presence（v4 协作面第二步）：会话加入广播（initialize 成功后其余会话收 session-joined 含 clientId）；会话离开广播（DELETE 后 session-left）；GET /mcp/sessions 在线清单（token 同面鉴权；clientId/connectedAt/sid 尾段——sid 全段不泄）；zkit mcp sessions --http [端口] CLI 查询（需 ZEROKIT_TOKEN 同 serve）；presence 广播同走 fromSid 排除与工具广播共用风暴防护；mcppresence290 6 断言（加入/离开/清单两态/CLI/风暴自排除）；289 测试断言适配 290 代码形态（hook 调用点 1→3）；基线 3293→3299。

## [4.1.0] - 2026-11-13

### Added

- 多客户端会话广播（v4 主题①「远程协作面」起步）：serveHttp 会话表升级（SessionEntry 带 clientId/connectedAt）；tools/call 成功后其余会话收通用通知（sendLoggingMessage 路由——SDK Server 无公有 sendNotification，280 轮的特化方法经验推广；logging 能力声明）；**修复 277 轮遗留真 bug：每会话独立 server 实例**（SDK Server 单 transport 设计——复用 connect 会踢掉前一连接，双客户端实测暴露，此前单客户端测试从未触发）；广播风暴防护（hook 单点 + fromSid 排除自身）；--broadcast 开关默认关（ZEROKIT_BROADCAST env 等价）；DELETE 断连清出；mcpbroadcast289 9 断言（双客户端活体实收/风暴计数=1）；回归三件套 277/280/289 全绿；基线 3284→3293。

## [4.0.0] - 2026-11-13

### Added

- **v4.0.0 起航**——v3 线（v3.1.0–v3.79.0，79 个 minor）收束，v4 线开线。切换前体检全绿（3284 断言基线 / 契约快道 776ms / 八审计 lint / 284 清债三条前置完成）。v4 主题（自 v4-outlook 议题池，按 272 对账 + 284 复盘排定）：① 远程协作面（MCP 远程化已就绪为底座——多客户端共享工作台）；② 数据工作流（watch 聚合/结构化 diff/zerocol 导出三件套为底座——管道化编排）；③ 桌面增强（冻结解除条件：出现真实桌面用户诉求）。技术基线：测试 149 文件 3284 断言、发布链手册化、契约双快道、签名链就绪。

## [3.79.0] - 2026-11-13

### Added

- 发布链操作手册（284 复盘清债③）：docs/reference/release-runbook.md——标准五步（feature/prep/release+tag/资产/收尾，逐条命令与预期）；事故分类处置表三张（网络类：DNS 瞬态/CDN 504/registry；CI 类：cdp flake/断言数下降【270 型结构性丢失】/跨平台差/总览异常/rerun running；发布类：draft 422 顺序/资产陈旧/30 分钟不齐/poll 卡 pending）——全部 284 轮以来实录判据；幂等重入三则（--failed 先确认瞬态、draft=false 先于 edit、tag 删再推）；271 基线联动（≥ 基线 / --force 显式降）；docs/README 导航；runbook287 8 断言防漂移；基线 3276→3284。

## [3.78.0] - 2026-11-13

### Added

- 契约测试快道（284 复盘清债②）：scripts/contract.sh + npm run contract——结构契约类单独秒级入口（openapicontract279 API 契约 8 断言 + domain-faces 注入面契约 18 断言连跑，实测 760ms vs 全量 ~10min——契约破坏反馈距离从「PR CI」缩到「即改即验」）；CONTRIBUTING/CLAUDE.md 开发流程提及（改 server API 面 / web api() 调用 / 域文件注入面后先跑）。

## [3.77.0] - 2026-11-13

### Added

- 导出 v2 列式 zerocol（284 复盘清债①；parquet 需 wasm 违零依赖约束——设计等价替代）：src/core/arrowIpc.ts——exportZeroCol/importZeroCol 纯函数（int 8B LE / double 8B LE / string 偏移表+utf8【多 string 列支持：columns[].bytes 元数据】；8 字节对齐；sha256 校验和）；格式透明（JSON 信封 + base64 列段——任何语言 20 行读回）；zkit data export --zerocol <history|audit>（history: ts/plugin/action/exitCode；audit: ts/plugin/risk/decision）；zerocol285 5 断言（四列 roundtrip 含中文空串/空表/校验和稳定/Σbytes=数据长度自洽/CLI 导出）；基线 3271→3276。方向 4「数据分析」3/3 全清。

## [3.76.0] - 2026-11-13

### Added

- v4 对账复盘（三方向收官 + 启动评估）：v4-outlook 完成度表终态更新——**五大方向 100%**（274/275 轮成果原表漏计本轮修正；桌面维持冻结）；272→284 十二轮执行回顾（新模块 6/新命令 7/协议文档 2/基线 +77/十二个 minor）；v3 负债清点（240 轮判据重跑：app.js 9677 行稳态【拆分系列后核心+胶水】/测试多层/issue 清零——无阻塞级债）；**v4 启动评估 GO** + 首轮清债建议三条（parquet 收尾/契约快道/发布链手册）；docs/README 锚点更新。

## [3.75.0] - 2026-11-13

### Added

- 脚手架→发布通道（生态链第三步，281+282 后继）：zkit plugin publish-check <目录>——发布前组合检查（清单可加载【loadPlugin 全解析】/动作 risk/版本语义化/签名密钥存在/market index 干跑 buildIndex 不落盘）+ 汇总行（硬伤 exit 1 + 修复指引）；publish-ready 通过后打印「发布通道三步」指引（签名密钥状态——有 ✓ 无提示 keygen；zkit market index 生成命令含目录；zkit plugin export；market.json 提交 git → 用户 market add）；market-protocol.md 发布通道节（new→publish-check→add→publish-ready→keygen→index→export 七命令一条龙）；publish283 3 断言；基线 3268→3271。

## [3.74.0] - 2026-11-13

### Added

- 插件签名链起步——ed25519 最小实现（生态链第二步，281 公开化后继）：src/core/pluginSign.ts（零依赖 Node 内置 crypto）——keygen（密钥对落 ~/.zerokit/keys/ 0600；keyId=SPKI DER sha256 前 16hex 指纹）；canonicalJson 规范串（键排序无空格——签验两侧一致）；signPayload/verifyPayload；.toolpack export 自动签名（有私钥时 sig 段：algo/keyId/sig，不入被签 payload 防自指）；import 强校验（包带 sig 且本机 keys/ 有对应公钥→篡改拒绝；无 sig/无公钥=原行为兼容）；zkit keygen 命令；market-protocol.md 签名节；pluginsign282 8 断言（keygen/纯函数签验/篡改 false/端到端 export 带签/篡改拒/无 sig 兼容）；基线 3260→3268。

## [3.73.0] - 2026-11-13

### Added

- market 安装源协议公开化（272 对账建议 2 生态链第一步）：docs/reference/market-protocol.md——v1 完整规范（源清单格式/字段语义表/校验规则/生成与注册命令/协议演进约定：小改不动版本、破坏性升大版本）；MarketIndex 加 protocol 字段（缺省=1）；lint 新规则（protocol 必须正整数；比本机新的大版本明确拒绝并提示升级——老客户端不会装错新源）；docs 导航接入；marketproto281 8 断言（lint 三态 / 第三方源端到端 add→list→install --yes→run / protocol=99 源被拒）；基线 3252→3260。

## [3.72.0] - 2026-11-13

### Added

- MCP 资源订阅——变更推送（272 对账 S 第四条收尾，277 远程化解锁长连接面）：capabilities.resources 开 subscribe+listChanged；Subscribe/UnsubscribeRequestSchema handler（订阅集 + 版本计数 resourceVersions）；工具执行成功后 bump——逐订阅 uri sendResourceUpdated（notifications/resources/updated）；GET SSE 长连接打开（277 留的 405 按计划开通——需先 POST initialize 建会话，SDK handleRequest 托管 SSE 流）；mcpsubscribe280 9 断言（活体：initialize 含 subscribe / SSE 200 event-stream / resources/subscribe / 工具执行后真实收到 updated 推送）；基线 3243→3252。

## [3.71.0] - 2026-11-13

### Added

- OpenAPI 契约测试（272 对账 M 第二条）：openapicontract279 五面断言——①API_METHODS↔API_SPEC 端点集一致；②活体 405/404 诚实性；③④UI 调用面采集（web/ 全源码 api() 提取，静态+模板前缀）无漂移；⑤契约 POST 均有 UI 使用（server-internal 白名单）。**契约测试抓出三处真漂移当场修复**：/api/chat/state 与 /api/cache/prune 两端点 UI 在调但 server 无实现（补实现+登记）；API_SPEC 累积缺 34 端点登记（164 轮后新增未同步——按方法表批量补登，活体 paths 25→59）；未知 /api/* 此前落 SPA fallback 返回 200（不诚实——改真 404）。基线 3235→3243。

## [3.70.0] - 2026-11-13

### Added

- 结果历史结构化 diff（272 对账 M 第一条·用户可见价值最高）：src/core/structuredDiff.ts 纯函数——字段级三分类（added/removed/changed，点路径寻址 x.y.z.w）；数组索引对齐（长度差进 added/removed）；嵌套递归深度上限 8（防炸）；deepEqual 同构零 diff；zkit diff <插件.动作>（本次 run vs 上一缓存结果——只支持 read 动作【观测面对比不碰 mutate】；首次无缓存提示、对比后自动更新缓存为下次的「上一值」；--json 机读含 summary+entries）；129 轮文本对比的字段级升级；structurediff278 7 断言；基线 3228→3235。

## [3.69.0] - 2026-11-13

### Added

- MCP 远程化正式接入——zkit mcp serve --http [端口] [--host 地址]（276 spike 结论的落地）：serve() 拆分（buildMcpServer 独立构造，setRequestHandler 全复用，stdio 路径零变化）；serveHttp（spike 会话复用模式——按 mcp-session-id 头取回 transport，首请求建实例 connect 一次）；token 鉴权（进程内随机 48hex 打印 stderr 供复制，ZEROKIT_TOKEN env 可注入——UI token 是页面注入的跨进程不同源，故独立生成；无头/错头 401 带 hint）；默认 127.0.0.1（防火墙友好，远程暴露用户自己 --host）；GET 405（276 spike 决定不维持 SSE 长连）；spike 报告加「已落地」标注；mcphttp277 6 断言（活体端到端：错 token 401 / initialize 200 拿 sid / 会话复用 tools/list 含 zerokit_welcome）；基线 3222→3228。

## [3.68.0] - 2026-11-13

### Added

- MCP 远程化 spike（272 对账建议第 3 条落地，探水深不做接入）：**结论 GO、工作量 L→M**——SDK 1.32.2（当前 latest）已带 StreamableHTTPServerTransport，零包升级；spike 实测三步全通（initialize 200 拿 session-id / tools/list 含 echo / tools/call 返回结果）；**关键坑：transport 会话复用**（每请求新建实例丢会话态报 Server not initialized——按 mcp-session-id 头复用后全通）；docs/debt/mcp-remote-spike.md（传输支持面三行表/serve() 拆分点/破坏面为零/防火墙与 token 鉴权注意/复现要点）；v4-outlook 条目更新（L→M + spike 互链）；mcpspike276 4 断言；基线 3218→3222。

## [3.67.0] - 2026-11-13

### Added

- 审计日志外部投递 webhook（272 对账 S 第三条）：src/core/auditHook.ts——auditWebhookConfig（config.toml [audit] webhook/headers 最小 TOML 节解析；坏配置静默关）；deliverAudit fire-and-forget POST（2s 超时 AbortController，失败不抛不重试）；auditDrain（CLI 退出前排空在途投递上限 2.5s——33 轮「审计后立刻 exit」教训的异步版，CLI 短命进程 fetch 会被带走，手动验证三次空收件后定位）；失败环形缓冲（内存最近 20 条）；zkit audit --failures 视图；audit() 单入口挂钩（无配置零行为）；auditwebhook275 6 断言（含端到端 receiver 实收）；基线 3212→3218。

## [3.66.0] - 2026-11-13

### Added

- plugin.toml JSON Schema 化（272 对账 S 第二条）：docs/schema/plugin-manifest.schema.json（draft-07，六节全覆盖 plugin/action/param/service/setting/requires；5.3KB）；枚举约束（risk 三值/encoding 六值含 gbk/runtime 三模式/output 六类型）；模式约束（id ^[a-z0-9][a-z0-9._-]{0,63}$、param name ^[a-zA-Z_]、port 1-65535、healthCheck http/tcp pattern）；zkit plugin schema 命令（打印路径 + VS Code Even Better TOML / taplo CLI 接线说明）；plugin-spec 头部互链；tomlschema274 7 断言（quick/clipboard/sysinfo 三清单可满足性）；基线 3205→3212。

## [3.65.0] - 2026-11-13

### Added

- watch 采样窗口聚合（结果数据分析方向起步，272 轮对账 S 第一条）：src/core/watchStats.ts 纯函数——aggregateWindow（min/max/avg/count/first/last；数值提取 numericOf：裸数值/对象首数值字段，失败与非数值跳过）+ windowStats 多窗分组 + DEFAULT_WINDOWS（5m/1h/24h）；zkit watch stats <插件.动作>（不抢顶层 stats——那是历史统计 46/92/120 轮，最初误抢致 cli120/cli46/hist92/ops 四文件 10 断言红，守住后改 watch 子命令族）；zerokit://watch 资源每监控附 stats（MCP 面同步受益）；空样本/全非数值全 null 不抛；watchstats273-smoke 7 断言；基线自动抬升 3198→3205。

## [3.64.0] - 2026-11-13

### Added

- v4 展望全条目对账（第 272 轮盘点）：完成度统计表（六方向：服务编排 100% / MCP 深化 50% / 插件生态 33% / 数据分析·契约·桌面 0%——高中优先级合计 46%）；未动条目评估（14 条各标 S/M/L 工作量+依赖关系——4 条 S 可即起步：watch 聚合/plugin.toml JSON Schema/审计 webhook 投递）；「下一阶段建议」五条（S 先清、生态链最长宜早启、MCP 远程化 spike、M 条目按用户可见价值排序、桌面冻结）；docs/README 对账锚点。

## [3.63.0] - 2026-11-13

### Added

- 断言数回归护栏——270 轮险情判据进 CI：scripts/assertion-baseline.json 基线入库（3198）；test-all 末尾守卫（总数 < 基线且全绿 → exit 1 + 事故型提示「全绿但计数降 = 结构性丢失，参考 270 轮重写吞分支」——skip 不 fail 只有计数会说话）；sync-counts 三路径（计数上升自动抬基线 / 下降不自动提示「删测试须 --force」/ --force 显式降）；assertbaseline271-smoke 守卫自证 4 断言；maintenance-patterns 事故判据条目。修复 sync 写基线时 string 类型泄漏（JSON 数字断言被写成 "3197"——Number() 包一层，守卫 Number.isFinite 拦住）。

## [3.62.0] - 2026-11-12

### Added

- 插件脚手架增强——服务示例节与 MCP probe 指引（插件生态起步）：zkit plugin new --with-service（ScaffoldOptions.withService → [[service]] demo 节含 healthCheck 示范 261-263 轮体系，port 39410）；脚手架 README 开发码块与清单注释各补一行 zkit mcp probe <id>__hello（255 轮探针——新作者第一次就接触 MCP 面验证法）；用法表更新；svcdeps261 +3 断言。

## [3.61.0] - 2026-11-12

### Added

- 守护面板操作化——UI 启停 daemon（267 看 + 268 CLI 管后的「UI 动」）：startWatchDaemon/stopWatchDaemon 助手抽到 services.ts（CLI 与 /api 同源防漂移）；/api/services/watch POST {action: start|stop}（start=daemon 同款活 pid 拒绝；stop=SIGTERM 4s→SIGKILL 幂等）；启动参数固定面板缺省（30s/3/30s——一键不做表单）；UI 守护区「▶ 启动守护」/「■ 停止」（confirm 守卫）+ 操作后 showServices 即时刷新；审计 caller=ui；webui +2 断言。端到端实测：start pid=30839 → 状态 running:true → 重复启动拒绝「已在运行」→ stop ✓。

## [3.60.0] - 2026-11-12

### Added

- 守护后台化——zkit service watch --daemon（266-267 守护体系的「终端一关守护就没」补全）：--daemon 脱离终端常驻（detached 自我重入同参去 --daemon，日志 ~/.zerokit/logs/service-watch.log）；重复启动拒绝（init 前状态文件 pid 存活校验）；--status 查询（pid+时长+最近动作；残留文件显示「未运行（残留 pid=N）」）；--stop 干净停（SIGTERM 等 4s 超时 SIGKILL；未运行幂等「无需停止」）；前台模式 Ctrl+C 语义不变（266 轮行为保留）；svcdeps261 +4 断言（daemon 启动/拒绝重复/status/stop 幂等）；service-orchestration.md 后台化节。

## [3.59.0] - 2026-11-12

### Added

- 守护可视化——watch 状态面板与健康历史（266 轮 CLI 守护的 UI 对位）：~/.zerokit/service-watch.json 状态文件（pid/startedAt/actions 环形日志最近 50 条；同进程续写、异进程覆盖；写前 ensureDirs——修一个目录不存在时 ENOENT 被 catch 吞的真缺陷）；zkit service watch 启动时 init、重启动作时追加；/api/services/watch GET（pid 存活校验——process.kill(pid,0)，残留文件不算在跑）；#/services 面板「守护」区（PID+运行时长+最近 5 条动作：⟳ key ×streak ✓/✗ +退避秒）；I18N 五键；svcdeps261 +3 断言。

## [3.58.0] - 2026-11-12

### Added

- 服务运行时守护——unhealthy 自动重启与退避（服务编排体系续）：zkit service watch [--interval 30s] [--threshold 3] [--backoff-base 30s] 前台循环；只守护「声明 healthCheck 且运行中」的服务（停着的归用户）；连续 threshold 次 unhealthy → 重启走 up 链（依赖先行）；watchCycle/watchBackoffMs 纯函数（指数退避 base×2^(n-1) 封顶 10min，恢复即复位）；Ctrl+C 干净退出（停探测不杀服务）；审计 caller=service-watch；svcdeps261 +3 断言；service-orchestration.md 守护节。

## [3.57.0] - 2026-11-12

### Added

- 服务编排收官——拓扑视图与体系文档（261-265 五轮弧线）：#/services 面板「拓扑」tab（依赖树缩进渲染 + 健康/缺失/环徽标；孤立服务单独分组；环组标红）；docs/reference/service-orchestration.md（四步弧线对照表/声明语法/语义边界七条/三层防线/维护规则五层同步）；v4-outlook 服务编排销项（三项核心全完成）；docs 导航接入；webui +2 断言。

## [3.56.0] - 2026-11-12

### Added

- 服务编排第四步——批量停止与依赖关停顺序 zkit service down：topoStopOrder（topoStart 的逆——本服务最先停、依赖最后）；globalStopOrder（全服务图入度剥离——无依赖先停、被依赖最多的最后；环残余收敛尾部）；zkit service down [插件.服务|--all]（逆序依次 stopService，未运行幂等跳过「=」）；/api/services/down POST（UI ⛓ 依赖关停按钮对位，confirm 守卫）；svcdeps261 +3 断言（逆序/幂等/全局序）。

## [3.55.0] - 2026-11-12

### Added

- 服务健康探针声明与状态页集成（服务编排第三步）：Service.healthCheck?: { http?; tcp? }（http 期望 2xx、tcp 期望可连——fetch/AbortSignal + net.connect 短超时 2.5s）；probeHealth 纯函数（探针异常/超时/拒绝全算未通过）；/api/services 对声明探针的服务真实探测（running 细分 healthy/unhealthy/stopped）；UI 三态徽标（✓ healthy / ⚠ unhealthy）；doctor 集成 healthCheck 声明校验（http/tcp 二选一、URL 形态、host:port 形态——warning 级）；plugin-spec healthCheck 行；svcdeps261 +3 断言。

## [3.54.0] - 2026-11-12

### Added

- 服务编排第二步——依赖拓扑排序与批量启动 zkit service up：topoStartOrder 纯函数（沿 requires DFS 后序收集启动链/环边跳过不阻断/本服务排最后）；zkit service up 子命令（拓扑序依次 startService，已在运行幂等跳过「=」，链中失败即停——后面的没有意义）；/api/services/up POST（UI ⛓ 依赖启动按钮对位，汇总 results + cycleSkipped）；环容错修正（path 命中优先于 seen——DFS 已收集的祖先在 seen 里但仍是环边）；svcdeps261 +3 断言（拓扑序/环容错/up 幂等）。

## [3.53.0] - 2026-11-12

### Added

- 服务依赖图——[[service]] requires 声明与启动顺序（v4 展望服务编排第一步）：Service 接口加 requires?: string[]（本插件 id 或 插件.服务 跨插件）；serviceDeps() 纯函数（解析/缺失检出/循环检测限深 16）；startService 依赖前检——存在但未运行的依赖拒绝启动并指名（缺失依赖是清单错误归 doctor/面板管，不拦启动）；/api/services 响应带 requires/depMissing/depCycle；UI 面板依赖行（缺依赖 ⚠ / 环 ⟳ 标红）；plugin-spec.md requires 行；svcdeps261-smoke 新文件 4 断言。

## [3.52.0] - 2026-11-12

### Added

- MCP 探针体系收官文档（255-259 五轮体系单一参考）：docs/reference/mcp-probe.md——四入口清单（Web 直调/schema、#/mcp 面板、CLI probe）/五支撑端点/三使用场景（插件作者核对 schema、集成排障、CI 验证）/与 dry-run 边界表（probe 执行 vs dry-run 只看）/审计来源/三层防线 MCP 特化；v4-outlook MCP 深化条目销项（已完成探针体系+审计回流，剩余远程 MCP 与资源订阅）；docs 导航接入。

## [3.51.0] - 2026-11-12

### Added

- MCP 探针 CLI 面——zkit mcp probe（255-258 UI 三面的 CLI 对位）：不起 MCP 进程直调工具（插件__动作；--params '{}' 传参；--json 机读）；--schema 打印 inputSchema（256 轮 GET 的 CLI 对位）；错误三态同款（not-found/bad-params/not-authorized）；审计 caller=mcp-probe；用法表登记。MCP 深化五步弧线完成（255-259）：UI 直调→schema 预览→工具面板→资源面板→CLI probe——四面（CLI/启动器/MCP/桌面壳）现在都能不拉起 MCP server 核对工具面。

## [3.50.0] - 2026-11-11

### Added

- MCP 资源面板——zerokit:// 七资源 UI 化（MCP 深化第四步）：/api/mcp-resources GET（resources/list 同构清单）+ /api/mcp-resource?uri= 单资源读取（plugins/health/runs/audit/watch/timers 六实现，{key} 模板示例填充）；UI #/mcp 面板加「资源」tab（行点击展开 JSON——模型可读快照一屏核对）；OpenAPI 登记；I18N 四键；webui +2 断言；顺手修一个 ps-empty 漏 role=status 的 a11y 回归。

## [3.49.0] - 2026-11-11

### Added

- MCP 工具清单面板——tools/list UI 化（MCP 深化第三步）：/api/mcp-tools GET（name/title/inputSchema/annotations 全量——与 MCP tools/list 同构，52 工具实测）；UI #/mcp 面板（工具表：名称/插件·动作/风险/readOnly-destructive hints）；行点击展开 inputSchema + 「直调」按钮（串起 255/256 两轮——面板内完成看 schema→调→核 _meta 全链路）；命令面板「🔌 MCP 工具清单」入口；I18N 九键 zh/en；OpenAPI 登记；webui +2 断言。

## [3.48.0] - 2026-11-11

### Added

- MCP 探针工具清单联动——inputSchema 预览（MCP 深化第二步）：/api/mcp-probe GET（tool=插件__动作 → inputSchema/插件元数据/动作风险机读——toJsonSchema 复用）；UI 动作详情页「inputSchema」折叠按钮（模型实际看到的 JSON Schema——min/max/pattern/enum 透传核对，215 轮字段一屏可见）；未知工具 -32602 透传；OpenAPI 登记；webui +2 断言。

## [3.47.0] - 2026-11-11

### Added

- MCP 工具直调探针（v4 展望 MCP 深化第一步）：server /api/mcp-probe POST——进程内走 runner、MCP 信封语义响应（jsonrpc 2.0/content blocks/_meta/isError；错误透传 tool-not-found/bad-params/not-authorized 三态）；UI 动作详情页「MCP 调用」按钮（tools/call 语义直调、结果含 _meta 元数据）；授权策略同款（只读放行、副作用须 mcp allow）；Caller 类型扩展 mcp-probe 审计来源；OpenAPI 登记；webui +3 断言。

## [3.46.0] - 2026-11-11

### Added

- 三层防线文档化（拆分系列最终判据汇编）：app-split-plan 补篇——职责矩阵（L1 静态断言查文本 / L2 注入面契约查结构 / L3 CDP 运行时查行为，各层天然漏什么、为什么需要下一层）；各层抓出的真缺陷记录（L3 抓 26 处含九轮潜伏、L2 抓 251 轮漏网之鱼、L1 三行秒级回归不可替代）；通用化模板（双侧约定→L2、组合爆炸→L3、其余 L1）；一句话判据「存在性断言永远不能证明可达性」。v4 及后续大型重构的验收模板。

## [3.45.0] - 2026-11-11

### Added

- 域文件注入面契约静态断言（251 轮缺口类别的第二道防线）：test/domain-faces-smoke.mjs——括号平衡解析双侧键集（域文件解构键 ⊆ app 注入对象键，9 域全覆盖）+ 跨域引用须有注入依据；契约断言当场抓出一个真实缺口（market 的 exitMarket 解构了但 app 未注入——251 轮手工修复的漏网之鱼）+ 一个命名规范偏差（cdp-regression → cdp-smoke 对齐 -smoke.mjs 统计口径）；全量 134 文件 / 3155 断言。

## [3.44.0] - 2026-11-11

### Added

- CDP 面板回归进 CI（251 轮判据常态化）：test/cdp-regression.mjs——自管 server + headless Chrome 生命周期（端口自避）、12 面板逐个打开断言渲染、console/异常 = 0 硬断言；无 Chrome 环境优雅 skip（exit 0）；CI ubuntu 加 chromium 安装步；进 test-all（全量 133 文件 / 3137 断言含 CDP 3 条）。从此每个 PR 都做运行时验证。

## [3.43.0] - 2026-11-11

### Added

- 拆分后运行时回归与三层注入缺口修复（第 251 轮）：CDP 干净会话逐面板扫描（12 面板）发现并修复拆分系列的**运行时缺陷层**——静态断言全绿但 CDP 实测暴露 26 处注入缺口（getter 块嵌套坍塌：__batch 工厂体吞掉了后续 7 个 getter 声明；域文件解构与调用点漏配：mode/$/el/readJson/AUDIT_RANGES/exitMarket/exitStats/renderQuietSection/watchStopLog/accent 等）；全部桥接修复后 12 面板 CDP 零 console error、面板路由链完整恢复。**判据**：拆分类重构必须有「真实浏览器逐面板零错误」验收，静态断言不能替代运行时验证。

## [3.42.0] - 2026-11-11

### Added

- app.js 拆分系列收官（第 250 轮整五十里程碑）：renderTextView 补迁 panels.js（243 轮遗留——根因「参数解构的 { 被误当函数体起点」已解：提取器先括号平衡再定位函数体）；方案文档收官章（九步数据表：10 域文件/61 函数/-1852 行/44 条断言改动；三次判据升级：注入式→迭代验证式→整域内聚+状态桥接；明确 app.js 剩余 9421 行不再继续拆）。

## [3.41.0] - 2026-11-11

### Added

- app.js 拆分第九步——设置/主题/剪贴板域注入式迁出：5 个函数（applyTheme/applyAccent/applyFontScale/cycleTheme + showClipPanel）整域迁 web/themeclip.js（createThemeClip(ui) 工厂 + __tc() 惰性 getter）；零断言改动（主题断言锚在 extras 的 normalize/resolve 纯函数）；app.js 9442 行（九步累计 -1831）。

## [3.40.0] - 2026-11-11

### Added

- app.js 拆分第八步——doctor/统计面板域注入式迁出：4 个函数（showDoctor/exitDoctor/renderDoctor + showStats 设置与统计大盘）整域迁 web/doctorstats.js（createDoctorStats(ui) 工厂 + __ds() 惰性 getter）；零断言改动——doctor 面板断言全部锚在 extras 纯函数与 app 壳层（236 轮走势条断言读 extras 的 doctorTrendSparks，不受拆分影响）；app.js 9504 行（八步累计 -1769）。

## [3.39.0] - 2026-11-11

### Added

- app.js 拆分第七步——日志/审计面板域注入式迁出：4 个函数（showLogs/renderLogs + logRowHtml/logDetailHtml）整域迁 web/logs.js（createLogs(ui) 工厂 + __logs() 惰性 getter）；**面板 let 状态桥接模式**（8 个 logs* let 变量经 logsState().get/set 注入——245 轮 batchRef 判据推广到多变量场景）；5 条断言更新（hist49/hist92/polish95/runs129）；app.js 9819 行（七步累计 -1454）。

## [3.38.0] - 2026-11-11

### Added

- app.js 拆分第六步——插件市场域注入式迁出：9 个函数（showMarket/renderMarket 系列 + 安装三态流 marketMsg/doMarketInstall/doMarketOp 等）整域迁 web/market.js（createMarket(ui) 工厂 + __market() 惰性 getter——整域内聚模式）；7 条断言更新（market-ui/market122——迁出符号改读 market.js）；app.js 9978 行（六步累计 -1295）。

## [3.37.0] - 2026-11-11

### Added

- app.js 拆分第五步——监控/定时域注入式迁出：14 个函数（showWatchPanel/showTimers/renderTimersRows + scheduleWatch/fireTimer/persistWatch 等 7 主 7 支撑）整域迁 web/watchtimers.js（createWatchTimers(ui) 工厂 + __wt() 惰性 getter——整域内聚后注入面最小化）；10 条断言更新（webui×5/pace177/polish95×2/bookmark180——迁出函数改读 watchtimers.js）；app.js 10233 行（五步累计 -1040）。

## [3.36.0] - 2026-11-11

### Added

- app.js 拆分第四步——导出/分享域注入式迁出：showShareView/showShareImport 迁 web/share.js（createShare(ui) 工厂 + __share() 惰性 getter；window 导出改 wrapper）；残留声明手工清除（调用点替换引擎误替换声明——迭代验证式提取 node --check 立即抓到）；5 条断言更新（table179×2/webshare169 拆分形态）；app.js 10698 行（四步累计 -575）。

## [3.35.0] - 2026-11-11

### Added

- app.js 拆分第三步——面板壳域注入式迁出（refs=0 子集）：15 个零外部状态耦合的纯渲染函数迁 web/panels.js（createPanels(ui) 工厂 + __panels() 惰性 getter）；迭代验证式提取（每删一个函数立即 node --check——renderTextView 删除伤邻居被自动跳过，renderDiffBody 实为 diffResults 内部物）；app.js 10765 行（累计 -508）；4 条断言更新（webui×2/density53×2）；方案表第 3 步 refs=0 层完成。

## [3.34.0] - 2026-11-11

### Added

- app.js 拆分第二步——批量域注入式迁出：runBatch/applyBatchImport/syncBatchView/curBatch 四函数迁 web/batch.js（createBatch(ui) 工厂 + __batch() 惰性 getter；batch/entries 是 app 侧 let——经 batchRef()/entriesRef() 闭包引用传入，赋值改为 .length=0/push 形态）；app.js 11049 行（-153）；8 条断言更新为拆分形态（batch98×4/pace177/webui×3）；方案表第 2 步完成标记。

## [3.33.0] - 2026-11-11

### Added

- v4 清债第一轮——web/app.js 拆分预检与试点：结构盘点（11273 行/249 顶层函数/29 import）；静态断言依赖面分析（webui-smoke 68 条 app2.includes 落点 Top：showServices 8/showPalette 7/showWatchPanel 6）；docs/debt/app-split-plan.md 五步拆分方案（每步独立 minor/断言同步改指向/3134 底线不降）；第一步试点完成——键盘域拆出 web/keys.js（注入式工厂 createKeys(ui) + app 侧惰性 getter __keys()，避免循环依赖与 TDZ）；4 条过时断言更新为拆分形态。

## [3.32.0] - 2026-11-11

### Added

- v3 线总检与 v4 展望（第 240 轮整百里程碑）：docs/guide/maintenance-patterns.md（三类维护轮型判据——功能/盘点锁定/事故修复，选型启发）；docs/guide/v3-incident-index.md（发布链事故全回顾判据索引——网络依赖/Git 工作流/文档护栏/tauri 四组）；docs/guide/v4-outlook.md（六大候选方向议题池+清债优先判据）；docs 导航接入。

## [3.31.0] - 2026-11-10

### Added

- timers 面板下次执行时间可视化：到期高亮（≤5 分钟黄色 due-soon / 已过期灰色划线+「已过期」标 exp——catch-up 前的视觉态）；下次执行时间升序排序（最近的最上、暂停的最后）；相对时间 nextRunLabel（秒/分/时/天四档）复核锁定；webui +2 断言。

## [3.30.0] - 2026-11-10

### Added

- batch 失败重跑体验补全：盘点确认「只重跑失败」25 轮已有（batchRetry 按钮/runBatch(failEntries) 重入/无失败隐藏）——webui 断言锁定既有接线；补重跑批次视觉标记（进度条左缘警示条 + 汇总卡 ↻ 徽标——区分新结果 vs 保留旧结果）。

## [3.29.0] - 2026-11-10

### Added

- 结果表格首列冻结体验复核锁定：39/143/176/195 轮已实现首列 sticky、shouldFreeze ≥4 列阈值、can-r/can-l 滚动阴影、行 hover 贯穿冻结列——webui +1 断言锁定既有接线防回归；sysinfo top 宽表实测（4 列 true/3 列 false 阈值复核）。

## [3.28.0] - 2026-11-10

### Added

- doctor 历史趋势线：doctorTrendSparks 纯函数（jsonl → spark 数据，倒序入正序出/坏条目滤除）；doctor 面板走势条（最近 10 次错误红/警告黄/干净绿——复用 watch-spark 形态）；CLI zkit doctor --trend（文本走势）；server /api/doctor-history GET 端点；I18N docSpark 两键 zh/en；extras-smoke +1 / webui +1 断言。

## [3.27.0] - 2026-11-10

### Added

- 零命中词查看面与同义词表培育：开发者面板新增零命中词管理区（列表/单条删除 chip×/一键清空确认/空态友好提示）；副文案引导高频词进 SYNONYMS（web/extras.js）——零命中数据从收集→利用→可管理可培育；I18N zeroHits 七键 zh/en；webui +2 断言。

## [3.26.0] - 2026-11-10

### Added

- 零命中词消化闭环：suggestFromZeroHits 纯函数（拼音域编辑距离 ≤2——候选 label/py 形态匹配 full 与 initials 各一次，返回原文 top3）；0 命中时命令面板显示「你可能在找」chips（点击即填入重搜；无建议零打扰）；I18N zeroSuggestLabel zh/en；extras-smoke +2 断言（拼音域命中/top3 分档）。

## [3.25.0] - 2026-11-10

### Added

- 命令面板命中率反馈：paletteMatchLine 纯函数（命中数/候选总数——0 命中明示「无匹配」并引导换短词/拼音）；非空查询时 foot 显示命中率行（0 命中标红）；recordZeroHit 高频零命中词本地收集（去重保序上限 30、短词不收——为后续同义词表做数据）；extras-smoke +2 断言。

## [3.24.0] - 2026-11-10

### Added

- 审计导出与面板筛选同口径复核 + 文件名上下文化：CSV/JSON 导出走 filterAudit（113 轮既有）复核锁定（webui 断言）；CSV BOM + exportMime 令牌复核；导出文件名带筛选上下文（range/outcome 进文件名——多份导出不混淆）。

## [3.23.0] - 2026-11-10

### Added

- 审计面板时间范围筛选补「最近 1 小时」：AUDIT_RANGES 四档→五档（1h 滚动窗口——与 today 的自然日边界不同，排障窗口更贴身）；filterAudit 支持 1h 档；CLI zkit audit --since 既有（1h/30m/3d/2w/45s 五单位）复核打通；extras-smoke +2 断言（1h 命中排除/组合正交）；audit113 四档断言更新为五档。

## [3.22.0] - 2026-11-10

### Added

- 服务面板日志抽屉与下载：行内展开支持 tail 参数选择（30/100/全部）；下载完整日志按钮（.log 文件，exportMime txt）；server /api/services/logs 支持 tail=all（钳 5000 行防超大响应）；错误行高亮（error/fail/✗/exception 标红）；webui +2 断言。

## [3.21.0] - 2026-11-10

### Added

- 导入快照安全边界强化：parseZkresult 三重防线——大小上限 8MB（超限友好报错，先查长度再 JSON.parse 防卡死）、原型污染键剥离（__proto__/constructor/prototype 净化副本）、深嵌套深度钳制（12 层截断防爆栈）；extras-smoke +3 断言（超大/污染键/100 层深嵌套）。

## [3.20.0] - 2026-11-10

### Added

- result 分享页与 zkresult 双向往返：分享页（#/share/<id>）新增「导出 zkresult」按钮（buildZkresult 完整落盘 visCols/rows/at——对方可导入回放）；extras-smoke +1 往返等价断言（buildZkresult → parseZkresult 字段一致）。

## [3.19.0] - 2026-11-10

### Added

- CLI JSON 输出契约 v1：docs/contract/cli-json-v1.md 契约文档（doctor/list/ps/service/cache 五命令稳定字段表+消费者守则——v1 内不改名不删除，只加不改）；service list --json 机读输出补齐（pluginId/id/running/canStop/canStart）；contract-v1-smoke 新文件 8 断言（逐命令关键字段快照，破坏即红）；README/CONTRIBUTING 提及契约文档。

## [3.18.0] - 2026-11-10

### Added

- watch 面板体验补全：采样失败原因展示（watch-fail-reason 行内文本，截断 120 字）；三态徽标（⏱ 运行中/✗ 连续失败/⏸ 暂停）；面板改轮询间隔（输入框+确认，scheduleWatch 重启下轮生效+persistWatch 落盘重启保留）；webui +2 断言（接线/落盘）。

## [3.17.0] - 2026-11-10

### Added

- CLI 导出与 UI 对齐：audit --export csv 落文件加 UTF-8 BOM（Excel 中文兼容，stdout 保持纯文本供管道）；--out 无扩展名自动补 .csv；cli120-smoke +2 断言（BOM 字节核对/自动扩展名）。

## [3.16.0] - 2026-11-10

### Added

- 导出格式规范化：exportMime 五类映射（csv/json/md/txt/zkresult.json，未知兜底 octet-stream）进 extras；全站 15 处下载点字面 MIME 统一接令牌；CSV 全部加 UTF-8 BOM（Excel 中文不乱码）；watch CSV 文件名统一走 exportFilename（时间戳形态）；extras-smoke +1 断言（五类映射+边界）。

## [3.15.0] - 2026-11-10

### Added

- guard146 计数同步自动化（根治连续三轮同款事故）：scripts/sync-counts.mjs 从 test-all 实际跑出的数字自动同步 overview/START-HERE 两处基线行；guard146 三条计数 FAIL 报错统一引导「跑 node scripts/sync-counts.mjs 自动修正」；CONTRIBUTING 增维护轮改计数流程。

## [3.14.0] - 2026-11-09

### Added

- 搜索拼音增强：scorePinyin 融合容错档——漏/错一个字母的近似前缀（编辑距离 ≤1，44/36 两档）排在所有精确命中之后；pinyinFuzzyScore 独立导出（可测）；romanize 内建 cache（8000 条）复用确认（⑤ 性能已有）；extras-smoke +1 断言（fuzzy 分档 + 精确不变）。
- 修复：CI npm ci 显式指定官方 registry——lockfile 里 110 条 resolved URL 是 npmmirror（本机全局 npm config 写入随 lockfile 提交），npmmirror 数据库故障时 CI 安装全挂。显式 --registry 覆盖 lockfile 的 resolved，CI 不再依赖第三方镜像可用性。

## [3.12.0] - 2026-11-09

### Added

- 四面健康总检页（第 220 轮整轮里程碑）：/api/health-snapshot 端点（聚合 doctor/服务/缓存/插件）；UI #/dashboard 全景页（五瓷贴：版本/doctor/服务/缓存/插件，dash-tiles 复用）；CLI zkit dashboard（文本版全景）；命令面板「全景总检」顶置入口 + 抽屉链接；I18N dash220 十一键 zh/en。

## [3.11.0] - 2026-11-09

### Added

- 服务日志查看：startService stdout 落 LOG_DIR（bg.插件.服务.log，与 runner 后台动作同约定——日志有源可查）；zkit service logs 插件.服务 [--tail N]；/api/services/logs GET 端点；UI 面板每行「日志」按钮（抽屉展开尾部，再点收起）；无日志服务显示友好提示；I18N 三键 zh/en。

## [3.10.0] - 2026-11-09

### Added

- 服务生命周期安全收口：startService 补 run 命令来源校验（argv[0] 必须是已知工具或插件目录内路径——防越界命令）；/api/services/start 补审计（decision + reason，与 CLI stop 同语言）；UI 面板停止/重启按钮确认守卫；面板 5s 自动刷新运行状态。

## [3.9.0] - 2026-11-09

### Added

- 服务生命周期闭环（启动/重启补全）：[[service]] 新增 run 可选字段（启动命令 argv）；zkit service start/restart 子命令（start 走审计）；/api/services/start POST 端点；UI 面板启动/重启按钮（canStart 门卫）；重复启动防护；clipboard 服务补 run 字段。

## [3.8.0] - 2026-11-09

### Added

- services 面板与后台服务生命周期：CLI `zkit service list|status|stop 插件.服务`（与 UI 同一存储，stop 走审计）；server /api/services GET 端点 + OpenAPI；UI #/services 面板（服务表+停止按钮，复用 ps 面板形态与全站令牌）；命令面板「服务面板」入口 + 抽屉链接；I18N zh/en 全键。

## [3.7.0] - 2026-11-09

### Added

- 动作参数校验强化：plugin.toml 参数新增 min/max（数字范围）/pattern（字符串模式）可选字段；coerceParam 转换后统一 validateConstraints（越界/不匹配在确认前 fail，错误带合法值说明）；MCP inputSchema 透传 minimum/maximum/enum/pattern（模型可调用前自校验）；脚手架 chain 模板 value 参数示范 min/max；param215-smoke 新文件 8 断言；plugin-spec.md 字段表更新。

## [3.6.0] - 2026-11-09

### Added

- 可复现构建审计（第八审计线）：scripts/repro-check.mjs 进 lint（engines 覆盖 CI Node/Cargo.lock 在库含桌面壳条目/package-lock 非空三断言）；docs/reference/reproducibility.md 审计记录（npm ci 干跑过、cargo audit 本机未装记为已知差距）。

## [3.5.0] - 2026-11-09

### Added

- 缓存面板与命中统计：zkit cache stats/prune/clear [--older-than] 三子命令；/api/cache GET/DELETE 端点；UI #/cache 面板（条目表+命中统计瓷贴+剔除/清空）；命中计数落盘 cache-stats.json（CLI/server 双面累计 hits/misses）；I18N zh/en 全键。

## [3.4.0] - 2026-11-09

### Added

- UI 执行路径接缓存（三面闭环收官）：/api/run 接 TTL 缓存（与 CLI 共用 result-cache.json——CLI 跑过 UI 秒回）；响应带 cacheHit 标记 → UI 结果卡显示「⚡ 缓存」徽标；详情页只读动作显示「强制刷新」复选框（勾选传 fresh）。

## [3.3.0] - 2026-11-09

### Added

- 只读动作 TTL 缓存：CLI run 同参数 10s 内秒回（⚡ 缓存徽标 + --fresh 跳过 + ZEROKIT_CACHE_TTL=0 关闭 + 写类永不缓存）；缓存命中走同一输出管线（--copy/--out/--format 不因缓存丢失——cli45/148 两个测试抓到后修正）；cacheKey/cacheHit/readResultCache/writeResultCacheEntry 纯函数层（数据目录 result-cache.json，20 条上限）；UI 面 resultCacheKey/Hit 同语义纯函数。

## [3.2.0] - 2026-11-09

### Added

- 设置抽屉搜索定位：抽屉顶部搜索框（输入即过滤七大区，命中区显示/其余隐藏）；命中计数徽标「N / M 区」；无匹配区隐藏即空态；Esc 清空恢复；/ 键抽屉内聚焦搜索框；匹配含中文子串+首词前缀；纯函数 drawerSearchMatch/Count 可测。

## [3.1.0] - 2026-11-09

### Added

- 搜索历史独立导入导出：CLI `zkit config searches export/import/list/clear`（searches.json 文件真源，CLI 面读写）；UI 日志页 chips 区加「⬆ 导入历史」按钮（File input → searchesMerge → localStorage，与 CLI 同一信封格式）；合并语义与 pushSearch 一致（置顶去重、8 条上限、非数组拒绝）；新纯函数 searchesExport/searchesMerge。

## [3.0.0] - 2026-11-09

### Added

- 结果页签键盘闭环（Alt 修饰层，与行 j/k 区分）：Alt+j/k 页签间移动、Alt+x 关闭当前（跳过固定项）、Alt+p 固定切换、Alt+c 与相邻页签对比；活跃页签挂 aria-current="page"；速查浮层新增 Alt 组行（I18N 两语）；无页签时 Alt 系静默忽略不抢浏览器行为。

## [2.9.0] - 2026-11-09

### Added

- j/k 键盘导航终端级一致性：列表 browse 态新增 j/k 移动（此前只有 ↑↓/数字选）与 g/G 首尾跳（vim 惯例）；三处（列表/表格/面板）统一「到尾停 + scrollIntoView nearest 跟随」；键位速查浮层同步（↑↓/j k 合并行 + g/G 行，I18N 两语）；补修 184 轮回归——zk-closing 出场态只在 CSS，JS 关闭路径（closeDrawer）从未挂类，现经 zkExit 统一出口；五个过时断言修正（123② 断言的 json-foldable 已被 154 轮树渲染替代、185⑥ 全局禁令收紧到 hb 徽标、187② 线色值纠正 #848f9f、199⑤⑥ 注记迁移 CHANGELOG 头部）。

## [2.8.0] - 2026-11-09

### Added

- 设置持久化审计（第七审计线）：persist-audit.mjs 进 lint（localStorage 写点 vs BACKUP_GROUPS 覆盖，孤儿键=0 断言）；收编 10 个孤儿键（ai-assist/batchconc/ldensity/tdensity/textview.wrap/sortmode/timeline-collapsed/clip-hist/cmdhist/last-zshare——此前导出备份会丢这些设置）。

## [2.6.0] - 2026-11-09

### Added

- 热路径性能优化（perf-guard 护栏下）：filterRows 的 hay 构造从 Object.values+map+join 换成 for-in 累加——10k 快 12%、50k 快 41%（省三次中间数组分配）；resultQuery 的比较符正则提升到模块级（热路径零重编译）；highlightSegments indexOf 扫描经 profiling 确认已最优，显式不动。

## [2.5.0] - 2026-11-09

### Added

- 插件模板出版级质量：默认 summary 升级为「什么时候用」句式（消除 L01，new 出厂即 lint 100/100）；zkit plugin new 打印「下一步三条」（dev/lint --score/run 真跑验证）；scaffold-smoke +3（三档模板零告警/三步清单/出厂可跑）；cli68 ⑧ 断言随新文案更新。

## [2.4.0] - 2026-11-08

### Added

- 依赖健康与供应链巡检（第六审计线）：scripts/dep-audit.mjs 进 lint（幽灵依赖/lockfile 一致/许可证白名单三护栏）；npm audit 修复 5 项漏洞（2 high：body-parser DoS、zod 内存耗尽；3 moderate）现 0 高危；docs/reference/dependencies.md 依赖对照表（每个依赖一行为什么）；Cargo.toml 逐条用途注释。

## [2.3.0] - 2026-11-08

### Added

- 性能回归防护网：scripts/perf-guard.mjs 进 lint——highlightHtml/filterRows 10k 项 <10ms/次、CLI 冷启动 <300ms 三预算断言 + O(n²) 参照实现自检（证明预算真实有效，非恒过）；基线快照补预算表。

## [2.2.0] - 2026-11-08

### Added

- 项目故事文档 docs/guide/story.md（第 200 轮整轮里程碑）：为什么做/三个关键决策（无构建/数据可抛弃/annotations 不可信）/走过的弯路（弯路全变护栏）/里程碑年表 20 节点/数据总览（引用基线快照）/v2 线路线与新贡献者起点；docs 导航与 README 均已链入。

## [2.1.0] - 2026-11-08

### Added

- v2 线治理基线：新增 SECURITY.md（漏洞报告私密渠道+响应时限+版本支持）与 SUPPORT.md（支持矩阵+求助路径）；CONTRIBUTING 增「治理」段（决策规则/语义化承诺）；docs/reference/baseline-v2.md 基线指标快照（冷启动 99ms/130 文件 3054 断言/13 插件 52 动作）+ scripts/baseline-snapshot.mjs 生成脚本（--check 检测版本漂移）。

## [2.0.0] - 2026-11-08

### Added

- 修复：welcome80 MCP 探针在 Windows runner 冷启动竞速下偶发超时（60s→120s + 三次重试）。

- v2.0.0 里程碑总检：安全（MCP annotations/沙箱 env/打码/0600）、性能（冷启动 90-110ms、list 100ms）、文档（check-docs/生成器）、测试（130 文件 3052 断言、--shuffle 两轮、失败注入验证、慢用例 top5<24s）、发布链（release-prep 干跑、guard146、lint 三审计、对比度 44 组合、i18n 0、FFFD 0）五维度全过。

## [1.99.0] - 2026-11-08

### Added

- MCP 面文案一致性巡检：新增 scripts/mcp-copy-audit.mjs 进 lint（JSON-RPC 实连 tools/list，四类护栏：工具数量/描述尾注结构/destructive 高风险句式/「命令」术语语境白名单）；复核 53 工具描述全部合规。

## [1.98.0] - 2026-11-08

### Added

- CLI 文案一致性巡检：术语统一（书签/bundle 的「命令」→「动作调用」——动作是清单声明的可执行单元）；主帮助补「相关命令」段（与子命令同语言）；新增 scripts/cli-copy-audit.mjs 进 lint（旧术语清零/退出码语义/--no-color 无 ANSI 三类护栏）。

## [1.97.0] - 2026-11-08

### Added

- 可访问性巡检第三波（14 轮设计重构后回归）：a11y-scan 新增三条规则（tabindex 正数/aria-hidden 含焦点元素/focus-ring 令牌覆盖率）并进 lint 护栏；逐动画核对 reduced-motion 全停覆盖（18 种动画）；roving tabindex 无正数确认。

## [1.96.0] - 2026-11-08

### Added

- AI 工作台视觉收编令牌体系：用户消息 accent tint + 右对齐双重编码（与助手区分不靠色单一维度）；流式输出/工具输出接 --code-* 令牌；头部/输入区分隔线、meta 时间戳脱离硬编码色（tabular-nums）；新增空会话态。

## [1.95.0] - 2026-11-08

### Added

- 结果表格精修：表头 sticky 底色/2px 下边框/600 字重令牌化；斑马纹 fg 3% 两主题复核；选中行加左缘记号（inset 3px accent）；汇总行 2px 上边框+12% tint 与数据行明确区隔；KV 表键列等宽 34%。
- 代码/命令输出令牌化：--code-bg/fg/cmd 三变量（暗默认+亮色纸面覆写），pre.out/cmd-line 全部脱离硬编码色。

## [1.94.0] - 2026-11-08

### Added

- 设置抽屉扫视结构升级：各区组头锚点条（accent 左缘 2px）、区间间距 --sp 令牌化；「分类清除」危险区红缘子卡隔离（视觉即语义：这一区碰了不可逆）；抽屉打开组从上到下 stagger 入场（400ms 摘除）。

## [1.93.0] - 2026-11-08

### Added

- 面板与搜索交互一致性：键盘提示从 foot 移入占位符（输入法打字时不低头看脚注）；面板选中项 accent 左缘与搜索列表同语言；面板 foot 增加结果计数；历史 chips/分组头双入口同样式令牌化；窄屏面板全宽贴底。

## [1.92.0] - 2026-11-08

### Added

- 三态（加载/空/失败）语言统一：骨架屏令牌化（--skeleton-base/shine）+ shimmer 渐变位移（取代 opacity 闪烁）；骨架屏从列表推广到集市/日志/自检三个异步视图；新增三档 spinner（sm/md/lg）；集市请求失败给「↻ 重试」明确入口（非纯文字）。

## [1.91.0] - 2026-11-08

### Added

- 集市与安装流视觉信任：集市卡来源标记双编码（🏪 图标+集市名）；安装钮升级 primary.mini 主钮分级；预览卡确认语义（accent 边框+浅底明确「安装前最后一步」）；安装三态反馈图标化（⏳ 进行中/✗ 失败带原因）。

## [1.90.0] - 2026-11-08

### Added

- 数据可视化令牌化：--viz-* 五件套（线宽 1.5px/点径/网格/空态/填充）统一 sparkline、趋势线、统计条；图表容器内边距接 --card-pad。
- 热力色阶语义化：透明度按值内插 0.25→0.95（颜色强度与高度双重编码数值）。
- 空数据可视化态：零值趋势给「空态基线」（灰线+暂无数据标注）而非纯空白。

## [1.89.0] - 2026-11-08

### Added

- 浅色主题独立校准：边框体系按「白底物理隐喻」淡化（--line #7c8899→#848f9f，非文本 ≥3 达标且视觉更轻）；代码块/命令行亮色独立配色（暖白纸面+深墨字，非暗色直翻）；文本层级全表对比度复核（fg 15.68 / dim 5.89 / 语义色全部 ≥4.5）。
- 主题切换无闪烁：color-scheme 同步原生控件、meta theme-color 同步浏览器框底色。
- 新增 scripts/contrast-audit.mjs 进 lint.sh（44 组合全过护栏化）。

## [1.88.0] - 2026-11-08

### Added

- 表单输入细节打磨：输入框 hover 先于 focus 渐显（可预期性）；必填项双重标注（label * + 左缘细条）；占位符焦点隐去推广到全部输入框；select 自绘箭头（appearance:none + SVG，双主题）；checkbox/radio accent-color 统一；输入令牌 --input-pad；textarea 等宽排版。

## [1.87.0] - 2026-11-08

### Added

- 卡片体系令牌化：五类卡（结果/插件/统计/集市/仪表盘）边框统一走 --card-border；可点卡片悬停态统一（accent 渐显边框+背景微亮，无位移）；仪表盘磁贴取消 translateY 位移对齐全站原则。
- 徽标语义表：risk 三色/健康四态全部走语义变量（--ok/--warn/--bad/--accent）+ 同色 12% tint 底；排印统一（11px/500/胶囊/tabular-nums）。
- 统计卡数字层级强化（19px/650 + tabular-nums）。

## [1.86.0] - 2026-11-08

### Added

- 弹层体系统一：入场动效全部走 zk-pop-in（scale 0.97 + 下移 8px 基准）与 --ease-spring 曲线；新增 zk-closing 出场态（150ms 渐隐下移）；遮罩微失焦（backdrop blur 2.5px）。
- 确认框风险强化：destructive 档红缘+⚠ 前缀、mutate 档琥珀缘；命令面板选中项 accent 左缘、输入区分隔弱化；更多菜单对齐圆角/阴影/动效令牌。
- 顶栏反馈统一 setCount 出口：内容变化轻渐入、错误文案自动标红（err）/成功绿（ok）。
- 修复：批量替换把 setCount 函数体内的赋值也替换成自调用导致无限递归——所有顶栏反馈静默失效（CDP 首轮暴露，全量回归抓到）。

## [1.85.0] - 2026-11-08

### Added

- 详情页信息层级重排：动作名主标题 21px/650，插件归属行弱化、徽标行节奏统一，描述限宽 62ch。
- 参数表单精修：聚焦 accent 双环、label 间距接 --sp 令牌；风险条双重编码（斜向刻度条纹+色，色弱可辨）；结果区等宽行高节奏；分区标题令牌（左缘 accent 记号）；动画曲线全面接 --ease/--ease-spring/--ease-out 令牌。
- 修复：风险条内联 background 简写覆盖了 CSS 刻度条纹——改 background-color 后条纹生效。

## [1.84.0] - 2026-11-08

### Changed

- 首屏英雄化：搜索框字号 16→17px、聚焦光晕收拢、静息呼吸光晕（prefers-reduced-motion 下停）；Esc/⌘P 等键位提示升级为胶囊样式。
- 开屏编排：首次加载一次性入场序列（顶栏→搜索→列表 stagger），之后的 DOM 重建不回放。
- 列表行 hover 统一（边框渐显+背景微亮，无位移）、顶栏分隔弱化、结果卡头部字级层级、空态插画微光。
- 修复：completion159 / workbench 两个冒烟测试在带空格的 node 可执行路径下崩（桩脚本未加引号）。

## [1.83.0] - 2026-11-07

### Changed

- 视觉语言重铸第一轮：默认强调色由 SaaS 蓝换为「钛青」（暗色 #3fc4c4 / 亮色 #0e7d80，白底对比达标），强调色档位重排，海水蓝保留可选、新增钛青档。
- 形制令牌化：四档圆角令牌（--r-sm/md/lg/xl）取代 178 处零散 border-radius，三层阴影令牌（--shadow-1/2/3）暗亮两套。
- 焦点环统一：所有可交互元素 focus-visible 使用双环令牌（外强调色内底色），暗亮主题一致可见。
- 正文行高 1.55→1.6，品牌字重 650 / 字距 .3px 微调。

## [1.82.0] - 2026-11-07

### Added

- 书签与快速到达：动作详情页 ◉ 一键钉住（含当前参数快照，别名 pin-插件.动作），命令面板 `>` 前缀直达书签分组，顶栏 ⭐ 徽标常驻计数。
- 书签管理页 `#/bookmarks`：表格列出名称/命令/创建时间，支持一键重跑（走 /api/run，结果页内联展示）与删除（带确认守卫）。
- 书签与 CLI 双向同步：UI 钉住即写入 bookmarks.json（与 `zkit bookmark` 同一存储），新增 /api/bookmarks GET/POST/DELETE 三个端点并入 OpenAPI。

## [1.81.0] - 2026-11-07

### Added

- 表格工具栏新增 ⬇ 导出：CSV / Markdown 按当前可见列与筛选结果导出，带元信息头（动作名·时间·行数）；复制 CSV 一键进剪贴板
- 新增分享深链 `#/share/<id>`：表格结果生成只读分享视图（来源信息 + Markdown 表 + 「自己跑一次」），24 小时过期，生成时自动清理过期分享

### Fixed

- 修复结果查询框（整表查询，如 `size>100`）输入不生效的缺陷：事件绑定作用域是 `.tbl-wrap`，而查询栏渲染在其外——改为绑定最近结果容器

## [1.80.0] - 2026-11-07

### Added

- 新增 `zkit commands` 一行式命令索引（分类节 + 常用旗标），比 `--help` 全文扫读快
- 新增 `zkit alias add/rm/list` 用户级短命令（`zkit top` → `zkit run sysinfo top --head 3`），0600 存 `aliases.json`；重名、内置命令名、指向别名均拒绝
- `zkit run` 用法错误时附「相关命令」联想段（同类别命令，如 run → list · show · doctor）
- `zkit version` 与 `--version` 同义（此前只有旗标形态）

（下一版攒着）

## [1.79.0] - 2026-11-07

### Added

- 执行反馈与进度：执行中实时计时（200ms 刷新，完成定格 4 秒）+ 长任务安抚提示（>2s「重活」/>8s「可能卡住」）
- 结果卡耗时徽标「⏱ 340ms」：成功失败都显示——失败耗时是诊断线索
- 快慢徽标：与同动作历史均值比（<80% ⚡ 快于平常 / >130% 🐢 慢于均值；不足 2 次样本不判）
- 批量执行单项进行中计时（增量反馈，不等整批完成）
- 监控点阵每点悬停显示该次采样耗时
- CLI：run 结束 stderr 尾行「⏱ 22ms」（--quiet/--json/--pipe/--format 模式不打）

## [1.78.0] - 2026-11-07

### Added

- 表格视图进阶：列头悬停即时统计（N 项/均值/最小~最大/Σ，数值列专属）
- 表格视图进阶：可见列 ≥4 时冻结首列（横向滚动 sticky，首列阴影提示）
- 表格视图进阶：列显隐面板批量动作——全选/只看数值/仅主键（全隐兜底保主键列）
- 表格视图进阶：行点击高亮记忆（同一表格内翻页/排序/重画保留，再点取消）
- 表格视图进阶：表格工具栏「N 行 × M 列」尺寸徽标


### Added

（下一版攒着）

## [1.77.0] - 2026-11-07

### Added

- 结果区文本工具：顶层文本结果（string data 与 stdout）自动进文本视图——等宽不转义、行号列可关、>200 行默认折叠、换行开关持久化、点击/Shift 范围选行 + Enter 复制原始行、字符/行数/最行长统计条、URL 自动可点、复制三形态（原文/带行号/首行做标题）、另存 .txt（第一百七十五轮）。

## [1.76.0] - 2026-11-07

### Added

- 插件配置向导：设置抽屉新增「插件配置」入口与 `#/config` 面板——按插件列出配置完成度（N/M 已设置、缺哪些必填）；`#/config/<插件>` 表单化填写（secret 走掩码输入、enum 下拉），必填缺口与类型/枚举/数值范围校验在输入时就报，全过才亮「保存」（走既有 `/api/plugin/config`，不新开写侧）（第一百七十四轮）。
- CLI↔UI 互指引：`zkit config <插件> list` 与 doctor 的「缺少必填设置项」提示都附 `#/config/<插件>` 深链（第一百七十四轮）。

## [1.75.0] - 2026-11-07

### Added

- 键盘手册：`?` 打开的全量快捷键手册，单一数据源（KEYMAP 35 条）渲染，支持搜索过滤与按域 tab（全局/跳转/列表/详情/结果/批量/面板），同域同键冲突红标（第一百七十三轮）。
- 快捷键总闸：设置抽屉新增「键盘快捷键」开关，整体关闭后除 `?` 与 Esc 外全部失效；关闭态按被禁键在状态行给出一次性指引；状态落盘 `zerokit.keys.master` 并进备份/恢复的「外观与设置」组（第一百七十三轮）。

## [1.74.0] - 2026-11-07

### Added

- `release-prep` 归档后自动补回规范空壳段（`[Unreleased]` + `### Added` 占位）——三次「条目落错段」事故的根因（归档正则把 Unreleased 头一并吃掉）就此消除；`verify-remote` tag 子模式修复（此前 `tag` 被当分支名报歧义）、`cat-file` 结果可见；`release-chain` 总览延迟判断收敛为函数；help/man 补 `bundle`/`bookmark`/`share` 用法段。

## [1.73.0] - 2026-11-07

### Added

- 命令集 bundle 与 CHANGELOG 锚点根治：`zkit bundle create <名字> [--from|--all]` 把书签打包成 `.zbundle` 命令集（指纹与 .zshare 同口径）；`bundle list/diff/apply` 查看/与本机书签三桶对比/导入（重名自动加后缀不覆盖、重复导入无新增）；坏包拒绝文案与分享包同风格；typo 引导 bundl→bundle。**CHANGELOG 三次条目错段事故根治**：release-prep 空 [Unreleased] 段自带 `### Added` 占位（插条锚点不再漂移），guard146 新增「[Unreleased] 段缺分类头即 FAIL」断言（负例验证过）。


### Added

## [1.72.0] - 2026-11-07

### Added

- 主题对比度系统化审计：新增 `scripts/contrast-audit.mjs`（44 组合：两档主题 × 六强调色 × fg/fg-dim/ok/warn/bad/line/accent 文字与焦点环，正文 ≥4.5、非文本 ≥3.0）并进 `lint.sh` 拦截回归；修复暗色分隔线（#262c36→#5b6575）与亮色分隔线（#dbe2ec→#7c8899）不可辨、亮色 ok 绿（#0b8a4b→#07703c）差 0.08 不达标；亮色档六强调色全部启用深色变体（如 amber #f0b43c→#7d5400）——白底文字对比从 1.6~2.7 提到 ≥4.5，暗色档保持原亮值不动。

## [1.70.0] - 2026-11-07

### Added

- 结果分享与团队协作：`zkit share <插件.动作> [--params JSON] [--note] [--qr]` 生成 `.zshare` 分享包（结果+重放命令+环境指纹，read 动作带结果、mutate/destructive 只带命令）；`zkit run --from-share <file>` 一键重放（destructive 直接拒绝、mutate 要 --yes、插件不在本机给装法）；`zkit share --view <file>`（指纹+环境+命令，--markdown 出可贴 issue 的摘要）；`--qr` 出块状指纹（两台机器比对是否同一份分享包）；伪造/缺字段/版本不符的包都拒绝并说人话。

## [1.68.0] - 2026-11-07

### Fixed

- Windows 上 `plugin reinstall` 把自带插件误判为非自带源（`URL.pathname` 在盘符路径上产出 `/D:/…`，`existsSync` 恒 false）——改走 `fileURLToPath`；`doctor` 的桌面壳探测同款问题一并修复。`plugin info` 的风险构成从「read 3」改为机读友好的 `read:3`。

## [1.67.0] - 2026-11-07

### Added
- 插件生命周期闭环：`zkit plugin info <id>`（版本/动作/风险构成/配置痕迹/最近流水，--json 机读）、`plugin remove --dry-run`（预览将删目录/失去动作/--purge 清单/依赖方警示）、`plugin doctor <id>`（单插件体检：清单问题+依赖+配置权限+失败率）、`plugin reinstall <id>`（自带源一键重装）、`plugin bundled` 装完输出上手摘要（每插件动作数/风险/试跑命令）；全局 doctor 新增 settings/*.json 权限审计（0600 合规，按插件归属点名，Windows 跳过）。

- OS 级深链 `zerokit://插件.动作?字段=值`：桌面壳注册协议（macOS Info.plist / Windows+Linux 运行时注册），点击唤起壳并直达动作详情页（参数预填、不自动执行）；`zkit deep-link` 链接生成器（目标校验 exit 1、secret 参数明文警告）；Web UI 二维码双形态（网页链接 / zerokit:// 链接）；未知深链目标回列表并提示；`doctor` 报协议注册状态

## [1.66.0] - 2026-11-07

### Added

- HTTP API 面系统化：`/api/version` 独立端点（协议版本 api:1）；`/api/health` 扩展体检（插件计数/运行中任务/数据目录大小）；`/api/openapi.json` 机读描述（OpenAPI 3.1 子集）；全端点 method 校验（405 + Allow 头，方法表 33 端点与代码分支双向对齐）；错误响应统一 `{ok:false,error,hint}` 信封（46 处收敛）；`docs/reference/http-api.md` 全端点文档

## [1.65.0] - 2026-11-07

### Added

- 脚本化与自动化：`zkit exit-codes` 退出码契约速查（0 成功 / 1 值得重试 / 2 不要盲目重试）；`run --stdin <参数名>` 密钥走 stdin 不进 shell history；`--timeout <秒>` 覆盖清单超时；`--retries N --retry-delay S` 失败重试；`--format '{{ms}}ms {{rows}}行 {{key}}'` 轻模板输出
- 并发锁：同插件同动作互斥（`~/.zerokit/locks/`），等待约 20 秒、陈锁（>1 小时）可抢、`--no-lock` 逃生
- `zkit cron add/list/rm/run`：定时任务登记（0600 原子写）与补打；接线交给系统调度器（crontab / 任务计划程序），zkit 不自带守护进程；`docs/guide/scripting.md` 脚本化指南

## [1.64.0] - 2026-11-06

### Added

- 项目门面：仓库 topics（15 个真实关键词）与 description 校准（五个面 + 桌面壳 + 迭代/测试规模）；README 快速开始改用点分简写、补 Release 版本徽章、「下载安装包」节（三平台资产表 + 免构建 npm 路径并列）、「参与贡献」节（十条军规引用）；overview「一句话现状」重写对齐一百六十一轮

## [1.63.0] - 2026-11-06

### Added

- 维护者工具：`scripts/release-chain.sh` 发布链一条龙——CI 轮询（12 checks / 11+MERGEABLE 捷径）、merge 复核、tag 双确认与幂等保护、https→SSH remote 网络降级、release 资产等待；`feature <PR>` / `release <版本> <PR>` 两模式，`--dry-run` 干跑。CI-FAIL 即停（固化 v1.59.1 事故判据）

### Fixed

- 修复 `release-chain.sh` 在非 UTF-8 locale（CI 的 macOS runner）下 `$VER` 紧邻全角字符被 bash 3.2 读成更长变量名而报 unbound variable 的问题——变量与中文之间一律加大括号，并加 C-locale 回归测试；同时把 release 模式的分支守卫移到一切远端操作之前（detached HEAD 上误跑不再可能真推分支）

## [1.62.0] - 2026-11-06

### Added

- CLI：`zkit data usage`（数据目录分项容量表，`--json` 机读）与审计规模/最老记录年龄一行
- CLI：`zkit data junk`（垃圾识别：.tmp-* 安装残留、无清单孤儿目录、超保留数快照、.bak 审计备份只列不删）与 `zkit data clean`（默认干跑，`--yes` 真删，审计/历史/设置/.bak 不碰）
- CLI：`zkit data snapshots`（快照清点+大小，超 10 份提示清理）
- doctor：数据目录超 100 MB 时警告并指向 `zkit data usage / junk`

## [1.61.0] - 2026-11-06

### Changed

- 依赖养护：npm 三包（@modelcontextprotocol/sdk 1.32.2 / smol-toml 1.9.1 / pinyin-pro 3.29.5）、cargo minor-patch 组、GitHub Actions 依赖组与 setup-node 4→7 全部升到位（三平台 CI 全绿验证）

### Added

- CLI：`zkit completion bash|zsh|fish` 三 shell 补全——40+ 子命令、`run` 的点分动作候选（含 sysinfo.overview 全量）、`bookmark run/rm` 书签动态候选（新增 `zkit bookmark names` 机读端点）、`--keep` 枚举与常用旗标候选；zsh 版去除 python3 运行时依赖
- 修复：bash 补全的 `run` 候选此前因模板插值错误静默为空（写的是 `$(subsRunPlugins)` 字面量而非 `${…}` 插值），本轮修为构建时展开

## [1.60.0] - 2026-11-06

### Added

- 启动器：`?` 速查浮层全局化——任何页面（含动作详情/日志/集市）可唤起，并新增「当前状态」区（上下文/列表密度/排序/主题，看速查即知当前态）；键盘流段收口第五十二/六十九/七十轮全部键位（F/T/Y/E/X/M/d/r/Ctrl+./Ctrl+R 等）
- 启动器：列表→详情→返回的滚动位置记忆（虚拟列表多帧渲染后恢复，离开前的位置不再丢失）
- 启动器：命令面板占位文案升级——提示可搜动作、插件、页面与命令，`?` 键直达速查表

## [1.59.1] - 2026-11-06

### Added

- **`zkit run 插件.动作` 点分简写**——文档里大量 `run sysinfo.overview` 写法此前实跑报用法错（只认两段形式），现在两种写法等价；报错也点名插件本体（`nothere` 而非 `nothere.x`）
- **文档旅程一致性审计**——quickstart/README/START-HERE/man/cookbook 的命令逐条真跑校准：README 安装命令补 `--yes` 说明（交互确认是设计但文档没提）、quickstart 补点分简写说明、man 十二个核心命令与实现全对齐

## [1.59.0] - 2026-11-06

### Added

- **哨兵通知：`run --notify <cmd>`**——`--alert` 不满足时把稳定格式的告警行（`[ALERT] 时间 | 命令 | 规则 | 实际值`）经 stdin 交给外部命令（发邮件、写 IM、接 webhook 都行）；通知命令失败不吞告警（提示后仍 exit 2）；`--notify-file <path>` 变体追加写文件；与 `--watch` 可组合
- **审计保留策略：`logs --keep 30d`**——过期审计行删除前整体备份到 `logs/audit-<日期>.bak`，幂等可重跑（`permanent` 全保留）；坏行/无时间戳行保守保留
- **doctor 报审计规模**——记录条数与最老记录年龄（保留策略的决策依据）

## [1.58.0] - 2026-11-06

### Added

- **JSON 面板：大结果的结构浏览与路径定位**——交互模式 JSON 树视图（对象/数组折叠展开、叶子类型四色着色），节点悬停显示 JSON 路径、点击复制；大数组（>100 项）默认折叠为「N 项」占位、按需展开；深嵌套（>8 层）默认折叠深层；KV 视图旁「表格 / JSON 树」切换（按动作记忆）；JSON 视图态复制按钮复制格式化全文（issue #521）
- **CLI：`--path` 作为 `--jq` 的同义别名**——路径定位的直觉命名，交互模式定位后提示「已定位：路径」

## [1.57.0] - 2026-11-06

### Added

- `plugin lint` 质量分：`--score` 出 A–D 等级与改进建议 top3；`--all` 批量体检全部已装插件（分数升序，先修最上面的）；`--rule L13` 按规则号过滤；`--json` 附 score/grade
- `plugin doc` 头部带质量徽标（`质量：A（98/100）`），动作超过 6 个时自动生成目录（`--no-toc` 关闭）
- `plugin new` 模板注释段新增体检指引（lint --score / doc 两条命令）；plugin-spec 新增「常见症状 → 规则号」反查表

## [1.56.0] - 2026-11-06

### Added

- `plugin lint` 新增 L13–L20 八条规则：enum 参数缺 options（error）、chain 步骤 use 语法与被引动作的 output 声明（error）、chain 模板别名引用（error）、python 动作 encoding 提示（info）、timeout 合理区间（warn）、`{setting.x}` 引用未声明设置项（error）、`[[service]]` 缺 port/pidFile 检测手段（warn）、重复 action id（error）——把最近二十轮踩过的清单坑变成安装前的机器检查。

## [1.55.0] - 2026-11-06

### Added

- 首次运行引导：裸 `zkit` 在空数据目录（TTY）显示三步引导页（装示例插件 → 跑第一个动作 → 起界面），每步带可直接复制的命令，已完成的步骤打勾折叠；非 TTY 环境降级为三行纯命令清单（脚本可消费）
- `zkit hello`：随时查看引导进度（完成态实时检测）
- `zkit --skip-onboarding`：写 `~/.zerokit/.onboarded` 标记（0600 原子写），之后裸 `zkit` 回到紧凑帮助
- `zkit doctor --first-run`：只查引导相关三件事（插件装没装 / 历史非空 / server 日志存在），与完整 doctor 区分；未完成 exit 1，可接脚本

## [1.54.0] - 2026-11-06

### Added

- 首次运行引导：空数据目录下裸 `zkit`（TTY）显示三步引导页（装插件/跑动作/起界面，完成步打勾折叠，命令可直接复制）；非 TTY 输出三行脚本友好命令清单
- `zkit hello`：随时查看三步进度（完成的打 ✓）
- `zkit --skip-onboarding`：跳过引导并记住（`~/.zerokit/.onboarded`，0600）
- `zkit doctor --first-run`：只查引导三件事的轻量体检（全完成 exit 0，否则 exit 1）
- `run --diff`：与上次同命令执行的结果对比（基线按命令指纹存 `~/.zerokit/baselines/`；首行提示首次执行）
- `run --alert '表达式'`：结果断言哨兵（`列>80`、`值=x`、`ms<500`；满足 exit 0，不满足 exit 2 带实际值——脚本/定时任务可直接当条件用）
- `run --watch N --diff`：轮询中无变化的轮次不再刷屏（打点表示活着）
- `zkit ui --log`：server 请求日志落 `~/.zerokit/logs/server.log`（启动行含端口与 pid；请求行 method path status ms，query 参数剥掉——脱敏）
- `zkit logs server [--tail N] [--follow]`：查看/跟读 server 日志

## [1.53.0] - 2026-11-06

### Added

- `zkit history` 新增 `--grep <词>`（命令行子串过滤，含旗标值）与 `--since Nd/Nh/today`（时间档过滤），与既有 `--plugin/--action/--today/--json` 自由组合
- 新增 `zkit bookmark`：常用命令组合起别名沉淀——`add <别名> <历史编号|命令行> [--note 备注]` / `list [--json]` / `rm` / `run`；存储在 `~/.zerokit/bookmarks.json`（0600 原子写）
- `zkit history --rerun-last`（`!!` 同义）：一键重跑最后一条成功命令
- `zkit history` 默认视图现在展示失败条目（✓/✗ 标记），非交互终端追加「一键重跑」提示行

## [1.52.0] - 2026-11-05

### Added

- `zkit run --calc 新列=表达式`：计算列（已有列名、数字与 `+ - * /`，可加括号；如 `--calc 内存MB=内存/1048576`）。
- `--where 条件`：行过滤，三形态 `列>5` / `列=值` / `列~子串`，可重复按序应用。
- `--rename 旧列=新列`：显示层列改名（不影响 `--json` 原始数据）。
- `--pipe "shell 命令"`：表格文本经 stdin 接外部命令（如 `--pipe "grep -i mac"`）；与 `--quiet`/`--json` 互斥。
- 输出旗标组合顺序固定并在 `--help` 说明：jq → where → calc → rename → pick → sort → uniq → head → sum → pipe；负例（未知列/除零/坏表达式）都带「→ 怎么改」提示。

## [1.51.0] - 2026-11-05

### Added

- 压测脚本 `scripts/stress.mjs`：并发 8 动作（seq 无串台）、失败混入审计不丢行、3×2MB 大输出并行（溢出落盘各自独立）、3 进程并发写审计无交叉半行；`--quick` 最小档供测试调用。
- `scripts/bench.mjs` 补稳定性段：4 并发轻量探针（avg/max 耗时），完整压测指向 stress.mjs。
- `test/stress147-smoke.mjs` 10 项：并发/审计原子/落盘独立性实测 + 事件委托与 interval 配平的泄漏判据静态断言（addEventListener 数字不是泄漏判据——重建式渲染里旧节点随 innerHTML 整体 GC）。
- 修复大输出溢出落盘的竞态：spill 流 `end()` 不等落盘就 resolve，CLI 路径立即退出时 2MB 级文件还在内核缓冲里，下游读到 0 字节（并发 3×2MB 实测第 3 个文件 0.0MB）——现在挂 finish 回调再返回。

## [1.50.0] - 2026-11-05

### Added

- 质量护栏十项（人肉纪律机器化）：CHANGELOG 格式断言（[Unreleased] 空行三次事故的根治）进 lint.sh；文档测试数字同步断言（overview/START-HERE 与 test/ 实际文件数一致）；docs 本机绝对路径红线扫描；START-HERE 版本行 === package.json 断言；`scripts/verify-remote.sh` push 后远端复核 + tag 前双确认（对象存在 + 远端 main HEAD）；U+FFFD 扫描进 lint.sh；提交信息 subject 与 body 必须空行分隔

## [1.49.0] - 2026-11-05

### Added

- deep 文档补全：新增《插件运行时》（进程模型/占位符参数级展开/常驻宿主原理与适用边界/超时与输出上限两层硬顶/审计流）与《安全边界》（风险三档威胁模型/MCP 授权链路/供应链快照能与非能/沙箱声明能与非能/密钥明文的诚实说明）两篇深读文档；index 导读页坑位替换为真链；quickstart 与 plugin-spec 补交叉链；已知差距表销账

## [1.48.0] - 2026-11-05

### Added

- `plugin new --from <目录>`：从现有插件清单复制起步（自动换 id/name），适合「照着 quick 写一个」的场景
- `plugin lint` 每条告警附「怎么改」修复指引（L01–L12 全覆盖）
- `plugin doc --md <file>`：文档直接落盘，不用重定向
- `plugin publish-ready` doctor 式逐项汇总（清单/版本/risk/描述/打包 5 项 ✓/!/✗）
- `plugin pack` 出目录不存在自动创建；无 README 的插件打包时自动补一份生成的文档
- 模板质量提升：新插件首跑 `plugin lint` 即零告警（补长 description、match 示例）；cookbook 新增「发布前自查清单」一节

## [1.47.0] - 2026-11-05

### Added

- CLI 输出与体验打磨：`--help` 头部加分节索引与 `zkit man` 指引；未知命令建议附一句话说明；修复 `list --json` 不带 `--brief` 时机读旗标被吞的缺陷，brief 补 `lastRun` 字段（审计驱动）；`doctor --fix` 执行后补「修了什么/没修什么」摘要；长表格（>50 行）末尾提示 `--head N` / 管道翻页；`config` 概览每插件补「最近用到」相对时间；`allow add` 授权前显示风险人话与实际动作名

## [1.46.0] - 2026-11-05

### Added

- 移动与窄屏体验：≤720px 详情页底部拇指操作条（← 返回 / ▶ 执行，safe-area 适配）；列表惯性滚动 + 窄屏隐藏滚动条；触屏目标 ≥44px；无键盘设备隐藏快捷键提示条；列表下拉刷新手势（64px 阈值松手触发）；720–1080 过渡区「展开双栏」提示条；表格可横滑渐隐提示（首次滚动消失）；命令面板窄屏全屏化；hover:none 下悬停效果退化为按压效果。新增文案全部走 I18N 双语键

## [Unreleased]

### Added

- **JSON 面板：大结果的结构浏览与路径定位**——交互模式 JSON 树视图（对象/数组折叠展开、叶子类型四色着色），节点悬停显示 JSON 路径、点击复制；大数组（>100 项）默认折叠为「N 项」占位、按需展开；深嵌套（>8 层）默认折叠深层；KV 视图旁「表格 / JSON 树」切换（按动作记忆）；JSON 视图态复制按钮复制格式化全文（issue #521）
- **CLI：`--path` 作为 `--jq` 的同义别名**——路径定位的直觉命名，交互模式定位后提示「已定位：路径」

（下一版攒着）

## [1.45.0] - 2026-11-05

### Added

- `plugin lint` 新增 L13–L20 八条规则：enum 参数缺 options（error）、chain 步骤 use 语法与被引动作的 output 声明（error）、chain 模板别名引用（error）、python 动作 encoding 提示（info）、timeout 合理区间（warn）、`{setting.x}` 引用未声明设置项（error）、`[[service]]` 缺 port/pidFile 检测手段（warn）、重复 action id（error）——把最近二十轮踩过的清单坑变成安装前的机器检查。


- 新增「最近活动」面板（#/activity）：审计数据驱动的执行健康时间线——成功率/平均耗时/最慢动作统计卡、逐条执行行（失败可展开错误摘要）、按插件过滤、慢执行（>1s/>3s）分档着色；命令面板与设置抽屉双入口

## [1.44.0] - 2026-11-05

### Added

- **MCP 资源面第三波（只读快照）**：新增 5 个 resources——`zerokit://runs`（最近 20 条执行：时间/动作/成败/耗时/caller）、`zerokit://runs/<插件.动作>`（该动作最近 10 条）、`zerokit://audit`（最近 30 条审计含 denied 与决策理由）、`zerokit://watch`（监控注册表快照）、`zerokit://timers`（定时任务与下次触发，paused 标注）；resources/list 每个资源带一句人话 description；未知 URI 的报错列出全部可用资源（此前只说「不认识」）

## [1.43.0] - 2026-11-05

### Added

- **插件能力速查卡**：插件主页顶部新增风险构成（只读 N · 变更 N · 高风险 N）与关键词 chips（点击直达搜索）；动作行补参数摘要（必填/可选/🔑 密钥标记）、🖥 带界面徽标、上次执行相对时间（无记录显示「还没跑过」）；「复制 doc」按钮与导出能力清单共用同一份 Markdown（含参数摘要与界面标注）

## [1.42.0] - 2026-11-05

### Added

- **定时任务执行历史**：每次触发落盘一条（时间/成败/耗时/输出快照 2KB/触发来源 auto·manual·catchup），每任务封顶 20 条；`zkit timers history <key> [N]` 人读、`zkit timers list --json` 增 `lastRuns`；面板历史弹层合并持久史与会话史，失败条目行首红点、输出快照与错误可展开；`GET /api/timer-runs`

## [1.41.0] - 2026-11-05

### Added

- **集市装机自检**：安装完成后立刻挑一个「只读且零必填参数」的动作真跑一次，把「装上了」和「装上且能跑」区分开（运行环境缺依赖、清单命令在本机不存在，此前要到第一次执行才暴露）；安装反馈带自检结论与耗时；详情页「⋯ 更多」加「🔍 装机自检」随时重跑；无可自检动作（全 mutate/全必填）显式说明跳过原因，自检绝不产生副作用；`POST /api/plugin/selfcheck`；安装按钮三阶段进度（拉取校验 → 落盘 → 自检）

## [1.40.0] - 2026-11-05

### Added

- **备份与恢复面（完整迁移一台新机器）**：插件清单进备份信封（id/来源/版本）；导入预览三类视图（可恢复键 / 需重装插件 / 不随备份走的运行态）；插件配置随备份走且 secret 值不落盘（键名规则 + 服务端明文不可得双保险）；导出文件名带插件数（`zerokit-backup-YYYYMMDD-HHmm-Np.json`）；导入后自动恢复配置 + 按来源装回插件并给恢复报告；CLI `zkit backup --out` / `zkit restore --file [--dry-run]`

## [1.39.0] - 2026-11-04

### Added

- 桌面壳健壮性第二波：记忆位置落在已拔掉的显示器上时钳回主屏；托盘菜单加「重新载入界面」与开发者工具（debug 构建）；tooltip 显示版本与端口；窗口标题带版本号；单实例守卫（二次启动聚焦已有窗口）；接入 autostart 插件（能力已授权，UI 开关随后续版本）；壳内启动检查新版本并在抽屉出升级横幅（断网静默）

## [1.38.0] - 2026-11-04

### Added

- 深读层自学化起步：`docs/deep/design.md` 补导语块/篇内目录/三处「记住这条」callout/尾部交叉链，新增 `docs/deep/index.md` 导读页；check-docs 新增 deep 代码块 `file=` 标签路径校验

## [1.37.0] - 2026-11-04

### Added

- 监控面板自刷新：采样计数/变更次数/相对时间/成败点阵 2 秒节流就地更新，不用重进面板（此前面板显示的是打开那一刻的快照）
- `zkit doctor --trend`：最近 8 次体检的错误/警告趋势表与判读（错误升/警告升/平稳）
- `doctor --json` 与启动器环境自检页新增 `trend` 字段（rows+verdict），CLI 与 UI 三处同源

## [1.36.0] - 2026-11-04

### Added

- 监控通知链路补全：变化通知带 5 分钟节流与点击跳转 `#/watch`，无权限时降级面板提示；`#/watch` 面板新增「通知记录」小节（最近 10 条，静默/节流状态可追溯）与「静默时段」设置（HH:mm，支持跨午夜）；每个监控可单独开关通知（默认开，随 watch.json 持久化）
- `zkit watch list [--json]`：读 `watch.json` 输出监控明细（interval/runs/changes/lastChanged/notify），机读友好
- `zkit doctor` 带监控在册数与通知权限说明

## [1.35.0] - 2026-11-04

### Added

- 详情页深耕（第一百三十一轮）：参数默认值徽标（有 default 且未预填时标注）、enum/select 取值提示行、动作健康徽标（近 20 次成功率 ✓/⚠/✗/新）、插件信息条（版本 · 来源 · 装于）、依赖状态行（插件依赖/命令依赖）、上次执行卡补耗时、secret 参数 👁 明文切换（autocomplete=off）、超 6 行长描述折叠（展开全部/收起）。

## [1.34.0] - 2026-11-04

### Added

- 命令面板打分 v2：拼音/首字母缩写/中文子序列兜底命中，每条结果显示命中信号徽标（精确/前缀/拼音/最近…）。
- 面板最近使用：用过的小幅加权不压过精确命中；顶部最近 chips 一键重查；空态显示「共 N 条命令 · M 个动作」计数。
- 面板支持无前缀 `插件.动作` 直达详情（`;` 前缀语法保留）；Esc/遮罩关闭把焦点还给触发前元素；面板宽度自适应内容（上限 720px）。

## [1.33.0] - 2026-11-04

### Added

- `zkit runs` 执行历史消费面：`list`（最近 N 次一览，`--limit`/`--json`）、`show <序号>`（单条完整 + `--replay` 走完整执行链路含风险确认）、`export`（JSONL 导出）、`gc --days N`（保留近 N 天，`--yes` 执行）。
- `doctor` 新增 `historyStore` 段：执行历史条数/字节/最老一条时间。
- 启动器日志详情给出「CLI 重放」命令行；`Ctrl+R` 快速重放最近一次执行（确认弹层）。

## [1.32.0] - 2026-11-04

### Added

- `mcp tools --markdown`：工具清单导出 Markdown 表（AI 客户端接入文档直接贴）
- `mcp allow --dry-run`：显示将授权什么（动作/风险/TTL/将执行的命令）但不落盘
- `mcp status` 授权到期预警：3 天内到期的条目标 ⚠ 并汇总续期命令——授权悄悄过期是「AI 突然全失败」的头号原因

### Changed

- 大结果截断提示附恢复路径（「完整结果：CLI 加 --full…」+ 约略行数）——模型被截断后知道怎么拿全量
- 并发护栏（busy）附当前在途计数与按拥挤度换算的等待毫秒
- 工具描述中 enum 参数的取值展开（如「取值 2 | 8 | 10 | 16」）——模型不再猜取值范围

## [1.31.0] - 2026-11-04

### Changed

- 测试提速：删掉 batch98/devweb86/doctor84 三个测试里「起前台 ui server 挂满 timeout」的病灶（全量 29 分钟 → 2 分钟）；`--retry` 退避测试加 `ZEROKIT_RETRY_MS` 钩子，测试内 10ms 档
- `scripts/test-all.mjs` 新增 `--changed`：按 git diff 与 IMPACT_MAP 只跑受影响的测试（test/ 文件映射自身；scripts/.github 基建改动走全量并说明）
- CHANGELOG 瘦身：主文件只保留近 12 个版本段，更旧的搬进 `docs/reference/changelog-archive.md`（一次性迁移 70 版）；`release-prep` 归档时自动执行搬运
- 新增 `scripts/README.md`：七个脚本各一句话说明与维护约定

### Fixed

- 测试套件防进程增殖护栏：测试文件内禁止再 spawn 跑测器（曾因自递归 spawn 指数增殖 node 进程拖垮整机）；maint127-smoke 加自检断言锁死

## [1.30.0] - 2026-11-02

### Added

- 设置项 `min`/`max`：清单级校验（类型不符/区间倒置/默认值出域报错）+ 运行时拦截（「port 不能小于 1024（收到 80）」）
- `zkit config diff`：只列改过的设置（「8080 → 9000」），`--json` 机读
- `zkit config history`：配置变更流水（谁在什么时候把什么从什么改成什么；密钥不落值，500 条上限）
- `zkit config reset <键>`：单键回默认值
- `path` 类型设置的相对路径提示（运行时按插件工作目录解析的 warn）
- 启动器设置区保存后即时刷新（已设置/未设置徽标与新值马上可见，不用关开一次）

### Changed

- `config get --reveal` 安全门：只在本地终端允许——输出被管道/重定向时拒绝（防明文被采集）

### Fixed

- 启动器设置区「已设置/未设置」徽标从 v0.3.0 起恒显示「未设置」——前端读的 `set` 字段从未被 API 提供；本轮补上 `PublicSetting.set`

## [1.29.0] - 2026-11-02

### Added

- `zkit plugin health <插件>`：单插件深度体检——清单错误/依赖缺失/动作风险构成/最近 50 次执行成功率（来自审计；没跑过不冒充 100%）；异常时退出码 1
- `zkit plugin doctor-lost`：失联插件处置（目录在、清单没了）——列出上次来源与两条出路（重装/清掉）；失联事件进安装流水
- 失联插件从正常列表隔离（此前表现为「1 个加载失败」噪音——失联有专门的面，正常浏览不再被干扰）；`plugin remove` 对失联目录有直删兜底
- `zkit plugin remove --purge`：连数据目录里的插件配置一起清（默认保留——「重装即恢复」是既有承诺，全清要显式要）
- `zkit plugin update --check`：只查不装（与 --dry-run 同路）
- 启动器插件主页健康徽标（✓ 健康/⚠ 注意/✗ 异常；悬停看原因摘要）

## [1.28.0] - 2026-11-02

### Added

- `zkit run --profile`：耗时分解三段（spawn / 首字节 / 总时长）——「插件慢是启动慢还是跑得慢」一眼可判；`--json` 同步带 `timing` 字段
- `zkit run --measure N`：只读动作连跑 N 次出对照表（每行三段耗时+中位行标出）；非只读拒绝
- 超时/超限被杀时保留已收到的部分输出（此前整体丢弃——跑了 9 秒的进度日志不该因为第 10 秒超时消失）；CLI `--json` 带 `partial` 字段、结果卡示「被杀前已输出的部分」
- 非零退出码在 CLI（`exit=N` 行）与结果卡可见——此前 data 成功渲染时退出码完全隐形
- 结果卡 stderr 分流：成功时警示输出也折叠示出（此前只在失败卡里）；审计记录带 stderr 前 500 字符（排障最值钱的一段）
- `zkit logs --slow N`：只看耗时超 N 毫秒的执行（慢动作猎枪）；日志行带耗时（慢于 3s 标 ⏱）
- `zkit mcp --dry`：dry-run 的别名（进用法提示）

## [1.27.0] - 2026-11-02

### Added

- 结果区键盘还债：KV 表也进 j/k 选中域（此前只有数据表），Enter 复制适配 KV（取值列）与 Shift+Enter（整行 JSON）
- 长 JSON（浅对象 >40 行）按段折叠——`jsonFoldSpans` 算缩进配对段，details/summary 原生可聚焦可读屏
- 结果对比视图差异行加 ▲ 标记（aria-label「有差异」）——不只靠黄色底色，色弱可辨
- 表头 `aria-sort` 状态（ascending/descending/none）
### Changed

- 速查浮层（? 键）核实已有并保持——本轮不动

## [1.26.0] - 2026-11-02

### Added

- 集市卡片源健康徽标（绿=索引正常 / 黄=超 30 天未刷新 / 红=读不出——浏览时不碰网络，只读本地缓存判断）
- 集市登记表带动作数与风险构成（buildIndex 摊开 actionCount/riskMix：买前看清几读几写几毁；旧登记表无该字段优雅降级）
- 安装成功提示带「查看插件主页」深链按钮——装完第一件事就是去看装了什么
- 插件主页来源行显示集市源仓库地址（market 安装时把集市 URL 记进来源文件）
- `zkit market info <集市名>`：单源详情——登记表逐插件列动作数/风险构成/已装标记；负例带「是不是想找 X」提示
- 集市空态升级为「教一步」引导（怎么把本仓库当集市、market.json 是什么）

## [1.25.0] - 2026-11-02

### Added

- web 插件桥新五条能力：`zkit.getActions()`（动作列表自建菜单）、`zkit.storage`（每插件 64KB KV 宿主代存，sandbox 里没有 localStorage）、`zkit.copy(text)`（走宿主剪贴板）、`zkit.onTheme(cb)`（主题/字号/语言变化即时推）、`zkit.onProgress(cb)`（run 阶段事件 started/done）
- 消息协议新增 storage/copy/theme/run:progress 四组消息（旧页面不认识自动忽略，协议兼容）
- demoweb 演示板扩到十张能力卡；文档 plugin-spec web 节同步五条新 API

## [1.24.0] - 2026-11-02

### Added

- `run --retry N`：只读动作失败后指数退避重试（1s/2s/4s，钳 0–5 次）；非只读动作拒绝该旗标——重试副作用动作等于放大风险
- `run --avg N`：连跑 2–10 次报 min/avg/max 耗时——给性能敏感的动作一个一行结论
- `audit --follow --json`：跟读流改为 JSONL（每行一个对象）；纯 `--json` 快照仍是一次性信封
- `stats --action <插件.动作>`：单动作视角——次数/成功率/p50/p95/最慢/最近一次执行
- `audit --export csv`：审计记录导出 CSV（与启动器日志页导出同口径：ts/decision/caller/plugin/action/ms/error）
- `market doctor`：全部集市源探活——index 读不出红✗、空登记表黄标、超 30 天未更新提示

## [1.23.0] - 2026-11-02

### Added

- 启动器：八个面板（日志/统计/体检/集市/监控/简报/性能/帮助）顶部一句话说明——每个面板自己解释自己
- 帮助中心「三分钟上手」清单：四步（跑首个动作/收藏/换主题/开监控），做一步勾一步，进度存本地
- 帮助中心「内置插件速查」：全部内置插件一句话用途+深链直达插件主页
- 帮助中心主题搜索框：按关键词即时过滤主题
- 统计面板「最近 7 天」一句话趋势（↑/↓/持平，周一起算）
- 监控/定时空态升级为「教一步」引导文案
- doctor 补齐最后两处无 hint 的问题行（设置项读不出/值不合法现在也带怎么办）

## [1.22.0] - 2026-11-02

### Added

- 启动器：设置抽屉新增「存储占用」只读统计（zerokit.* 键的字节数与键数，一眼看清本地数据体量）
- 启动器：结果页签超过 4 个时显示总数徽标，长页签栏不再数不清
- 启动器：详情页头部吸顶（滚动参数表时执行按钮始终可见）
- 启动器：#/perf 性能面板每 2 秒自动刷新（离开面板自动停）
- 启动器：批量执行整篮完成后浮条自动收起，只留汇总卡
- 启动器：固定页签时连同备注一起复制

### Fixed
- 批量执行自 v1.5.0 起每项都被服务端 403 拒绝（请求头名写错 `x-zk-token`，服务端校验 `x-zerokit-token`）——批量从未真正成功跑完过，本次修复并加回归断言
- 批量执行暂停/继续功能因 `shouldPauseBatch` 未导入在前端直接抛 ReferenceError 且被静默吞掉——已在 import 清单补齐并锁死

## [1.21.0] - 2026-11-02

### Added
- 装时快照统一：addFromDir（集市/git/本地目录）与 bundled 安装全部写 `.zk-integrity.json`（此前只有 toolpack unpack 写）——verify/doctor 复验覆盖从部分插件到全部
- 快照带 `at` 时间与 zerokit 版本（追溯装的时候是什么环境）
- `plugin add <目录> --replace`：显式升级（备份式替换，快照随之重建）
- doctor 供应链段显示复验覆盖计数（如「13/13 个插件复验通过」），无快照插件清零

### Fixed
- `plugin pack` 打包时把本机安装来源记录 `.zerokit-source.json` 一并打进 zip——unpack 后 verify 永远报「被删除」，属包装内容污染

## [1.20.0] - 2026-11-02

### Added

- `plugin update --dry-run`：升级前摊开完整 diff——新增/移除动作、参数增删、风险升级、执行体大换血警示，未落盘直接返回
- 升级确认前展示完整 diff（此前只有动作名增删；同名动作的风险升级 read→mutate→destructive 单列 ⚠ 警示）
- rug-pull 检测：同名动作执行体（run 命令）被整体替换 ≥60% 且 ≥2 个时提示「动作名没变、命令全换」
- `plugin history --plugin <id>`：只看单个插件的装/升/卸流水
- doctor 供应链段点名 `plugin.toml 被手改过`（与装时快照对照，改清单比改资源文件危险得多）
- `upgradeDiff` 家族三纯函数（fullUpgradeDiff/rugpullCheck/manifestDrift，src/core/update116.ts）

### Fixed

- 升级 diff 此前排在确认门之后（非交互环境永远看不到就要 --yes）——挪到确认之前，人看着 diff 决定

## [1.19.0] - 2026-11-02

### Added

- 安装成功摘要：装完立刻摊开「N 个只读、N 个会改动、N 个不可逆」与需留意的动作清单（CLI `plugin install`，集市与自带示例两条路径一致）
- `plugin history`：安装/升级/卸载流水（`logs/installed-history.json`，最近 200 条）
- 卸载预览：`plugin remove` 先列出将失去的动作数与反向依赖，并说明持久数据保留
- 市场搜索版本差：已装插件在 `market search` 结果里标 `✓ 已装同版` / `↑ 可升级`
- 升级后参数面提示与新版流水记录（`plugin update` 成功后）
- `upgradeDiff` 等六个安装体验纯函数（src/core/install115.ts）

### Fixed

- 自带示例插件（bundled）安装此前绕过风险确认，非交互环境直接装上——现与集市安装走同一道 `--yes` 门

## [1.18.0] - 2026-11-02

### Added

- 批量篮按动作分份：切换动作自动换篮，各动作篮子互不污染、回来还在
- 批量队列暂停/继续（跑完当前项后停）；行级状态悬停可见失败原因
- 批量清单双格式：`key=value` 与 `--key value` 旗标写法都认，引号含空格、`#` 注释、逐行报错带行号
- 批量导出复制行格式清单；导入支持从剪贴板直接读（动作不存在跳过计数）
- `zkit run --batch <file>` 从文件批量执行（同一套清单格式），逐项 `[N/M]` 进度、汇总行、有失败退出码 1

### Fixed

- 「顺序执行」按钮点击无效：事件监听把 Event 对象当第一参传入，`runBatch` 误入「重跑失败项」分支后因非数组提前返回——自第九十八轮签名扩展起就坏了，CDP 深挖暴露
- 批量浮条在浏览态加入篮子后不换篮：`Alt+点击` 仍写全局单份篮，与详情页换篮逻辑不一致

## [1.17.0] - 2026-11-01

### Added

- 日志页时间范围四档（全部/今天/最近 7 天/最近 30 天），与 CLI `--since` 同语义
- 日志导出 JSON（与 CSV 同筛选：时间范围/决策/插件/关键词全带上）
- `zkit logs --plugin <id>` 按插件过滤；`--since today|7d|30d` 时间范围，附命中统计行

### Changed

- 日志页 CSV 导出补齐时间范围与插件筛选——此前导出会漏掉这两项，导出的不是所见
- 审计筛选统一走 `filterAudit` 纯函数（UI/导出/CLI 同一套语义）

## [1.16.0] - 2026-11-01

### Added

- 搜索结果记忆化：同一搜索词直接命中缓存（列表版本失效），拼音打分不再每次全表重算
- 列表入场动画只在首进/切视图播放，搜索重排与筛选切换不再重放
- 运行状态轮询在非「运行中」视图只更新顶栏胶囊，不再重排隐藏面板

## [1.15.0] - 2026-11-01

### Added

- 搜索结果记忆化：同一搜索词直接命中缓存（列表版本失效），拼音打分不再每次全表重算
- 列表入场动画只在首进/切视图播放，搜索重排与筛选切换不再重放
- 运行状态轮询在非「运行中」视图只更新顶栏胶囊，不再重排隐藏面板
- 应用自更新检查：`zkit update --check|--apply`（GitHub Releases 渠道；apply 只下载安装包到临时目录并给安装指引，绝不静默替换）与 `--json` 机读形态
- 启动器新版本提示条：内核 `/api/update-check` + 前端 24h 节流（「稍后」三天后再提醒、✕ 本次会话不再弹），检查失败静默不打扰
- `doctor` 报告当前版本/最新版本一对（`app.current`/`app.latest`，latest 走 5 分钟缓存不拖慢体检）

## [1.14.0] - 2026-11-01

### Added

- 安装包瘦身：构建时剔除 node_modules 里的类型声明与源映射（`.d.ts`/`.map` 等，Node 22 类型擦除只读 `.js`），生产依赖树 48MB→26MB，安装包体积显著下降
- 桌面壳无 Node 引导页：检测不到 Node.js 时显示平台对应的安装命令（可点击复制）与官网链接，不再只是一行报错
- Node 版本过旧提示：找到 node 但低于 22.18 时给出当前版本、路径与升级命令
- 启动屏显示壳版本号（等待内核时不再是干等）

## [1.13.0] - 2026-11-01

### Added

- **桌面安装包**：Release 现在附带三平台安装包（macOS Apple Silicon dmg / macOS Intel dmg / Windows x64 NSIS exe），全部在 CI 流水线构建（tauri-action，SHA pin），不在本地打包上传。内核（src/web/plugins/生产依赖）随安装包分发，装完即用（仍需本机 Node ≥ 22.18）。

## [1.12.0] - 2026-10-31

### Added

- 错误知识库双语化：ERROR_BOOK 七类错误与兜底的标题/下一步建议支持语言表注入（classifyError(text, T)）；errorReport 报告头改英文（贴 issue 可搜索）；batchSummary 汇总与结果失败徽标双语；白名单净减 20 行。

## [1.11.0] - 2026-10-31

### Added

- 启动器 i18n 还债第七波：操作反馈（复制/保存/导出/打开/检查等 33 键）、面板标题（时间线/简报/监控）、按钮 title 与散点文案迁入语言表；白名单净减 47 行。

## [1.10.0] - 2026-10-31

### Added

- 启动器 i18n 还债第六波：帮助中心六主题、快捷键速查 17 条、页脚 title、散点文案迁入语言表；`data-i18n-title` 机制；修复从面板 hash 导航回列表态不收面板的缺陷。

## [1.9.0] - 2026-10-31

### Added

- 启动器 i18n 还债第五波：搜索「为什么命中」解释表、表格骨架（行数/小计/加载全部）、右键菜单、监控与定时弹窗、导入与对比反馈迁入语言表；whyLabel 支持语言表注入。

## [1.8.0] - 2026-10-31

### Added

- 启动器 i18n 还债第四波：详情页参数表单/历史区/趋势卡、结果操作区二十余按钮、⋯更多菜单、批量篮浮条、监控条全部迁入语言表；英文档详情页与结果区不再中英混排。

## [1.7.0] - 2026-10-31

### Added

- 启动器 i18n 还债第三波：设置抽屉链接、数据/配置档组、统计页、审计日志页、环境自检页文案全部迁入语言表，英文档这些页面不再中英混排；语言切换按钮改单语文案。

## [1.6.0] - 2026-10-31

### Added

- 第一百零二轮（i18n 还债第二波）：列表分组头悬停提示与筛选 chips、空态建议三件套（去集市/问 AI/试试这些）、最近执行/最近搜索标题、监控反馈五条（开启/停止/自动停/告警标题）迁入 I18N；白名单净减 6 行（1344→1338）。

## [1.5.0] - 2026-10-31

### Added

- 第一百零一轮（i18n 还债第一波）：命令面板 15 条命令迁入 I18N（稳定 id 匹配，切语言后历史命令仍可执行）；执行反馈系列（配置档/分栏/布局/字号/范围清除）、收藏反馈、搜索空态标题与指引迁入 I18N；硬编码白名单净减 27 行（1371→1344）。

## [1.4.0] - 2026-10-31

### Added

- i18n 体检工具 `scripts/i18n-scan.mjs`：扫描 web/ 硬编码中文，白名单显式记账（当前存量 1369 处，新增即挂 lint）
- i18n 扫描进 `lint.sh`：新增硬编码中文未登记即失败——负债只减不增的门闩
- 设置抽屉七大区（主题/强调色/字体/语言/AI/数据/分类清除/配置档）文案迁入 I18N 表，英文档完整渲染
- I18N 表区块在扫描器中整体豁免（表是中文文案的家，键对齐由 zh/en 键集断言把关）

## [1.3.1] - 2026-10-31

### Added

- 发布工具自愈：`START-HERE.md` 版本行加 `<!-- zk-version -->` 锚，`release-prep` 锚内替换，句式漂移不再挂 CI（此前连续三个版本挂过）
- `release-prep --check`：发布前第二道保险——锚存在、五处版本一致、CHANGELOG 无重复版本段
- `release-prep` 归档条目守卫与写盘复核升级为五处（含 START-HERE 锚内容）
- `check-docs` 新增锚完整性断言（开闭各一、锚内有版本号）

## [1.3.0] - 2026-10-31

### Added

- 启动器：批量执行实时进度——每项一行状态（排队/并行/完成/失败）+ 顶部「N 排队 / M 并行 / K 完成」计数，失败行点击进详情
- 启动器：批量完成写审计事件 `batch_done`（含各项 ok/ms），审计页可查
- 启动器：运行中面板在批量执行期间显示队列提示
- 启动器：批量条空队列时执行按钮禁用（双守卫）
- CLI：`zkit run --chain "插件.动作,插件.动作"` 跨插件顺序串跑——任一步失败即停；前一步输出经 `CHAIN_PREV` 环境变量传给下一步（插件在清单声明 `env_pass = ["CHAIN_PREV"]` 即可取到）

## [1.2.0] - 2026-10-31

### Added

- 结果表格：数值列人性化提示（整千毫秒→秒、1024 进制字节）与右对齐，同列最大值为底的迷你占比条
- 结果表格：首列连续同值段自动插小计行（段≥2 行且含数值列；>3 行给均值、短段给 Σ）
- 结果表格：右键单元格「只看『列 = 值』」一键等值过滤（小计行不参与）
- 结果区：双击结果标题写 ≤60 字会话注释（📝 徽标）；CSV 导出跟随当前筛选视图

## [1.1.0] - 2026-10-30

### Added

- 启动器：宽屏（>1080px）列表/详情双栏布局，分隔条可拖拽调节宽度（26%–60% 钳制）并记忆
- 启动器：布局三档预设（常规 38% / 宽列表 50% / 宽详情 30%），手动拖拽覆盖预设
- 启动器：双击列表项切换收藏（与星标按钮等价）；长按 Esc ≥600ms 清空搜索回列表态
- 启动器：Ctrl+= / Ctrl+- / Ctrl+滚轮三路统一调结果字号（小/中/大，记忆）
- 配置档：列表密度与布局（preset/pct）随快照走，换档连形态一起换
- 备份：`zerokit.layout.*` 键归入「外观与设置」组，导入导出覆盖布局

## [1.0.0] - 2026-10-30

### Added

- 首跑引导升级为四步：新增「仪表盘」一步（NetBar 一屏看全）；标题下加定位副标题「插件是能力包：一份清单，四个面」
- `zkit doctor` 首行输出版本号（与 package.json 同源；1.x 起附「1.0 稳定线：四面前」定位）

### Changed

- 1.0 收口：全站 25 处空态盘点——每处带 role=status 与下一步指引；README 快速开始链路（market add → search → install → doctor）新目录实测走通；START-HERE 版本号与断言数对齐

## [0.99.0] - 2026-10-30

### Added

- 失败结果卡升级：错误分类徽标（kind 直出）+「📋 复制报错」（分类+命令+环境三行+stderr 全文，贴 issue 一发入魂）
- stderr 折叠展示：默认末 5 行，点开全文（保留原始报错可搜索）
- 失败卡动作名近邻建议：「quick.ts2dat → 是不是想敲 quick.ts2date？」
- CLI 失败输出加分类前缀 `[kind] ⟐ 看起来是：…`（机器与人都能 grep）
- 失败卡上报分类到审计（`kind: fail-class`，fire-and-forget 不打断渲染）

## [0.98.0] - 2026-10-30

### Added

- 详情页「分享深链」升级：secret 字段永不进链接、空值不带、只带表单定义过的键（链接即表单）
- 结果区「📦 快照」导出 `.zkresult.json`：含插件/动作/版本/时间元数据，对方可导入回放
- 抽屉「导入快照」：选择 `.zkresult` 文件回放展示，外来快照标明来源与「重跑将在本机执行」
- 导入校验：非 zerokit 快照 / 缺 result / 坏时间戳各自报错拒绝
- 「调用方式」复制升级：命令块首行带注释 `# 插件名 · 动作名`
- 页面 `<meta name=zk-version>`：启动器壳向页面注入运行时版本（快照信封用）

## [0.97.0] - 2026-10-30

### Added

- `history --today / --plugin <id> / --action <插件.动作>`：执行历史过滤（可组合，`--json` 机读；过滤后 0 条有明确提示不静默）
- `stats` 概览行：总次数、成功率、最常用 top5、最慢 top5——数据早就有，就差摆出来
- 启动器日志页快捷过滤 chip：今天（本地零点锚定，与 CLI 同语义）+ 插件直达

## [0.96.0] - 2026-10-30

### Added
- `zkit which <插件> <动作>`：解析不执行——插件目录/风险/代入默认值后的完整命令行一屏看清
- `zkit env`：ZEROKIT_* 环境变量与数据目录一览（设没设、默认在哪、怎么重置）
- `zkit run --stdin-json`：从 stdin 读参数对象（`echo '{"text":"x"}' | zkit run quick b64 --stdin-json`），坏 JSON/数组/空输入拒绝
- `zkit history --csv`：执行历史导出 CSV（引号转义，直贴表格软件）
- 未知参数名给最近建议（`--tetx` → 「是不是想敲 text」）；`--help` 尾部补退出码语义（0 成功 / 1 失败 / 2 用法错误）；补全脚本覆盖新命令

- 首页仪表盘 `#/dash`：四宫格一屏看全——收藏磁贴（点击直达）/ 最近执行（跨动作 5 条）/ 监控状态 / 今日统计
- 顶栏「NetBar」按钮与命令面板「仪表盘」条目直达
- 三个空态分级引导（无收藏教收藏 / 无历史教跑第一条 / 无监控教开监控）

## [0.94.0] - 2026-10-30

### Added

- MCP 工具描述附健康徽标：最近审计的成功率（✓>90% / ⚠50-90% / ✗<50% / 新）与上次执行结果——AI 客户端选工具前知道「这个工具最近好不好用」
- MCP resources 面（规范原生）：`zerokit://plugins`（插件清单+风险构成）与 `zerokit://health`（体检摘要），只读，未知 uri 拒绝
- `zkit mcp dry-run --explain`：人话版——展开后的完整命令 + 风险含义 + 将写入哪里
- `_meta.server`：服务端版本与运行时长（uptimeSec），客户端不用试探
- 大表格结果摘要升级：「N 行 × M 列（列名…）+ 首行样本」，模型拿到形状而不是断头 JSON
- MCP 并发护栏：同一工具在途 >3 直接返回 busy + retry_after_ms（排队等于双双超时）
- 工具失败响应附 `retry_after_ms`（指数退避：1s 起、连败翻倍、上限 30s）

## [0.93.0] - 2026-10-30

### Added

- `zkit data inventory`：数据目录清单——每类的用途、条数、大小（人话，不是裸 ls），`--json` 机读
- `zkit data wipe --scope <类>`：分类清除（runs/settings/timers/cache/audit），预览先行，`--yes` 才动手
- `zkit data stats`：数据面统计（历史条数/设置数/定时器数/审计大小/最老记录时间）
- `zkit data export-scope --scope <类>`：分类导出清单（只导「有什么」不导内容——隐私面）
- 数据访问审计事件：`data:read` / `data:write` 进同一审计管道（caller 标 CLI/UI/MCP/watch）
- 启动器设置抽屉「分类清除」分组：执行历史/搜索历史/结果快照/定时任务四类，带条数徽标，清前确认

## [0.92.0] - 2026-10-30

### Added

- 插件依赖健康态：`zkit plugin deps <id>` 输出每个依赖的版本与满足状态（版本区间声明接口预留）
- `zkit doctor` 缺依赖报错带「受影响动作数」；新增图级检查——依赖成环直接报错并给出环路径
- `zkit plugin update` 升级顺序提示：被依赖的插件先升（拓扑序），反过来升会留下「新链旧环」窗口
- `zkit market lint` 对 `path:` 本地源提示不可分发（其它机器装不了）
- `plugin deps`/doctor 依赖检查升级为拓扑序与环检测双保险（安装前提示交叉依赖）

## [0.91.0] - 2026-10-30

### Added

- 开发者面板 `#/dev`：dev 链接插件的清单摘要、文件树、沙箱控制台（最近 30 条透传）与文件变更提示
- `plugin dev <目录> --web`：进入 Web 开发模式，提示宿主页地址与沙箱资源即改即生效
- `/api/dev/status`、`/api/dev/poll`：dev 插件探测（symlink）、清单摘要与文件树、变更 stamp 轮询
- Web 沙箱 console/error 经桥透传到开发者面板（`zk-dev-console` 事件，含 warn/error 分级）
- dev 链接下的执行审计标记 `source: dev`，与真实安装来源区分

## [0.90.0] - 2026-10-30

### Added

- 命令面板收录全部页面路由（16+ 条）与操作命令（切主题/切语言/导出备份/清搜索历史），每条带描述与快捷键徽标
- 面板分组展示：空查询按「页面 / 操作 / 动作与插件」分段；非空查询混排打分
- 数字快捷：面板打开时 1-9 直接选中对应序号条目
- Tab 补全：输入前缀唯一匹配时一键补全到完整条目名
- 最近使用记忆：页面与操作命令执行后排前（zerokit.cmdhist 保留 10 条）

## [0.89.0] - 2026-10-30

### Added

- `zkit doctor` 顶部新增三级汇总行（`✗N 项需处理 · ⚠N 项建议 · ✓N 项通过`），CLI 与 Web 同源同句
- 体检历史：每次全量体检摘要落 `~/.zerokit/logs/doctor-history.jsonl`（保留最近 50 条），Web 端展示最近 5 次趋势
- `zkit doctor --diff`：与上一次体检对比，只列新增 / 已解决 / 仍在
- 持续问题标记：同一问题连续出现时标 `⚠ 持续 N 次`（CLI 与 Web）
- `doctor --json` 新增 `summaryLine` / `history` / `diff` 字段

## [0.88.0] - 2026-10-30

### Added

- 失败输出补退出码语义：137/143（SIGKILL/TERM）、2（用法错）、128+n 信号段；未知码不硬猜
- 超时失败显示「实际 N s 撞上 M s 上限」对照与加档/查根因建议
- `history --failed` 每条失败附同动作最近 10 次成功率（偶发/必现一眼可辨）
- chain 失败输出断点位置：「整条链 N 步，断在第 K 步」
- 命令拼写建议升二级候选：首选 + 「也可能是：a / b」

## [0.87.0] - 2026-10-30

### Added

- `zkit data snapshot`：把可迁移配置（设置/授权/定时器/监控）打包成单文件 `.zksnap` 快照，secret 默认脱敏导出（`--with-secrets` 显式携带）
- `zkit data restore <file>`：恢复快照，已存在文件默认跳过（`--overwrite` 覆盖）；恢复前 `zkit data list` 可预览内容清单
- `zkit data diff <file>`：对比快照与当前数据目录（缺/多/改分组）；`zkit data path` 一行打印数据目录

## [0.86.0] - 2026-10-30

### Added

- **插件供应链安全（第八十一轮）**：`zkit plugin unpack --strict` 拒绝无完整性清单的包（默认警告放行，向后兼容旧包）；无签名包装完仍生成装时快照，`zkit plugin verify` 照常复验。
- `zkit doctor` 供应链完整性段：全量复验已装插件，被改动/被删文件的插件点名（`--json` 的 `integrity` 字段机读）；重装即可恢复可验证状态。
- `zkit list --brief` 每个插件带 `installedFrom`（来源类型+地址+日期）——「这个插件哪来的」不用翻数据目录。
- `zkit market list` 来源标签：`[本地]`（path 源）/`[git]`（远端仓库），market add 登记时记录。

## [0.85.0] - 2026-10-29

### Added

- **首次运行体验（第八十轮）**：`zkit welcome`——首次运行显示欢迎语、分级体检摘要（✗N 必须修 · ⚠N 建议 · ✓N 通过）、三步上手（装插件→跑 starter→起界面）、缺工具按平台给安装命令（win32 winget / macOS brew / Linux apt）；回访只报状态增量不重念三步；`--json` 机读（firstRun/summary/starterAction/missingTools/nextSteps）；starter 动作按平台推荐（win32→系统概况 / macOS→当前时间 / Linux→进程概览）；首次标记 `.welcomed` 落盘幂等。
- MCP 内建工具 `zerokit_welcome`：AI 客户端首次接入先调它拿环境摘要与上手路径（structuredContent 机读）；`zkit mcp tools` 列表与 server 同步含此内建项（`--risk`/`--plugin` 过滤时只列插件工具）。

## [0.84.0] - 2026-10-29

### Added

- **监控持久化（第七十九轮）**：监控配置与最近采样持久化到 `~/.zerokit/watch.json`（浏览器写、server `/api/watch` 透传）；页面刷新/重启后配置与 samples 恢复、趋势线不断档；停止记录（原因+时间）一并落盘。
- 监控告警升级：连续失败 ≥3 次时通知升级为告警，正文带前 3 条错误摘要；同动作 10 分钟去重窗口防刷屏。
- `zkit data export [文件]` / `zkit data import <文件> [--no-watch]`：监控配置随备份导出导入，信封兼容第二十轮 collectBackup 格式（监控在 `meta.watch` 分区）。

## [0.83.0] - 2026-10-29

### Added

- **定时器第二波（第七十八轮）**：`days` 日期档——`workdays`（周一~周五）或数字数组（`[1,4]` = 每周一、周四，0=周日）；`zkit timers catchup <key>` 一次性补跑错过的任务（幂等：同一天只补一次，`lastCatchupDay` 记账；`catchup = "skip"` 声明不补）；`zkit timers list --json` 机读格式（含 `nextFireHuman` 与 `missed`）；下次触发时间说人话（今天 09:00 / 明天 09:00 / 周三 09:00，跨周退回 M/DD 绝对日期）。
- 定时器 `run`/`catchup` 的执行结果进审计日志，与手动执行同一条时间线。

## [0.82.0] - 2026-10-29

### Added

- **MCP 面第二波（第七十七轮）**：`zkit mcp tools --plugin <id>` 按插件过滤（无过滤且超 30 个工具时提示缩窄）；`zkit mcp search <词>` 跨插件搜动作；`zkit mcp dry-run <key> --params '<json>'` 参数预演（占位符展开 + 缺参清单）；`zkit mcp allow --ttl 1h|1d|7d|30d|permanent` 授权有效期 + 授权后显示将执行的命令；`zkit mcp status` 看剩余时间；`zkit mcp revoke` 随时撤销。
- MCP CallTool 三个失败分支（tool-not-found / not-authorized / bad-params）全部带 `structuredContent.next_hint`——附近工具名、授权命令原文、dry-run 验证命令，客户端不翻文档就能自纠。
- MCP 授权存储统一：mcp.ts 私有的 mcp-allow.json 桥接 audit.ts 的 allow.json（同一套 ttlDays / -1 永久 / entryAlive 语义），旧文件首次读取自动迁移且迁移不缩权（旧授权给永久）。
- docs/reference/mcp.md 新增「AI 客户端协作（第二波）」节。

## [0.81.0] - 2026-10-29

### Added

- **插件运行沙箱（第七十六轮）**：`[[action]]` 三键声明——`sandbox = true` 钉死子进程工作目录在插件目录（cwd 声明失效，限制优先于便利）；`max_output = "10MB"` 限制 stdout/stderr 合计字节，超限强制结束并报「输出超过 max_output 上限」；`env_pass = ["VAR"]` 环境变量白名单，声明后子进程只看到安全基线（PATH/TMPDIR/HOME 等）+ 白名单变量 + 清单注入，宿主机其余环境变量（API key、代理串）一概不给。
- `zkit doctor` 新增沙箱摘要行（N 个动作目录钉死 / 限输出 / 限环境变量）。
- 插件体检新增 **L12**：声明了 `sandbox` 的动作若在 `env` 里写疑似敏感键（token/secret/password/api_key），警告改走 `[[setting]]` 掩码存储。

## [0.80.0] - 2026-10-29

### Added

- CLI 第七十五轮（结果再加工）：`zkit run` 新增 `--sort 列`（`-列` 降序，数字列数值序）/ `--pick a,b` / `--uniq 列`（保首见序）/ `--head N` / `--sum 列`（表尾 TOTAL 行）五个加工旗标，可组合按序应用；列不存在报错并附可用列清单；加工只影响显示输出，`--json`/`--quiet`/`--out` 拿原始数据

## [0.79.0] - 2026-10-29

### Added

- CLI 第七十四轮（输出与报告体验）：`run --format md|tsv`（Markdown/TSV 表格输出）、大 JSON 结果默认截断 30 行摘要（`--full` 展开；`--quiet`/`--json` 面向管道不受影响）、`--format` 独立旗标（不再与 `--out <file>` 抢解析）

## [0.78.0] - 2026-10-29

### Added

- 启动器第七十三轮（视觉与微交互）：暗色焦点环加发光晕、表格行悬停着色、页签栏溢出横向滚动（≥8 个不再换行）、按钮按压反馈（reduced-motion 下停位移）、暗色滚动条适配、正文链接降噪（悬停才下划线）、文本选中色跟随强调色、空态插画暗色降亮度

## [0.77.0] - 2026-10-29

### Added

- 启动器第七十二轮（上下文与智能默认）：详情页剪贴板感知（复制了网址/数字/路径/时间戳，进表单时建议「填入」对应字段，值定性优先于字段顺序）
- 参数历史 chips：每个字段显示最近 5 次取值（最近优先去重，secret 不显示），点击即回填
- 智能占位符：number 显最小值、url 显 https://、路径显 ~/、时间戳显示例值，不再是无提示的空白输入框
- 表单脏标记：改过的字段左边框高亮 + 标签缀「·改」，恢复默认一并清除
- 确认弹层参数摘要：destructive 确认前列出全部将使用的参数（secret 恒掩码、空值显「用默认」、超 60 字截断）

## [0.76.0] - 2026-10-29

### Added

- CLI：`history --failed` 只看失败记录，逐条附诊断建议（复用 suggest 规则表）。
- CLI：`run --env KEY=VAL` 临时环境变量注入（可多次，只在本次进程生效不落盘）。
- CLI：`plugin dev <目录> --open` 装好即自动验证（清单加载 + 首个只读动作实跑）；`--watch` 目录监听，存盘即重验（防抖 250ms）。
- CLI：`config --json`（无插件参数）机读输出全部插件设置项（secret 恒掩码）。
- CLI：`bench [--quick]` 子命令暴露 scripts/bench.mjs（--quick 只测三条冷启动路径）。
- CLI：`mcp tools --risk <read|mutate|destructive>` 按风险过滤工具列表。

## [0.75.0] - 2026-10-29

### Added

- 启动器：结果区操作连续性——`j`/`k` 选行后 `Enter` 复制整行（TSV）、`X` 导出 CSV、`M` 导出 Markdown、`Ctrl+1..8` 直达结果页签。
- 启动器：动作详情页「上次执行」区新增**重跑**按钮——用上次参数一键再跑（记录里有参数快照才显示）。
- 启动器：结果表格右键菜单——复制单元格 / 整行 / 整表（TSV）。
- 启动器：常用组合建议——历史里做完这个动作最常接着做的动作，在详情页给「接着跑」直达（共现 ≥2 次才显示）。

### Fixed

- 启动器：「上次执行 / 回看 / 分享卡」此前取的是**最旧**一条记录（历史数组首位才是最新），时间与内容都可能对不上。

## [0.74.0] - 2026-10-29

### Added

- 列表分组头版本与动作数徽标化（比纯文字分隔更扫得快）
- 动作行悬停显示参数摘要 tooltip（参数名/类型/必填一行看全，不点进去就知道要填什么）
- 列表态 `[` / `]` 键快速过滤：只看带参数/无参数动作（再按同键回全部）
- 列表态 `.` 键打开当前激活项详情
- 列表排序模式 `m`/`r` 键切换：插件序（默认）/最近使用（按执行时间降序，没跑过的按原序垫底）
- 列表密度三档 `d` 键循环：紧凑（藏描述一屏多看）/舒适/宽松（描述两行）

## [0.73.0] - 2026-10-29

### Added

- `zkit run --jq <路径>`：轻量点路径查询（`.data.ip`、`.items[0].name`、中文键都支持），未命中退出码 1 并说明原因
- `zkit run --out <file>`：结果直接落文件（JSON 两空格格式化、文本写原文），可与 `--jq` 组合
- `zkit list --json --brief` 输出补 `actions` 数与 `riskMix` 风险构成，脚本消费不再二次查询
- `zkit config` 无参数显示全部插件设置状态总览（N/M 已设置 + 缺项标注）
- `zkit history --tail N` 快捷参数
- `zkit plugin new` 新增 `--author` 与 `--description`，生成的清单直接带作者行与一句话简介

## [0.72.0] - 2026-10-29

### Added

- 执行中可停止：runBtn 变「■ 停止」按钮、`Ctrl+.` 全局中断，`/api/stop` 端点杀在途子进程（结果标 `stopped`，审计记 `reason=stopped`）
- destructive 动作 CLI 双重确认：y/N 之外要求输入动作 id 本身，输错即取消
- 同动作并发护栏：同一动作在途时拒绝新执行（防双击/多标签页重入），提示等结束或停止
- `zkit doctor` 新增「N 个动作未声明 timeout（吃默认 60 秒）」警告，附清单写法提示
- 插件 timeout 声明贯通：`RunOptions.signal` 中断外层 http 请求走 `AbortSignal.any` 与超时组合

## [0.71.0] - 2026-10-29

### Added

- 结果页签栏无障碍三件套：role=tablist/tab/tabpanel + 左右方向键切换（焦点随重画回落修复）
- 浮层焦点圈禁（focus trap）：设置抽屉 Tab 循环留在浮层内，Esc 关闭后焦点回触发按钮
- `scripts/a11y-scan.mjs` 静态扫描器（图标按钮 aria-label/页签 aria-selected/对比表 caption/模态 role 五类反模式），进 lint.sh 门禁

### Fixed

- 第二十三轮以来新增的模态缺 role="dialog"（批量补齐）；页签 ✕/✎、篮子 ✕ 等纯符号按钮补 aria-label
- prefers-reduced-motion 停动画补漏（cell-changed 闪、监控倒计时环过渡、页签/呼吸灯过渡）
- 标签页标题播报去重（announceTitle 单一出口，值没变不重复触发读屏）

## [0.70.0] - 2026-10-29

### Added

- 结果分享三路：⧉ 分享 MD（含执行信息折叠头的单文件 Markdown）、⧉ 分享 HTML（内联样式单文件，双击浏览器直接看，无外链）、⧉ 复制分享（Markdown 进剪贴板，超 50KB 自动截断标注）
- CLI `zkit run <插件> <动作> --share <文件>`：执行完直接落分享文件，扩展名 .md/.html 分流
- 分享元数据头：插件/动作/时间/耗时/结果状态；secret 参数在头里自动掩码（••••）

## [0.69.0] - 2026-10-29

### Added

- 剪贴板历史面板 `#/clip`：滚动保留最近 20 条（本地 localStorage 不上报），可写回、单条删、清空
- 剪贴板内容识别：时间戳 / URL / IP / JSON / 路径 / Base64 / 数字七类，识别依据随建议展示
- 贴入即搜：`Ctrl+Shift+V` 读剪贴板并按识别结果推荐动作（时间戳→时间戳转换、JSON→格式化等），一键直达详情并预填
- 剪贴板历史去重：相同内容只留最新（时间戳更新挪队首）；超 500 字符截断保存并标注总长

## [0.68.0] - 2026-10-29

### Added

- 定时任务持久化：配置写 `~/.zerokit/timers.json`（原子写），启动器刷新/重启后自动恢复注册表与节奏——「定时」不再随页面消失。
- 新命令 `zkit timers list / pause / resume / remove / run`：CLI 与启动器共享同一份任务状态；`run` 立即执行一次（走 runner、进审计日志），不重置节奏。
- 下次触发推算 `nextFireTime`：错过整段对齐节奏不连环补、执行窗口外顺延到窗口开点（支持跨午夜窗口）、暂停返回空。
- `doctor` 孤儿检测：timers.json 引用的插件已卸载时在报告与 `--json` 输出里点名。
- 启动器 `POST /api/timers`（upsert/pause/resume/remove）与 `GET /api/timers`——UI 与 CLI 的状态一致性由同一文件保证。

## [0.67.0] - 2026-10-29

### Added

- 插件包完整性落地：`plugin pack` 产出 `MANIFEST.sha256`（逐文件 sha256sum 风格清单 + 包级总哈希），`pack` 输出 `sha256-…` 完整性指纹。
- `plugin unpack` 安装前逐文件校验，任何不匹配拒绝安装并点名被改文件；`--no-verify` 兜底老流程。
- 安装成功写装时快照 `.zk-integrity.json`；新命令 `zkit plugin verify <id>` 对照快照复验，装后被偷改/删除的文件逐一暴露。
- 清单自身被改或被删按「包损坏」处理（总哈希对不上清单正文）。
- 集市条目新可选字段 `integrity`：安装时随来源快照存档，供审计对照（目录源 path: 无哈希可校，可缺省）。

## [0.66.0] - 2026-10-29

### Added

- 「能力类型」进清单：动作新键 `ui` / `ui_height` / `ui_min_height` / `ui_summary`——安装前可见「带交互界面」徽标，web 动作首帧高度声明式配置（缺省 360，桥 resize 仍可覆盖，首帧不再闪烁）。
- `plugin lint` 新规则 L11：声明 `ui` 却没有 `render = "web"` 动作给 warn；web 动作未显式声明 ui 给 info。
- `zkit plugin doc` 带界面动作输出「🖥 带交互界面——<ui_summary>（初始高度 Npx）」说明段。
- `doctor`：带 UI 的插件若含 http 动作，提示「界面需要联网才能出数据」。
- uTools 适配层：`cmds` 的 `window` 类型自动置 `ui = true`（要窗口的就是带 UI）。

## [0.65.0] - 2026-10-29

### Added

- uTools 兼容层：`img` 唤起翻译为图片文件匹配（不再只警告）；`window` 唤起与多余正则落进搜索关键字并给健康警告。
- uTools 运行时垫片：`db.put` 补全 `_rev` 冲突语义（重复 `_id` 不带 `_rev` 返回 conflict，防止数据被悄悄覆盖）；`copyText` 支持 macOS（pbcopy）与 Linux（wl-copy/xclip/xsel）；`redirect` 降级为 no-op 并留提示；`getWindowSize` 返回固定合理值。
- 插件元数据新增 `logo` 字段（uTools logo 与 zerokit 清单通用，路径防穿越）；`platform` 白名单不匹配当前平台时给加载警告。
- 新文档 `docs/reference/utools-compat.md`：逐 API 支持矩阵与移植指引。

## [0.64.0] - 2026-10-29

### Added

- 设计师走查十项：详情页执行分层（主按钮放大 + ⋯ 更多菜单收纳 10 个次要操作，一屏主按钮 3 个）
- 动效体系：视图切换淡入上移（200ms）、浮层 scale-in、列表项 stagger 渐入（前 10 项），prefers-reduced-motion 一键全停
- 顶栏状态胶囊：时间问候 + 在跑计数 + 监控计数，有东西在跑时呼吸灯
- 列表排版：动作名加粗、风险三色圆点（绿只读/黄需确认/红危险）、描述单行截断
- 执行反馈：执行中按钮脉冲、结果卡滑入
- 空态插画：纯 CSS 图形替代纯文字
- 窄屏重排：≤720px 操作区 sticky 底部（执行常驻）、顶栏按钮图标化

## [0.63.0] - 2026-10-29

### Added

- `scripts/bench.mjs` 扩充 CLI 冷启动（path/--help/list 各 10 次中位）与峰值 RSS 测量；性能基线表与预算（--help <300ms、list <500ms、RSS <150MB）写入项目账本，超预算回归算缺陷
- 大输入回归防护：virtualWindow/filterRows/resultQuery 补 10k 行用例（基线 2-3ms，防 O(n²) 退化）
- 拆解结论入账本：冷启动 84ms ≈ Node 17ms + amaro TS 即时转译 27ms + 模块图 40ms；懒加载收益上限 30ms，不改错误时序

## [0.62.0] - 2026-10-28

### Added

- `test-all` 失败详情全量列出并带 `[文件]` 前缀、每轮打印最慢 5 个测试文件；新增 `--shuffle` 随机顺序模式用于暴露测试间隐式顺序依赖
- `release-prep` 新增重复版本号守卫：目标版本段已存在时拒绝执行（防双段事故）；`rel55-smoke` 补 CHANGELOG 边界用例（游离条目/重复版本/归档不丢旧段标题）
- `distro-smoke` 的系统 unzip 探测改为跨平台判定（ENOENT 视为「无此工具」跳过，而非只在 `/usr/bin` 下找）
- `extras-smoke` 修复第四十七轮块计数器未定义的崩溃（改为统一 `results` 模式，汇总行移到文件末尾）与时区敏感断言（`parseHistoryHash` 对齐第五十五轮中文 key 语义）；`timeline54/extras` 在 UTC、America/New_York、Pacific/Kiritimati 三个时区下复验全绿
- CONTRIBUTING 新增「写测试的十条军规」（平台路径/时区锚定/断言反模式/自包含/优雅跳过——55+ 轮迭代踩坑精华）

## [0.61.0] - 2026-10-28

### Added

- 文档体系重组：docs/ 四层目录（guide 上手 / 概念 / reference 参考 / deep 深入）+ 导航页；新增十分钟上手、术语表、FAQ 扩编、架构一页图、动作速查表（13 插件 52 动作，从清单自动生成）；README 瘦身 335→226 行；CHANGELOG 历史归档（49 版入 docs/reference/changelog-archive.md，主文件 918→319 行）；check-docs 加导航页四层断言

## [0.60.0] - 2026-10-28

### Added

- 发布准备工具 scripts/release-prep.mjs：CHANGELOG 归档 + 版本号四处同步一步到位，归档前后三重自检（段标题/条目数/空壳），Cargo.lock 结构化定位 zerokit-desktop 段，--dry-run 干跑；终结连续两轮手搓归档事故
- 启动器三处修复：搜索历史 chip 点击后焦点回搜索框；#/timeline 进入浏览器历史（后退回列表）；#/history/<key> 中文键编码修复（decodeURIComponent + encodeURIComponent 对称）

## [0.59.0] - 2026-10-28

### Added

- 时间线与执行复盘页 #/timeline：按天分组（成败点状条/每天汇总/折叠记忆）、周对比卡（总数/失败率/耗时 vs 上周）、0–23 时段分布柱、Top 动作榜、空态引导
- 新纯函数 timelineDays / groupByHour / weekCompare / topActionsFlat（第五十四轮，issue #203）

## [0.58.0] - 2026-10-28

### Added

- 结果区信息密度：KV 空值灰 —、长文本截断（点击复制全文）、表格密度三档（紧凑/标准/宽松，记忆）、结果元信息（耗时/退出码/时间）钉底、列超 30 提示、数字列等宽右对齐
- 新纯函数 cellDisplay / tableDensity / kvCollapsed（第五十三轮，issue #200）

- 键盘流补全：F 键收藏切换、T 键标签面板（数字选已有标签）、结果区 Y/E 复制导出、Alt+↑↓ 批量篮内移位
- 键盘速查浮层（?）新增「键盘流」分节与 PgUp/PgDn、Home/End 提示；keyHelpList 键位表数据进 extras.js
- 批量篮浮条点击可聚焦（键盘移位操作对象 = 最近点过的篮内项）

## [0.56.0] - 2026-10-28

### Added

- 搜索零结果的「丢词建议」：多词全灭时提示去掉哪个词能救回多少项（suggestNext），一键重搜
- 搜索词 + 风险筛选 chip 的组合记忆（「磁盘 [safe]」整条进历史，点击还原词与筛选）
- 搜索态分组头可折叠/展开（与浏览态共用折叠状态）；命中词在描述里也高亮（此前只标题）
- 搜索结果计数徽标「X 项 · 来自 Y 个插件」；搜索框一键清空按钮（✕ 有内容才显示）
- 搜索历史 chips 单条删（✕）与上限 8 条；数字快捷选择在搜索态生效
- 新纯函数 `suggestNext` / `comboLabel`（web/extras.js）

## [0.55.0] - 2026-10-28

### Added

- 视觉体系变量化：字号三级阶梯（--fs-lg/md/sm）、间距四级（--sp-1~4）、过渡时长（--tr-fast/slow）取代零散 px
- 暗色主题次要文字对比度提升（#8b93a1→#99a1b0，4.6:1→7.3:1 过 WCAG AA）；危险操作专用语义色 --danger 与 .btn-danger
- 表格斑马纹（奇偶行微差底色）；暗色滚动条细化（webkit 定制，不再粗白条）
- 结果页打印样式：打印时隐藏顶栏/抽屉/按钮，只留结果（存档用）
- 新纯函数 `contrastRatio` / `typeScaleStep`（web/extras.js，对比度实测与字号阶梯）

## [0.54.0] - 2026-10-28

### Added

- 详情页历史分析卡：数值字段趋势 chip（最近 N 次均值/最好/最差）、耗时分布（P50/P95 一眼看）、失败率警示（最近 10 次失败 >30% 亮黄条）
- 「⇄ 与上次对比」：当前结果与上一次执行逐键 diff（复用结果页签对比视图）
- 收藏结果两两对比：#/saved 选两条同动作收藏，逐键 diff 黄行标差异
- 审计日志导出 CSV（只含元数据：时间/插件/动作/决策/耗时/退出码，输出正文不导——审计里可能有敏感串）
- 新纯函数 `runTrend` / `failureRate` / `durationStats`（web/extras.js，趋势/失败率/耗时分布）

## [0.53.0] - 2026-10-28

### Added

- 启动器失败卡片：执行失败按五类分类（超时/找不到程序/权限/非零退出/解析失败），给「下一步」建议与同参数一键重试按钮，原始错误默认折叠
- 常见错误知识库 `ERROR_BOOK`（web/extras.js）：UI / CLI / MCP 三面共用同一套分类与建议文案
- 批量执行失败不中断：失败项标红继续跑完，结束汇总「成功 N · 失败 M · 未跑 K」
- MCP 工具失败响应附「分类 + 下一步」（与 CLI 同源）；认不出的失败给非零退出兜底分类
- CLI `run` 失败输出统一走知识库（此前仅 suggest/diagnose 覆盖部分场景）
- 监控自动停止时面板显示失败原因摘要与最近 5 条失败样本（不再只说「已停」）
- 结果区失败态排版：长 stderr 等宽字体 + 限高滚动，不再撑破布局

（下一版攒着）

## [0.52.0] - 2026-10-28

### Added

- 设置抽屉：主题/语言/日志/自检/收藏/定时/简报/使用指南/监控面板统一收进右侧「☰ 设置」抽屉，顶栏只留执行类入口
- 命令面板（Ctrl+P）直达设置抽屉——键盘用户不必找 ☰
- 首屏骨架屏：列表数据到位前先画占位行，不再白屏一闪
- 空态文案分级：首次使用 / 无插件 / 搜索无结果三种情境不同指引
- 结果区高度自适应：短结果紧凑、长结果出滚动（compact/normal/scroll 三档）
- 窄屏断点 ≤720px：单列布局、抽屉全屏化，启动器在窄窗口可用

## [0.51.0] - 2026-10-28
### Added

- `zkit completion bash|zsh|fish`：三 shell 补全脚本（子命令 + 常用旗标 + run 的插件名补全）
- `zkit man`：终端命令参考全量文本（不引依赖；`man zkit` 可外部包一层）
- `zkit --version` / `-V` 短旗标（读 package.json 单一事实源）
- `zkit stats --since 7d`：时间窗过滤（与 audit 同一套格式 1h/30m/3d/2w）
- `zkit audit --follow`：跟读模式——新审计行实时打印（2s 轮询追加文件，Ctrl-C 退出）
- 退出码细分：用法错误（插件/动作不存在、参数不合法）= 2，执行失败 = 1——脚本好分流
- `scripts/check-docs.sh` 文档一致性巡检：内链存在性 + 版本号四处同步 + cookbook 命令漂移
- README 快速开始补三平台说明与 FAQ 链接

## [0.50.0] - 2026-10-28
### Added

- CLI 输出格式四选一：`zkit run ... --out table|json|yaml|csv`（table 给人看、其余给下游管道；中文列宽不歪）
- `--quiet`：只输出结果单行 JSON，头部装饰全免（脚本管道用）
- `--copy`：执行成功后把结果 JSON 复制到剪贴板（无剪贴板环境降级提示）
- `--watch N`：执行后每 N 秒轮询重跑，只打印逐键变化行（Ctrl-C 退出；间隔收敛 5~300 秒）
- `zkit last`：重跑最近一条成功命令；`--show` 只看不跑
- `zkit history [N]`：最近命令带时间戳；`--rerun N` 重跑第 N 条（历史落 `history.json`，上限 200 条，控制旗标不进重放参数面）
- `zkit im`：终端交互模式（↑↓ 选插件/动作、回车执行、/ 过滤、q 退出）；裸 `zkit` 在 TTY 下直达
- `zkit run <p> <a> --interactive`：参数逐项提示输入（必填标注、secret 掩码回显、默认值回车即用）
- `zkit list --health`：一屏插件健康状态（非零退出码=有异常）；`--json` 机读

## [0.49.0] - 2026-10-28

### Added

- 桥外观跟随：`render = "web"` 的页面在 context 里收到宿主外观（`dark` / `accent` / `fontScale` / `lang`），桥自动写 `--zk-accent` 变量与 `data-zk-dark` 标记，页面零配置跟上宿主皮肤
- 桥受控跳转：`zkit.openLink(url)` 只接受 http(s)，宿主弹确认后在系统浏览器打开——sandbox iframe 里本就开不了 `_blank`，现在有一条宿主把关的正路
- 桥错误上报：`zkit.reportError(err)` 把页面致命错误打到宿主状态行，白屏也看得见原因
- 消息协议收紧：宿主对未知 `type` 一律忽略不回执；协议全文（消息表 + 四条安全边界）进 `docs/plugin-spec.md` 的「web 动作消息协议」一节
- 演示插件 `demoweb`：一页演示桥的全部六项能力（上下文/外观/深链/受控跳转/自适应高度/错误上报），已进 `market.json`

## [0.48.0] - 2026-10-28

### Added

- 新示例插件 `convert`：进制/大小写/JSON 美化与压缩/Base64/URL 编解码/字节数/千分位八个转换动作 + `hex-flow` 组合动作（十六进制→十进制→千分位一步完成）
- 新示例插件 `snap`：系统自带工具截图（macOS screencapture / Windows PowerShell / Linux 工具探测），无显示器环境报错会说清补救路径
- 新示例插件 `typist`：SQL/Markdown/CI YAML/提交信息四类文本片段一键写剪贴板（平台写入复用 clipboard 插件的 clipio）
- 插件共享代码层 `plugins/_vendor/`：`zkit plugin bundled` 会一并拷贝；插件加载与孤儿检测跳过下划线目录

### Fixed

- `zkit health` 此前会把共享代码目录当成「清单有问题的插件」报出来（1 个加载失败）

## [0.47.0] - 2026-10-28

### Changed
- 列表交互收敛到 #list 单一事件委托监听器（此前每项 li/星标各自绑定，重渲即重挂）
- 收藏切换改为就地补丁（DOM 节点身份稳定，不再整表重建）；键盘导航只改前后两项属性（O(1)）
- 启动器源码可维护性：app.js 文件头地图（22 个域锚点）、extras.js 按域分节横幅；清理 14 个无引用样式类（8 个规则块）
- #/perf 面板新增「累计渲染次数」卡片；renderList 热点打 performance.mark 标签

## [0.46.0] - 2026-10-28

### Added

- CLI 显式授权 `zkit allow list/add/remove`：带 TTL 与过期清理
- `zkit audit --denied` 被拒记录 / `--since` 时间过滤
- 高危动作久未执行警示

## [0.45.0] - 2026-10-28

### Added
- 插件体检 `zkit plugin lint`：十级规则（L01–L10）error/warn/info 分级，error 退出码非零（CI 可用），`--json` 机读
- 插件文档生成 `zkit plugin doc`：从清单生成 Markdown 动作参考（参数表/风险/示例），`--json` 机读版供启动器与 AI 面用
- 六个内置插件全部通过自身 lint（零 error 零 warn，示范级）
- plugin-spec.md 新增「体检规则」一节（规则编号与文案对照表）

## [0.44.0] - 2026-10-28

### Added
- 表格首列冻结（sticky）：宽表横向滚动时关键字段不丢
- 宽表格左右滚动阴影提示（还有内容可滚时渐变提示）
- 表格行点击就地展开该行 JSON 详情（再点收起）
- 文本结果行号（CSS counter 计数，复制不带行号）
- 时间戳列自动识别与人性化：10/13 位数字（含数字串）且落在 2001–2099 转本地时间，列头标 ⏱
- 空结果归因：空数组显示「查了，没有匹配项」、null 显示「动作没有返回数据」、空对象显示「返回了空对象」——不再只有一句（空结果）
- 小屏断点（<760px）：结果卡字号降档、动作按钮单列铺满
- 备注（note）是长 Markdown（>3 个标题）时自动配目录，点击跳转；代码块里的井号不算标题
- 打印样式：Ctrl+P 只打结果卡（列表/侧栏全部隐藏）

## [0.43.0] - 2026-10-28

### Added

- 定时任务升级：新建弹窗带间隔档位（1/5/10/30/60 分钟快捷选择）+ 执行窗口（如 09:00-18:00，窗口外跳过并记 skipped）
- 错过补跑：页面重开后对错过的触发补跑一次（宽一个间隔，不连环补）
- 定时任务暂停/恢复（保留配置，恢复后按原间隔继续）
- 每任务最近 10 次执行历史（成功/失败/跳过）面板就地可看
- 面板显示下次触发相对时间（「3 分钟后」）
- 「现在跑一次」：手动触发不影响调度节奏
- 定时任务失败走系统通知（带错误摘要，授权时）
- 定时任务导出/导入 JSON（迁移机器，本机已有任务不覆盖）
- hashchange 补 #/timers 面板路由（此前只有 applyHash 有，从其它面板切过去不生效）

## [0.42.0] - 2026-10-28

### Added

- 结果区「给 AI」按钮：复制为 LLM 友好的 Markdown（表格/属性行 + 动作名 + 时间），直接粘进 AI 对话
- 「AI 上下文」按钮：打包当前结果 + 最近执行 + 插件清单成一段上下文，免去向 AI 重新描述环境
- 调用方式弹窗新增 MCP 配置段：mcpServers JSON 一键复制，贴进 Claude Desktop / Cursor 即接入
- 执行历史单条 curl 等价命令（token 用占位符，真令牌不进剪贴板）
- LLM 批处理 JSONL 导出：每行 {input, expected:null}，补上期望值即评测集
- 命令面板两个新命令：`> MCP 配置` / `> AI 上下文`
- 监控面板「趋势 MD」：采样序列导出 Markdown 趋势表（时间/值/变化）
- 外观面板「AI 辅助」隐私开关：关掉后所有 AI 相关按钮隐藏（本机界面不留 AI 痕迹）

## [0.41.0] - 2026-10-28

### Added

- 组合动作 / 设置项 / HTTP 动作三个演示插件进 bundled（demochain / demosettings / demohttp），新能力各有一个活示例
- `docs/cookbook.md`：十篇可照抄的做法（每篇 ≤30 行）
- 插件规范加「新能力速查」索引表：每个专题直达规范节与活示例
- 三个 demo 插件登记进 market.json 集市表

## [0.40.0] - 2026-10-28

### Added

- 命令与动作打错给模糊建议（`zkit plugn` → 「是不是想敲 plugin？」；编辑距离+前缀加权，差太远不瞎猜）
- 参数缺失时的错误输出附完整参数表（必填标注 + `--help` 指引）
- 执行失败输出自诊断：stderr 关键词（permission denied / ENOENT / ENOEXEC / 超时 / 依赖缺失）识别后给「下一步」处置
- `zkit doctor --fix`：自动清理装了一半的插件目录（无 plugin.toml 的残留）、确保数据目录结构齐全
- 半安装插件检测：doctor 列出无清单的插件目录（unpack 中断/手工拷贝残留）
- 参数里的异平台路径提前点破（mac 上给 `C:\...`、Windows 上给 `/usr/...`）

## [0.39.0] - 2026-10-28

### Added

- 插件第三十四轮十项——市场与分发（#143）
  - `zkit plugin pack <id>`：插件打包 zip（无新依赖——内置 zlib 手写 zip 读写）
  - `zkit plugin unpack <zip> [--replace]`：从 zip 装回；路径穿越防线（`..` 条目拒绝）
  - `pack --list-only`：只看进包文件清单不落盘
  - `zkit plugin publish-ready <id>`：上架检查（版本号/动作描述/risk 声明；装不上的清单走静态检查）
  - `zkit market lint [--file]`：market.json 登记表校验（id 查重/source 格式/path 死链）
  - `zkit plugin info <id>`：一页看全（版本/动作数/风险构成/设置项/最近使用）
  - `zkit plugin recommend <id>`：可粘贴的推荐语
  - `zkit market add` 健康检查：登记表有硬伤的集市源直接拒绝添加
  - （核实既有）升级 diff 预览：`plugin update` 已列新增/移除动作
  - distro-smoke 14 项断言（含系统 unzip 交叉校验、穿越攻击、坏表拒绝）

## [0.38.0] - 2026-10-28

### Added

- 启动器第三十三轮十项——内核可观测性与运维面（#140）
  - `zkit stats` 动作级耗时统计（次数/失败/P50/P95/最慢，来自审计日志）+ `--json`
  - `zkit logs --follow` 跟读审计日志（轮询 500ms，Ctrl+C 退出）
  - `zkit health` 一条命令概况（插件/最近错误/server 端口），异常退出码 1 供脚本用
  - `zkit audit --last N` 最近审计记录表格输出 + `--json`
  - server 新增无鉴权 `/api/health` 探活端点（app/version/uptime/pid）
  - 慢动作水位线：执行超 3s 的动作审计记录带 `slow: true`，stats 标 ⚠、audit 标 ⏱
  - `zkit gc` 清理 30 天前审计数据（默认预览，`--apply` 执行，`--days` 自定义）
  - doctor 汇总最近 24h 执行失败计数（人读行 + `--json.recentErrors`）
  - ops-smoke 10 项断言（临时目录自包含，覆盖全部新命令与端点）

### Fixed

- 审计写入丢行：CLI 路径 `audit()` 用 WriteStream 后主进程立刻 `process.exit`，
  数据还没落盘就被带走——实测 CLI 执行从来没进过审计日志（UI/MCP 因进程常驻
  而幸免）。改为 `appendFileSync` 同步追加，审计是低频单行写、代价可忽略。

## [0.37.0] - 2026-10-28

### Added

- 启动器第三十二轮十项——桌面壳与系统集成（#137）
  - 托盘菜单扩充（显示/设置/日志/退出）+ 双击托盘切换主窗口
  - 全局热键用户可配（~/.zerokit/desktop.json 的 `hotkey`，解析失败回退内置候选）
  - 窗口位置与尺寸记忆（logical 坐标，移动/缩放/隐藏即存，启动还原）
  - 壳内历史导航：Alt+←/→ 等价浏览器后退/前进
  - 外部链接一律交系统浏览器（壳只承载内核本地 UI，防丢壳）
  - `zkit desktop` 体检子命令（--json 机读；读壳配置摘要）
  - `zkit doctor` 与 `/api/doctor` 新增桌面壳状态字段
  - 桌面壳数据尊重 `ZEROKIT_HOME`（与内核同约定，隔离验证可用）
  - Rust 单测 2 项（热键解析边界、配置往返与旧格式兼容）
  - desktop-smoke 12 项断言（全量 764→776）

## [0.36.0] - 2026-10-28

### Added

- 启动器/内核第三十一轮十项——MCP 与 AI 协作面（#134）
  - MCP 工具描述模板化：参数说明（必填/默认值/敏感标注）与输出形状进描述
  - 大 JSON 结果摘要：超过 4KB 截为首段 + 字段统计，tokens 友好
  - 结果敏感字段自动脱敏：token/password/secret/api_key 等命名字段出口打码
  - 失败响应附补救提示：从错误文本推断可能原因与建议动作
  - 调用元数据透传：risk/耗时/插件版本进 structuredContent 的 `_meta`
  - `zkit mcp tools`：不启动 server 列全部工具与风险标记
  - `zkit mcp tools --json`：机读清单（供 AI 客户端文档生成）
  - `zkit mcp allow --list`：授权动作与授权时间可视化
  - MCP 会话内连续失败 3 次后响应附冷却建议（防 AI 疯狂重试）
  - 授权文件升级为 `{entries:[{key,at}]}` 带时间记录（旧纯数组格式自动迁移）

# 更新日志

本文件记录 zerokit 对使用者可见的变更。格式遵循
[Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.35.0] - 2026-10-28

### Added

- 启动器第三十轮十项——触屏与窄屏适配：
  - 触屏（pointer: coarse）工具按钮常显：⚙ 列显隐/页签 ✕✎ 不再 hover 才现，命中区加到 30px
  - 长按 500ms 合成 contextmenu：列复制/固定页签/结果菜单在触屏可达
  - 页签 ✎ 显式备注按钮（双击的触屏等价入口）
  - 触屏拖列宽（th 右缘热区 touchstart，与鼠标并行）
  - 窄屏（<720px）#stage 纵向堆叠、页签栏横滚、搜索框 15px 防 iOS 自动放大
  - 结果表包 .tbl-wrap 横向滚动容器（min-width 420px 保列宽下限，宽屏同样受益）
  - 批量篮 ✕ / 执行与返回按钮核实触屏可达（既有能力确认）

## [0.34.0] - 2026-10-28

### Added

- 启动器第二十九轮十项——性能与体感优化：
  - 搜索输入防抖 150ms + rAF 合帧（连续击键只重算最后一次）
  - 新增 `#/perf` 性能面板（列表项数 / 渲染耗时 / 搜索耗时三张指标卡 + 重新测量）
  - 大表（>500 行）只画首屏 200 行，一键「加载全部」；重画沿用表格 id，列显隐/筛选/全量加载状态不再丢失
  - 大 JSON（>256KB）复制走切片序列化，冻结帧让位给交互
  - `zkit list --json --brief`：机读精简输出（id/name/version/health）
  - `zkit doctor --json`：自检结果 JSON 输出（退出码不变）
  - `zkit config get` 单键读取（核实既有能力并补文档）

## [0.33.0] - 2026-10-28

### Added

- 启动器第二十八轮十项——国际化与文案体检：语言三档（跟随系统/中文/英文，外观面板点选或顶栏「中/EN」循环切换，全界面立即生效无需刷新）；偏好持久化（`zerokit.lang`，刷新/重启还原）；`<html lang>` 随语言同步（读屏软件发音正确）；页签相对时间本地化（中文「3 分钟前」/英文「3m ago」）；风险等级徽标双语（只读/Read-only、会改动/Writes、高风险/High risk）；顶栏模式标签 25 处硬编码迁移文案表（命令/Commands、集市/Market…）；页脚与顶栏静态节点走 `data-i18n` 标注；术语统一（四处「无命令」→「无动作」——清单里 command 字段指的就是动作）；文案表 zh/en 键严格对齐（62 键，测试断言）。

## [0.32.0] - 2026-10-28

### Added

- 启动器第二十七轮十项——搜索与发现的深度：搜索结果按插件分组显示（≥2 个插件时组头带计数）；命中解释徽标（「命中：动作名·拼音」，排序依据可见）；同义词弱路由（「看看内存」召回内存类动作，虚词「看看/帮我/查一下」自动剥离，含粘连形态）；搜索历史输入态常显（8 条点击回填）；历史动作深链 `#/history/<插件.动作>`（「上次那个」直达，动作被卸载时说明）；最近执行加权统一走 recencyBoost 纯函数；大小写保真高亮（查询 IP 高亮原文 IP 位置）。既有能力核实项：拼音全拼/首字母模糊搜索、空格分词 AND。

## [0.31.0] - 2026-10-28

### Added

- 启动器第二十六轮：插件生态体验
  - 插件主页统计卡三格（动作数+组合数 / 累计执行+最近使用 / 健康状态）
  - 主页动作搜索框（词 AND 匹配标题/id/描述/风险，与全局搜索独立）
  - 主页标签 chips（keywords 并集去重）
  - 插件对比：选两个插件对比动作数/风险构成/插件依赖（差异行高亮）
  - 依赖树视图（缩进树替代纯文本列表，未装标注）
  - 复制安装命令（集市插件 `zkit plugin install … --market …`，内置 `zkit plugin bundled`）
  - 集市更新徽标：主页头部「⬆ 可更新：vX → vY」（versionDiff 统一口径）
  - 已装插件清单导出 JSON（id/版本/来源/动作数，可分享）
  - 坏插件置顶红条：缺命令依赖的插件在列表页顶部显示原因与修复建议

## [0.30.0] - 2026-10-28

### Added

- 启动器第二十五轮：执行链路与批处理进阶
  - 批量篮排序（↑↓ 按钮调整执行顺序）、一键去重（同动作同参数判重）
  - 批量清单导出/导入 JSON（跨机器复制巡检清单）
  - 批量执行并发上限可设（1=串行，默认 3，记忆保存）
  - 批量失败项一键重跑（参数保持原样）
  - 手动链：动作执行成功后可「接着跑」下一步（只读动作候选，destructive 不进链）
  - 链占位符：下一步参数支持 `{result.data.字段}` / `{result.stdout}` 引用上一步结果（同 CLI chain 语义）
  - 链步骤条：结果卡上方显示 A ✓ → B ✓ 链路，点击回看每步结果
  - 执行历史带「用这些参数重跑」一键回填
  - 修复：Alt+点击加入批量篮后浮条不刷新（只有第一项可见）与首次点击无反馈两处缺陷

## [0.29.0] - 2026-10-28

### Added
- 启动器：命令面板 `>` 前缀命令模式——内置 12 个命令（监控/帮助/统计/日志/集市/自检/配置档/备份/批量/外观/简报/工作台），最近用过的命令置顶。
- 启动器：`;插件.动作` 快速执行语法——命令面板里直接输 `;sysinfo.overview` 跳详情页，不用先导航。
- 启动器：两段式 goto 跳转——按 `g` 后 600ms 内按 `l`/`h`/`s`/`m` 直达列表/帮助/统计/监控面板（详情页里也能用）。
- 启动器：结果区 `j`/`k` 键上下移表格行选中、`[`/`]` 环形切换结果页签。
- 启动器：`?` 键盘速查浮层——分组列出全部快捷键，Esc 关闭。
- 启动器：命令面板历史——↑ 在输入框顶部翻最近的命令与查询（去重、最近优先）。

## [0.28.0] - 2026-10-28

### Added
- 启动器：结果页签工作台——成功结果进入页签栏（最近 8 个，同动作重跑刷新当前页签），页签可切换/关闭，右键固定（固定不被挤出）。
- 启动器：页签备注——双击页签写一句备注（悬停可见），Alt+复制附带「// 备注（时间）」头。
- 启动器：结果查询框——表格上方支持子串词与数字比较（如 `size>100`），带 `'120 MB'` 前缀的数字串值也可比较。
- 启动器：页签对比视图——两个页签并排按键级 diff（黄色行标差异），一键切回。

## [0.27.0] - 2026-10-27

### Added
- 启动器：首次访问引导——第一次打开弹三步卡片（搜索 → 执行 → 看结果），可跳过、标记后永不再打扰。
- 启动器：使用指南页 `#/help`——搜索语法、执行与结果、监控、配置档、数据备份、安全防护六大主题的界内说明，每段带「去试用」深链直达；页脚新增入口。
- 启动器：空搜索建议——无结果时列出「试试这些」（只读动作直达），新用户不再面对死胡同。
- 启动器：风险等级说明条——非只读动作详情页顶部解释三档风险（只读/会改动/高风险）各是什么意思。
- 启动器：插件分组头悬停提示——动作数与风险构成（只读 N、会改动 M、高风险 K）一眼可见，兼作折叠说明。

## [0.26.0] - 2026-10-27

### Added
- 启动器：配置档（多环境切换）——外观面板新增「配置档」分组，一键在工作/个人等多套外观+收藏+参数记忆之间切换，立即生效不用重启。
- 启动器：以当前状态新建配置档——先把现在的外观、收藏、参数记忆、表格列设置存成一档，再起个名字。
- 启动器：配置档重命名与删除——重命名即时生效；删除时如果删的是当前档会先切回剩下的档，只剩一档时拒绝删除。
- 启动器：执行历史跨档共享——runs/最近执行/保存的结果是全局事实，不随档切换丢。
- 启动器：数据备份含配置档——第二十轮的导出/导入自然带上所有配置档数据。

## [0.25.0] - 2026-10-27

### Added
- 启动器：数据备份导出——外观面板新增「⬇ 导出数据」，把所有个性化数据（收藏、历史、参数记忆、外观设置、表格列显隐/列宽）打包成带版本与时间戳的 JSON 下载，文件名可预测（`zerokit-backup-YYYYMMDD-HHMMSS.json`）。
- 启动器：数据备份导入——「⬆ 导入数据」选 JSON 后先校验格式（非 zerokit 备份直接拒绝并说人话），再分组预览（收藏与标记 / 历史与参数 / 外观与设置 / 配置快照 / 表格列…）。
- 启动器：选择性导入——预览弹窗里按分组勾选，不要的类别不落盘。
- 启动器：合并策略新优先——对象数据按子键合并（备份覆盖同名子键，本地独有条目保留），不会静默丢掉用户现有数据；导入完成 toast 汇总应用/跳过项数。
- 启动器：外观面板新增「数据」分组——导出、导入、清除痕迹三个数据操作收进设置一处。

## [0.24.0] - 2026-10-27

### Added
- 启动器：危险参数值检测——参数含 `rm -rf`、系统目录、格式化磁盘、dd 直写等模式时执行前黄条警示（可继续，不硬拦）。
- 启动器：同动作限速——3 秒内第 3 次执行起弹确认框，防手抖连点与宏误触。
- 启动器：结果与日志默认脱敏——token / Bearer / 长十六进制串打码保留首尾 4 字符，🕶 按钮一键切换明文。
- 启动器：动作危险度提示卡——详情页风险等级横条（红/黄/绿）+ 历史失败率 + 平均耗时 + 「为什么危险」说明。
- 启动器：一键清除敏感痕迹——清除当前结果、运行历史数据与参数记忆（审计日志不受影响）。
- 启动器：审计日志自动清理提示——超 90 天的条目数在日志页头亮出（已自动清理 N 条）。
- 启动器：有监控或执行在跑时，关闭/刷新标签页触发浏览器挽留确认（beforeunload）。

## [0.23.0] - 2026-10-27

### Added
- 启动器：只读动作可设「监控」——按间隔自动重跑，倒计时环显示下次采样时间，翻页或切动作自动停。
- 启动器：监控的变更高亮——与上次采样逐格对比，变化的格子黄底 + 「↑↓ 数值（原 值）」标签。
- 启动器：数值字段的迷你趋势线（sparkline）——键值结果逐字段、表格结果在表头，最近 20 次采样。
- 启动器：停止条件——连续失败 N 次或结果命中指定串时自动停，防失控空转。
- 启动器：监控聚合面板 `#/watch`——所有在跑的监控一行一条：状态、间隔、采样/变更数、停止与 CSV 导出。
- 启动器：标签页标题显示在跑监控数（⏱N），切去别的标签页也不会忘。
- 启动器：变更才发系统通知（Notification 授权后），点击通知回到窗口。
- 启动器：监控采样可导出 CSV（时间、成败、数值列），外部绘图/记账可用。

## [0.22.0] - 2026-10-27

### Added
- 启动器：结果复制支持 `copy_template` 清单声明——插件可以定义复制模板（如查 IP 后复制成
  `ssh user@{result.data.ip}`），点「复制」得到可直接用的命令而不是一坨 JSON
  （`plugins/ip` 的 `public` 动作附带示例）。
- 启动器：按住 Shift 点「复制」= 复制美化缩进后的 JSON（不按则保持紧凑单行）。
- 启动器：结果导出新增 JSONL 格式（每行一个 JSON，`jq` / `ndjson` 友好），对象数组结果自动出现该按钮。
- 启动器：导出文件名改为可预测的 `插件-动作-时间戳.扩展名`（不再用随机后缀），导出后结果卡
  显示完整路径，并附「打开目录」按钮直接在系统文件管理器中揭示。
- 启动器：结果卡新增「编辑器打开」——把结果文本丢给外部编辑器（`ZEROKIT_EDITOR` 环境变量
  指定，如 `code --wait`；未配置时用平台默认），内容落 `~/.zerokit/exports/`。
- 启动器：终端模式新增键盘 `w` / `t` / `b`——换行开关 / 跳顶 / 跳底（焦点在输入框时不抢键）。
- 启动器：对象结果的 Markdown 导出改为「属性行」排版（`- **键**: 值`，嵌套缩进、数组连排），
  不再是两列表格——贴进 Issue / 文档更窄更好读。
- 启动器：后台执行完成的通知现在可点击——点击后聚焦窗口、滚到结果卡并高亮闪烁一下。

## [0.21.0] - 2026-10-27

### Added
- 结果表格筛选行：每列下方一个小输入框，空格分词多条件 AND 过滤，行数实时更新（第十六轮 #89）
- 结果表格列显示/隐藏：右上角 ⚙ 勾选要看的列，按表记忆
- 结果表格统计行（tfoot）：数字列给合计/均值/最小~最大，文本列给非空计数
- 单位列一键换算：识别 ms/s/B/KB/MB/GB/TB 列（>60% 命中），表头按钮换算（0.5 GB 不显示成 0.500 GB）
- 执行历史「合并视图」：最近两次表格结果按共同键列左连接拼成一张表，同名列加 _2 后缀，可继续排序/筛选/导出
- 右键列名复制整列（按住 Alt 去重）——配合表格的其它导出（CSV/TSV/MD/JSON）凑齐搬运套件
- 「复制 HTML 表」：带内联样式的表格 HTML，贴进邮件/富文本编辑器保留格式
- 合并视图等派生结果的来源说明（📌 顶在结果卡里）

## [0.20.0] - 2026-10-27

### Added

- 启动器：动作列表虚拟滚动——搜索结果超 60 条时只渲染视口内条目（上下各多留 6 条缓冲），上千条也不卡
- 启动器：执行历史分页——每页 50 条，页码可跳；搜索/筛选/文件切换时自动回到第 1 页
- 启动器：集市插件列表递增加载——先看前 30 个，点「加载更多」再展开，重新搜索时收回到前 30
- 启动器：详情页面包屑「全部 › 插件 › 动作」——插件段点击直达插件主页，比返回后再找快一步
- 启动器：浏览器后退/前进可用——详情页入栈，后退键一步步走回列表（并还原搜索词）
- 启动器：搜索词与风险筛选写进 URL（#/?q=…&filter=…）——刷新不丢、可直接分享筛好的视图
- 启动器：数字键 1-9 快速选中列表第 N 项（不直接执行，回车确认）——配合方向键键盘流
- 启动器：列表空态/加载态 role=status（读屏可感知）

## [0.19.0] - 2026-10-27

### Added
- 表单必填/数值即时校验：字段标红 + 行内错误提示，执行前拦下（第十四轮 #83）
- secret 字段「👁 眼睛」切换明文/掩码
- 多行参数（`multiline = true`）渲染 textarea 且随内容自动增高（上限 320px）
- 「恢复默认」按钮：一键清回清单默认值
- 历史参数重选：详情页顶部展示最近 3 组成功参数，点击回填
- 参数脏状态守卫：改过参数未执行就点返回会先确认，防误触丢参数
- URL 深链预填：`#/插件/动作?字段=值` 直接带参打开；主页 `?q=词` 即搜

## [0.18.0] - 2026-10-27

### Added
- 列表键盘流：roving tabindex（↑/↓ 移动、Enter 进入、只有选中项在 Tab 序里）
- 全局 `:focus-visible` 焦点环与 `.sr-only` 视觉隐藏类
- 图标按钮补 `aria-label`（星标、主题一键切换、批量条）
- 结果区 `aria-live=polite` + 屏幕阅读器播报（成功带耗时、失败带错误摘要）
- `prefers-reduced-motion`：系统「减弱动态效果」时停掉所有过渡动画
- Esc 栈：优先关闭最上层浮层（长单元格弹层 > 面板 > 页面），不再一按就退出页面
- 空态/加载态统一 `role=status`（18 处）

## [0.17.0] - 2026-10-27

### Added
- 启动器结果支持 `bars` 柱状图渲染：清单里 `render = "bars"` + `[{label, value}]` 或平行数组数据即画柱，负值红柱标 `below`，形状不对自动降级为默认渲染。
- 动作详情页新增耗时走势 sparkline：近 20 次执行画一条 SVG 折线（失败点标红），鼠标悬停看最高耗时。
- 结果头部统一毫秒展示（950 ms / 2.5 s / 2m05s）+ 「🐢 慢于平常」徽标：本次耗时超过该动作历史 P95（历史 ≥3 次才参与判断）才亮。
- 批量执行真正落地：Alt+点击入篮后「顺序执行」逐项跑完出汇总卡（成功 N / 失败 M / 总耗时，失败项可点开重跑）。v0.14.0 曾在界面放进执行篮但执行函数缺失，点击会报错，本版修复并补齐汇总。
- 命令面板（Ctrl+K）升级：打分排序（精确 > 前缀 > 子串 > 提示词 > 子序列）、直达插件主页 / 主题 / 定时 / 简报 / 收藏等页面。
- 表格长单元格省略显示（>48 字符截断加 …），点击弹出完整内容浮层；直方图悬停显示占比、条下显示次数。
- 结果对比支持「并排」开关：每行字段上下两排（旧值红 / 新值绿），「仅看变化」开关保留。

## [0.16.0] - 2026-10-27

### Added
- 结果表格列宽拖拽 + 记忆（按表保存到本机）
- 结果卡右键菜单：复制本行/复制表格 TSV/复制 Markdown 表/导出 CSV/复制 JSON
- 终端模式查看结果：等宽字体、深底、自动滚底
- JSON 结果折叠树（嵌套对象按键/数组项缩进，点击分支折叠）
- 结果内查找增强：Enter/Shift+Enter 逐个跳转，计数「N/M」
- 复制为 Markdown 表格（数字列右对齐语法）与 TSV（Excel 直接粘贴）
- CSV 导出补 BOM：Excel 双击打开中文不乱码
- __zerokit 导出 renderResult（CDP 自动化可直接驱动结果渲染）

## [0.15.0] - 2026-10-27

### Added
- 执行完成桌面通知（Notification API，后台跑长任务不再盯屏）
- 定时任务面板 #/timers（在跑的 interval 一览、一键停止）
- 失败动作一键重试（结果卡尾部「重试一次」）
- 收藏钉顶栏：前 5 个收藏动作显示为搜索框上方的快速访问条
- 每日简报页 #/brief（今日执行数/成败/平均耗时/最常用 top3）
- 结果自动保留最近 20 份/动作（trimRuns，此前仅 5 份）
- 插件更新检查：集市来源插件主页「检查更新」（只比版本号，不自动装）
- Ctrl/Cmd+K 全局聚焦搜索
- 空闲提示：30 分钟未操作时推荐最常用动作

## [0.14.0] - 2026-10-27

### Added
- 键盘分页（Home/End/PgUp/PgDn，8 行/页，纯函数 pageJump）
- 搜索权重可视化：详情页显示「为什么命中」（信号/分/权重表）
- 批量执行：Alt+点击多选 → 顺序执行 → 汇总报告（destructive 自动排最后）
- 历史任选两次对比（A/B 槽）
- 深链参数预填：#/插件/动作?字段=值 打开即填表单（只预填不自动执行）
- 分享链接带参数：复制可复现的完整深链
- 移动端布局适配（窄屏 ≤720px 可用）
- Alt+数字键快速打开前 9 条结果
- 统计页执行耗时直方图（对数桶）
- 修复：测试源码中的字面 U+FFFD（改为 fromCharCode，扫描器不再误报）

## [0.13.0] - 2026-10-27

### Added
- 界面双语（中/英）：框架级文案一键切换，动作/插件名保持作者原文（机器翻译只会制造困惑）
- 动作昵称：给任何动作起自己的叫法，搜索权重最高、列表里显示在原名旁
- 动作标签：自由打标（最多 8 个），可搜索、列表内联显示
- 长输出折叠：stdout 超过 60 行自动折叠，一键展开——翻日志不再刷屏
- 偏好快照 A/B：两组偏好（收藏/别名/昵称/标签/主题/快捷键）一键保存切换
- 上次结果回看：详情页显示最近一次执行状态与时间，可离线回看输出
- 高风险动作二次确认：destructive 动作需输入动作原名才能执行（10 秒内免重复）
- 界面字号三档（小/中/大）：外观面板即时切换

## [0.12.0] - 2026-10-27

### Added

- **启动器第七轮十项：协作与自动化**。单人体验六轮之后，这一轮开始解决「把能力交给别人」：

  - **深链二维码**：动作详情一键生成二维码（零依赖 SVG 生成器，离线），手机扫码直达。
  - **插件能力清单导出**：插件主页一键导出 Markdown 报告（动作/风险/依赖/设置），
    同事装之前先看这份就知道它会动什么。
  - **定时执行**：只读动作可设间隔自动跑（界面开着才执行——刻意不做后台守护，
    守护是服务的职责，不是启动器的）。
  - **执行队列可视化**：连续触发执行时显示「排队中」，不再像没反应。
  - **结果分享卡**：一键生成带成败/耗时/输出的摘要文本，复制到剪贴板。
  - **插件履历**：插件主页显示安装时间与来源。
  - **分享搜索直达**：`#/q=` 链接进来自动记入最近搜索，下次一点即回。
  - **统计页插件直达**：最活跃插件排行可点进插件主页。
  - **键盘焦点环**：Tab 导航有清晰的 focus-visible 描边。
  - **测试齐备**：新增 `test/qr-smoke.mjs`（7 项结构断言），全量 21 文件 / 558 断言。

  二维码生成器是纯函数模块（`web/qrcode.js`，ISO/IEC 18004 标准 byte 模式 1–5 版），
  不引入任何依赖；QR 结构用不变量单测（确定性/finder 存在/版本自适应/超长报错/中文）。

## [0.11.0] - 2026-10-26

### Added

- **启动器第六轮十项：让数据开口说话**。这一轮把使用数据从「数字」变成「图形」，把
  配置从「只能本机用」变成「可以带走」：

  - **执行趋势迷你图**：统计页近 7 天柱状图，成功蓝柱、失败红柱，一眼看出哪天翻车。
  - **小时热力图**：一天中什么时候在用，24 格按小时计数。
  - **标签页标题徽标**：有进程在跑时标题变「(N) zerokit」，切到别的标签页也不会忘。
  - **结果对比导出 Markdown**：两次结果的对比弹窗可直接导出，贴 issue 里就能用。
  - **动作详情复制 JSON**：一键复制动作定义（type/risk/params/steps），写文档、问 AI 都方便。
  - **快捷键速查动态化**：F1–F12 绑定实时列进速查弹窗，绑了什么一眼可见。
  - **空态插画文案升级**：搜不到时给 🔍 插画与「可能是太具体 / 还没装」的原因分析。
  - **偏好导出 / 导入**：收藏、备注、别名、标签、快捷键、主题一键备份成 JSON；
    换电脑前先导出，导入只认 `zerokit.` 开头的键（不碰其它站点数据）。
  - **每日 AI 日报**：统计页一键生成今日小结（次数/成功失败/平均耗时/最常用/失败提示），
    本地拼装、可复制，不联网、不花钱。
  - **测试齐备**：新增 3 项接口断言，全量 20 文件 / 551 断言。

  新增两个接口：`POST /api/prefs/export` / `POST /api/prefs/import`（只认 `zerokit.` 前缀，
  坏形状 400）；其余全部纯前端。

## [0.10.0] - 2026-10-26

### Added

- **启动器第五轮十项：越用越顺手**。这一轮不新增任何大接口，主打「让已经有的东西长在手上」：

  - **工作台会话恢复**：刷新页面后 AI 对话还在（服务端会话存续期内自动恢复转录），
    「新会话」随时清空重开。
  - **结果收藏夹 `#/saved`**：结果卡一键收藏，底部「收藏」入口集中翻看，可删除、可清空；
    只存本机。
  - **动作快捷键 F1–F12**：详情页「快捷键」给任意动作绑一个功能键，全局生效、随时直跑。
  - **剪贴板识别提示**：点「剪贴板」粘入内容后，识别出对应动作时置顶并提示「剪贴板识别为 X」。
  - **结果内查找**：结果卡内实时高亮搜索（Enter 跳下一个命中）。
  - **插件面板排序**：按名称 / 动作数 / 安装时间排序，偏好记住。
  - **执行备注**：给一次执行写一句话备注（本机保存），详情页角标显示。
  - **主题快切按钮**：头部 ☀/🌙 一键在深浅之间切换（`Ctrl+Shift+D`），不动三档配置。
  - **结果卡折叠**：长结果一键收起 / 展开，翻列表不被大结果淹没。
  - **测试齐备**：全量 20 文件 / 548 断言保持全绿。

  新增一个只读接口 `GET /api/chat/state`（工作台恢复用）；其余全部纯前端，数据只存本机。

## [0.9.0] - 2026-10-26

### Added

- **启动器第四轮十项：让插件「从 0 到 1」和「用了之后」都更顺**。这轮的两个关键词是
  **门槛**与**反馈**：把作者从 0 到 1 的路径搬进界面，把用户跑完之后的每一步都给出
  可见的反馈。

  - **新建插件**：插件面板点「新建插件」，答三个问题（id / 名字 / 语言）就生成能直接跑的
    最小骨架，**自动进入开发模式**——改文件即生效，不用碰终端。
  - **装前试跑**：集市预览里每个**只读动作**多一个「装前试跑」按钮，用临时目录里的代码
    **真跑一次**给你看结果；有副作用的动作明确标注「装后可用」，绝不偷偷执行。
  - **表格排序与千分位**：结果表格点列头即排序（数字列按数值、文本列按字典序，再点反向），
    数字自动千分位，大数字一眼可比。
  - **插件批量操作**：全选 + 一键「批量检查更新」，汇总「N 个已更新 / N 个已最新」。
  - **插件标签**：给插件打自定义标签（如「常用」「工作」），标签只存本机。
  - **动作别名**：给动作起个顺口的名字（如给「磁盘占用」起「磁盘」），在搜索框输入别名
    **直接命中**那个动作——你的词汇，你的入口。
  - **组合动作试走**：链路详情一键「试走一遍」，不执行、纯推演每步会引用谁、哪些参数
    是写死的——安装/修改清单后先走一遍再跑。
  - **结果对比**：同动作跑两次后可「与最新对比」，逐字段列出变化（旧值 → 新值）。
  - **导出 CSV / JSON**：结果一键导出，Excel / 脚本直接吃。
  - **全局统计页 `#/stats`**：总执行次数、成功率、平均耗时、最活跃插件、近 7 天趋势
    （成功/失败分色）。全部来自本机记录，不上传任何数据。

  新增两个接口：`POST /api/plugin/new`（复用内核 scaffold 的全部校验）、
  `POST /api/market/tryrun`（只放行 read 风险）。测试增至 20 文件 / **548 项断言**。

## [0.8.0] - 2026-10-25

### Added

- **启动器第三轮十项：把「管」搬进界面**。前两轮解决「看得见」，这一轮解决「不用开终端也能管」：

  - **MCP 授权面板**（`#/mcp`）：所有有副作用的动作一屏列出，一键允许 / 撤销 AI 调用；
    与 `zkit mcp allow` 共用同一份名单，改哪边都算数。
  - **插件配置编辑器**：详情页直接改设置项（secret 掩码回填、留空不改），保存后立即生效。
  - **确认弹窗升级**：高风险动作会先说清「会改动或删除数据，且不可自动撤销」，再让你看命令。
  - **组合动作链路图**：每一步的输入来自哪里、参数是什么，画成流程而不是一行文字。
  - **全局命令面板（Ctrl+P / Ctrl+K）**：键盘直达任何动作或页面，模糊匹配。
  - **空状态引导**：搜不到时给「清空 / 去集市 / 问工作台」三个可点建议，不再是死胡同。
  - **插件分享**：git 来源的插件一键复制 `zkit plugin add <url>`，发给同事就能装。
  - **高风险动作执行后的安心提示**：明说 zerokit 不猜怎么撤销，给审计日志入口与手工回退思路。
  - **快捷键速查新增「直达页面」**：所有深链接列成可点入口。
  - **键盘效率**：Home / End / PageUp / PageDown 在列表里可用了。

## [0.7.0] - 2026-10-25

### Added

- **启动器第二轮十项体验：把「看不见的东西」搬到眼前**。上一轮解决的是「顺手」，
  这一轮解决的是「不敢用」——命令到底会执行什么、上次失败为什么、缺的依赖怎么补，
  现在都能在界面上看见。

  - **外观面板**：主题三档（深色 / 浅色 / 跟随系统）+ **六套强调色**，点一下立刻生效、
    刷新后保持。强调色只改交互色，不动可读性。
  - **风险筛选与搜索历史**：列表顶部一排 chip（全部 / 收藏 / 只读 / 会改动 / 高风险）
    带实时计数；「最近搜索」把搜过的词留在本机，一点即回。
  - **命令预览**：执行前先在界面上看到**真正要跑的 argv**，密钥显示为 `******`，
    带占位符时提示「执行时才展开」。不用再靠脑补确认弹窗里那一行。
  - **审计日志页**：每次执行 / 被拒 / 失败都列出来，可按决策筛、按插件或错误搜，
    点开看命令行、退出码、耗时；时间按本机时区显示。
  - **环境自检页**：解释器、插件依赖、命令依赖、必填配置、组合动作引用，一页看完，
    每条问题都附**可复制的修复命令**；支持「重新检查」。
  - **插件使用统计**：插件面板顶部给出最常用动作排行（本机计数）、缺依赖与缺配置的
    汇总数，数字可点进对应插件——「哪里该修」不再靠翻文档。
  - **调用方式**：详情页直接给出这个动作在 CLI、MCP、深链里的三种调法，一键复制，
    方便把能力交给脚本或 AI 客户端。
  - **导出 Markdown**：结果一键导出为 Markdown（数组→表格、对象→两列、其余→代码块），
    带成功/失败、耗时与命令行，贴到 issue / 周报里就能用。
  - **最近执行**：首页直接列出跨插件最近 5 次执行，点一下回到那个动作，失败与耗时
    一眼可见。
  - 十项里有七项是纯前端（`web/extras.js` 的可单测纯函数 + localStorage，前缀
    `zerokit.`），命令预览 / 日志 / 自检新增三个**只读本机数据**的接口。

  `test/ui2-api-smoke.mjs` 覆盖三个新接口与插件载荷的聚合字段；全量测试增至
  20 个文件 / 531 项断言。

## [0.6.0] - 2026-10-25

### Added

- **启动器一次补齐十项日常体验**，全部纯前端、离线可用，不新增任何后端接口：

  - **主题**：深色 / 浅色 / 跟随系统三档，一键切换、刷新后保持；浅色不是简单反色，
    阴影、边框、强调色都单独调过。
  - **快捷键浮层**：`Ctrl + /` 随时唤出，七个常用操作一屏说清（`Ctrl+K` 聚焦搜索、
    `?` 进 AI 工作台等），底部常驻一行提示。
  - **动作收藏**：动作名右侧星标一点即收藏；空搜索时「收藏优先」置顶并显示计数。
    收藏只存在本机，不占服务端任何状态。
  - **搜索命中高亮**：标题里命中的词用暖色标出，一眼看出这条为什么会被搜到。
  - **结果工具条**：结果卡片右上角「复制 / 下载 / 再跑一次」——复制走剪贴板，
    下载用 `Blob` 导出，不落临时文件。
  - **参数记忆**：执行过的参数按动作记住（`secret` 字段不记），下次打开直接带入，
    旁边给「清除记忆」。
  - **执行历史**：详情页保留最近 5 次执行（时间、状态、耗时、「重跑」），不用翻终端。
  - **插件健康概览**：插件面板顶部统计卡（动作数 / 组合动作 / 缺命令依赖 /
    缺插件依赖 / 缺配置），有问题直接点名插件。
  - **插件主页**：每个插件有独立主页（`#/plugins/<id>`），动作按风险摊开，
    可一键跳去配置或返回列表。
  - **AI 工作台建议**：工作台空态给四个可直接点的中文任务（系统概况、公网 IP、
    剪贴板、文件搜索），不知道能问什么时有个起点。

  测试：`test/extras-smoke.mjs` 23 项纯函数断言（主题解析、高亮分段、收藏排序、
  参数记忆、历史上限、健康统计、建议列表），`webui-smoke` 增 3 项接线断言；
  十项均按功能逐张真机截图验证。

## [0.5.0] - 2026-10-25

### Added

- **启动器内置集市面板（`#/market`）。** 集市此前只活在终端里：想装什么得先切出去
  `zkit market add` / `search` / `install`，再回来刷新——「发现插件」这一步在门面上是空的。
  现在顶部「集市」直接列出已添加的集市（本地目录 / git 都认），支持跨集市搜索、刷新、
  移除；点「安装」先把插件的每个动作（id / 标题 / 风险 / **真实命令**）摊开，
  确认后才落地，可勾选连带补装插件依赖；已装条目显示「已装 vX」，不会重复装。
  确认令牌绑定「集市 + 插件 id」——预览的是 A、实际装的是 B 会被拒绝。

## [0.4.0] - 2026-10-24

### Added

- **插件依赖：`[requires] plugins` + 一键补齐。** 组合动作让插件之间开始互相引用，
  「装了 A 却没装 B」于是变成一种新失败——错误出现在执行到第 3 步时。现在可以在清单里
  声明对其它 zerokit 插件的依赖：安装/更新后立刻提示缺什么、给出可照抄的
  `zkit plugin install <id>`；加 `--with-deps`（界面里是安装预览里的勾选框）会从
  仓库自带示例或已添加的集市里递归补齐（最多 6 层、防环）。组合动作的跨插件引用
  会自动折算成依赖；卸载还有插件依赖的插件会被拒绝（`--force` 放行）；
  `zkit plugin deps` 看依赖树、`doctor` 把缺依赖算进自检失败。

  **边界是有意收窄的**：只搬 zerokit 插件目录，**不代装 node 模块 / pip 包、
  绝不执行任何安装脚本**——第三方包的 postinstall 就是任意代码执行，不能塞进
  插件的安装流程里。

### Fixed

- **`[requires]` 命令依赖此前从未生效。** 清单示例与文档写的都是顶层 `[requires]`，
  但解析器读的是 `[plugin]` 下的 `requires`，于是它永远是空对象：`proxy` 声明依赖
  python、`show` 里的依赖行、执行前的「python 没装」检查**全都是摆设**。
  现在顶层写法优先、`[plugin].requires` 作为兼容回退，并补了断言钉住这两种写法。

## [0.3.0] - 2026-10-23

### Added

- **插件设置项（`[[setting]]`）：装一次、长期生效的配置，四端共用一份。**
  插件可以声明端点、账号、API Key 这类配置项（`name` / `type` / `default` / `secret` /
  `enum`），值存 `~/.zerokit/settings/<插件id>.json`（0600、原子写）。插件里用
  `{setting.token}` 取用，或者读 `ZEROKIT_SETTING_TOKEN` 环境变量；`zkit config`
  提供 `list/get/set/unset`，密钥建议 `--stdin` 传入，启动器的插件面板里有同一份表单。

  安全语义是显式的：密钥**明文存储、不加密、不进钥匙串**（安全边界是操作系统账号），
  展示、确认框、审计日志一律只回 `******`，CLI 要看真值必须 `--reveal`；
  `secret` 项不允许有 `default`（避免跟着清单进 git）；必填项缺失或值非法时在**执行前**
  拒绝并给出修复命令，不会静默拿默认值跑；`{setting.x}` 引用了没声明的项，**安装清单时**
  就报错。

### Fixed

- **审计日志不再因数据目录不可写而让整次调用抛异常。** 此前写审计流失败（目录被删、
  权限变了）会让动作本身崩掉——审计是旁路记录，不该成为主链路的单点。现在写失败吞掉，
  `ZEROKIT_VERBOSE=1` 时在 stderr 留一行原因。
- **集市登记表里三个示例插件的版本号落后于清单**（`clipboard` / `ip` / `proxy`
  自报 1.1.0，集市里还是 1.0.0），已对齐，避免安装前看到的版本与装完的不一致。
- **`--password={pass}` 这类内联写法的密钥打码从未生效。** 确认框与审计里展示的 argv
  是**展开后**的字符串，而打码函数比对的是 `{pass}` 模板，于是真值原样出现在
  「将要执行的命令」里。现在 `buildArgv` 同时产出 `argv`（真值）与 `redacted`（掩码），
  界面/确认框/审计只拿后者，内联前缀写法也按值匹配打码。

## [0.2.0] - 2026-10-21

### Changed

- **CI 测试矩阵从「只在 windows-latest」放开到三个平台**
  （ubuntu / macos / windows，各跑 Node 22，另在 Linux 单独跑当前的 Node 24）。
  以前只测 Windows 的理由是插件深度绑定它——代价是平台债永远看不见：
  macOS 上那 3 个失败一直到有人手动跑才发现。插件层跨平台化完成后，
  测试断言也跟着按平台分支了，这里把矩阵放开。顺手把 Linux 剪贴板的
  真实路径覆盖上（CI 装 `xclip` + `xvfb`，套件在 `xvfb-run` 下跑）。

  给写测试的人的提醒：Linux 上剪贴板工具缺失时，套件断言那句「需要
  xclip/xsel」的安装提示，而不是静默跳过——红要红在环境上，
  不能红在看不见的地方。

### Fixed

- **`tsc --noEmit` 重新变干净，并且 CI 现在真的会跑它。**
  `package.json` 里一直有 `typecheck` 脚本、文档一直写着「tsc 干净」，
  但 CI 与本地 `lint.sh` **都没有执行过这条命令**，于是两个只有类型检查才
  看得见的错误在核心里躺了很久：

  - `src/core/proxy.ts`——`@types/node` 22 起 `Buffer` 是泛型的，`Buffer.slice()`
    给出 `Buffer<ArrayBufferLike>`，跟 `Buffer.concat()` 的 `Buffer<ArrayBuffer>`
    互不相容。运行期毫无差别，只有 `tsc` 会报 TS2322。
  - `src/core/scaffold.ts`——`ScaffoldResult.load` 声明成了 `PluginEntry`
    （要求 `dir` 字段），实际赋的是 `loadDir()` 的 `LoadResult`（没有 `dir`）。
    消费方从来只读 `.plugin` / `.errors` / `.warnings`，所以一直没出事。

  新增 `typecheck` job（固定 ubuntu，类型检查与平台无关），并把它接进
  `CI 总览` 的 `needs` / `R_*` / 汇总表三处。新增 `test/ci-smoke.mjs`
  断言这条接线不会再次断开——这类「配置漂移」跑产品代码是发现不了的：
  文档写着干净、测试全绿、CI 全绿，而真相是那条命令从来没人执行。

### Added

- **组合动作（`type = "chain"`）：把已有动作按顺序拼成新动作，不用写代码。**
  每一步引用一个已有动作（`<插件id>.<动作id>`，本插件写 `self.<动作id>`），
  上一步的 stdout 用 `{别名}`、结构化结果用 `{别名.data.字段}` 带进下一步的参数；
  整条链路还能声明 `template`，把结果拼成一句话。四个面自动派生：CLI 多一条
  `zkit run`、MCP 多一个工具、启动器多一张表单和链路详情、AI 工作台一次调用就能
  完成多步。

  安全边界不含糊：链路的 `risk` 必须 ≥ 每一步的 `risk`，运行时逐一比对、
  不够就 **fail-closed**（否则一条 `read` 链路就能偷跑 `destructive` 步骤、
  绕过确认闸门）；不支持嵌套与后台步骤；所有步骤**先静态校验再执行**——
  不会先写完文件、再告诉你第三步引用的插件没装。`zkit doctor` 也会提前指出
  链路里引用了没装的插件或不存在动作。

  示例：`sysinfo` 新增 `brief`——把「系统概况」和「最吃内存的进程」两步拼成一段播报。

- **http 动作与 AI 工作台走系统代理。** 以前设了 `http_proxy` 也没用：Node 内置
  fetch 会把 `proxy` 选项**静默丢弃**（实测代理指向一个根本不存在的端口，请求也
  照样直连成功），于是流量绕过代理直接打到目标站，而没有任何地方会报错。
  现在内核自带代理支持：
  - 认 `http_proxy` / `https_proxy` / `all_proxy`（大小写都认），也认
    `config.toml` 里新增的 `[proxy]` 段（`url` / `no_proxy` 两个键）；
  - `no_proxy` 优先级高于代理，支持逗号分隔的域名 / 后缀 / IP / `*`；
  - https 目标走 CONNECT 隧道，http 目标走代理转发（absolute-form 请求行）；
  - 代理地址里带 `user:pass` 时走 `Proxy-Authorization`，且密码不会泄进错误信息；
  - 错误信息分得清「代理连不上」「代理拒绝建隧道」「代理要认证（407）」
    「经代理等响应超时」，而不是笼统一句「请求失败」。

  没配代理时行为与改动前**完全一致**（走原生 fetch）。`plugin add` / `plugin update`
  走的是 `git`，本来就认代理，不受影响。

## [0.1.0] - 2026-10-12

首个公开版本。「一份 `plugin.toml` 同时派生四个面（CLI / MCP / 启动器 / AI 工作台）」
的完整闭环：内核与执行收口、插件集市、插件更新、uTools 兼容层、原生壳
（Tauri），以及从脚手架到开发模式再到转正发布的完整插件开发链路。
纯本地、纯离线、无构建步骤，293 项断言一条命令跑完。

### Added

- 插件脚手架与开发模式，写插件的门槛从「手写整份清单」降到「改生成的骨架」：
  - `zkit plugin new <id>`——生成带教学注释的最小可用骨架（`--runtime python`、
    `--web` 附富交互页面骨架），生成即校验，并当场打印这个插件在四个面
    （CLI / MCP 工具 / 启动器 / 工作台）的样子；
  - `zkit plugin dev <目录>`——开发模式：以链接（Windows junction / 类 Unix
    symlink）安装本地目录，改 `plugin.toml` 或脚本**即生效**，四个面下一次
    调用全部跟上；`zkit plugin remove` 只删链接、不碰源目录；dev 状态下
    `zkit plugin add <同一目录>` 自动转正为真实副本；`plugin update` 对
    dev 插件如实提示「改源码即生效」而不是瞎更新；
  - `zkit plugin validate <目录>`——对任意目录校验清单并摊开全部能力，
    不要求已安装。


- 插件自带的富交互页面（Web 面）：动作声明 `render = "web"` 并在插件目录放
  `web/index.html`，结果交给插件自己的页面渲染（沙箱 iframe）。HTML 自动注入
  `zkit` 桥——页面可读取执行上下文、调用本插件的其它动作；页面拿不到会话令牌，
  执行必须经宿主转发，确认策略无法绕过。CLI 新增 `zkit web <插件id>` 直达。
- `output = "html"` 落地：stdout 即 HTML 片段时，启动器在沙箱 iframe 里直接渲染。
- 示例插件 `sysinfo` 的「系统概况」动作改为 web 形态（自带仪表盘页面，可经桥刷新）。
- 示例插件跨平台：剪贴板历史（clipboard）在 macOS（pbpaste/pbcopy）与
  Linux（xclip/xsel，缺了给安装指引）完整可用——新增 node 版轮询器
  `watch.mjs`（与 `watch.ps1` 行协议一致），判活改用 `process.kill(pid, 0)`；
  `sysinfo` 的进程列表支持 BSD ps（macOS 按内存排序，应用名提取不再截断）。
- http 动作的网络错误在检测到代理环境变量时附一句说明（Node 内置 fetch
  不走 `http_proxy`/`https_proxy`，直连失败时提示先 `unset`）。
- 插件更新：安装时记录来源（git / 集市 / 自带 / 本地目录），`zkit plugin
  update [id]` 检查并更新——版本变化与**动作增删**摊开确认后替换安装（备份式，
  失败回滚；插件数据目录不受影响）。本地 HTTP 面同步提供 `/api/plugin/install`
  （能力摊开 + 确认令牌）、`/api/plugin/check`、`/api/plugin/update`。
- 启动器界面重做：浏览态动作**按插件分组**（组头显示名称/版本/动作数，可折叠），
  搜索态保持扁平；新增**「插件」管理面板**（`#/plugins`）——粘贴 git 地址或本地
  目录安装（能力摊开预览 + 确认）、检查更新（版本与动作增删）、两步确认卸载。
- 动作执行时给插件注入 `ZEROKIT_PLUGIN_DATA_DIR` / `ZEROKIT_HOME` 环境变量
  （`{data_dir}` 占位符的环境变量等价物）；`proxy` 示例的配置与日志迁到数据目录，
  老位置自动兼容沿用。
- GitHub 项目基建：CI（测试矩阵 / 工作流静态检查 / 提交规范 / 安全扫描）、
  Issue 与 PR 模板、Dependabot、自动打标、Stale 清理、OSSF Scorecard。
- 治理文件：LICENSE（MIT）、CONTRIBUTING、CODE_OF_CONDUCT、SECURITY、MAINTAINERS。

### Fixed

- `zkit ui --open` 在非 Windows 平台上崩溃（原来只会用 Windows 的
  `cmd /c start` 打开浏览器，且错误处理接不住失败）。

### Changed

- `proxy` 示例插件默认白名单从特定公司域名改为 `example.com` 模板值，
  版本升至 1.1.0；`clipboard` 升至 1.1.0。
- 示例插件 `jlc-proxy` 更名为 `proxy`，插件目录自包含
  （不再指向外部安装路径）。

## [1.69.0] - 2026-11-07


### Added

- `zkit why <报错原文>`——把报错翻译成「发生了什么 + 下一步敲什么」，与 Web 错误知识库同源（同一份 ERROR_BOOK，CLI 侧 createRequire 转发 import）；`--last` 直接解释最近一条失败记录；认不出诚实说 exit 1 并给排查方向；`--json` 机读 {kind,cause,next}。
- `zkit config <插件> env`——生成脚本里引用设置项的环境变量引导（bash `export` / `--shell fish` `set -x`），值恒掩码只给键名；`--json` 机读。
- `zkit logs --errors`（同义 `--failed`）——审计日志只列失败记录。
- 修复：审计日志里 `decision=allow` 但带 `error` 字段的记录此前显示绿色 ✓，现按失败红 ✗。

## [1.71.0] - 2026-11-07

### Added

- Web 端 .zshare 分享闭环：结果区新增「分享包」下载（与 CLI buildSharePack 同构，read 带结果）；设置抽屉「导入分享包」（选文件→校验→展示：动作/时间/来源环境/指纹/结果预览，「来自分享包」徽标视觉区分）；导入包可本机重放（read 直接跑、mutate 弹确认、destructive 显示拒绝原因不可点）；Web 端指纹走 WebCrypto SHA-256（与 CLI 同结果）；新增 `/api/share/import` 端点（校验+审计 share-import）；坏包拒绝文案与 CLI 同源。

## [2.7.0] - 2026-11-09

### Added

- 桌面壳与 CLI/启动器一致性巡检：托盘「打开设置」从跳回首页改为真正打开设置抽屉（openDrawer 挂 window 供壳 eval 调用）；热键对照表 docs/reference/desktop-keys.md（全局 Alt+Space 系 vs UI Ctrl 系分层审计原则——两层永不交叉）；Cargo/main.rs 补版本语义注释（壳号即内核号，release-prep 五处同步保证）。

## [3.13.0] - 2026-11-09

### Added

- 总检页深化——历史趋势与导出：/api/health-snapshot GET 落盘 health-history.jsonl（保留 60 条）；/api/health-history GET 端点；UI dashboard 历史趋势区（最近 10 条快照表）；CLI zkit dashboard --history（文本历史）/--export 文件（当前快照 JSON 导出）；I18N dashHist 四键 zh/en。
