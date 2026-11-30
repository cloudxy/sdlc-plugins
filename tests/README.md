# 测试目录组织说明

本目录按**被测职责域**划分，与 `scripts/` 子目录一一对应，禁止将测试脚本平铺堆积在 `tests/` 根目录。新增测试按归属落入对应子目录；共享测试夹具统一放进 `fixtures/`。

| 子目录 | 归属与被测范围 |
|---|---|
| [runtime/](runtime/) | `scripts/workflow.py`、`scripts/runtime/`（任务协议、持续工作、局部范围、零配置引导与路由、轻/严派单）及 `scripts/tools/` |
| [gates/](gates/) | `scripts/check-sdlc.sh` 阶段闸门夹具、`scripts/gates/`（闸门目录、状态视图、方法台账、结果指标、会话摘要、证据核验）与技能静态闸门 |
| [evals/](evals/) | `scripts/evals/`（受控评测协议、盲评、行为与触发冒烟工具） |
| [packaging/](packaging/) | `scripts/packaging/`（多宿主打包、项目级符号链接、vendor 漂移）与 `vendor/install.sh` |
| [fixtures/](fixtures/) | 跨测试共享的静态夹具与模拟脚本 |

维护本仓库时**仅运行受改动影响的定向测试，禁止遍历全量测试**：

```bash
python3 tests/<domain>/test_<affected>.py
bash tests/gates/test-check-sdlc.sh   # 仅在修改 scripts/check-sdlc.sh 或阶段闸门逻辑时运行
```
