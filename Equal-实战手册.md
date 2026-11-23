给定 `[1, 2, 2]` 和 `[2]`，Equal 应该返回 `[False, True, True]`。一个输入只有一项，这一项就和另一侧的每个元素比较。这叫**标量广播**。

这次用 KitAgent 写出这个一维 Python 算子，再回答两个问题：空输入和不兼容的长度处理对了吗？把广播判断移出循环，在 CPU 上能省下多少时间？

## 启动离线工作台

准备 Linux 或 WSL2、Python 3.12、uv 和 Node.js 22.12+。演示用脚本给出模型的下一步动作，无需配置模型 API Key。Core 会实际写文件、启动 Python 进程、测量耗时。

在终端一克隆仓库并构建前端。如果已经有检出目录，从仓库根目录的 `npm` 命令开始。

```bash
git clone https://github.com/zed123214/kitagent.git
cd kitagent
npm ci --prefix frontend
npm run build --prefix frontend
uv sync --frozen --extra web --dev
```

在同一终端启动演示 Core。记下打印出来的工作目录，稍后可以去那里查看实现和原始采样。

```bash
demo_workspace="$(mktemp -d)/workspace"
echo "$demo_workspace"
uv run --frozen --extra web python -m agent_runtime.web.demo \
  --port 7438 --directory "$demo_workspace"
```

保持终端一运行。终端二进入同一仓库根目录，启动 Web 网关。

```bash
uv run --frozen --extra web agentrt-web --core-port 7438
```

打开终端二打印的完整启动链接。点击 **新建会话 → 开发 Equal 算子**，保留默认的「按需询问」，发送填好的任务。

> 开发 Equal 算子，支持标量广播，验证正确性并对比基线性能，生成开发报告。

## 三次审批，各看什么

| 等待审批的操作 | 点「允许一次」之前，看看什么 |
| --- | --- |
| ① 写入实现 · `write_file` | 打开 `operators/equal_<run_id>.py` 的待写入内容。等长时用 `zip(a, b)` 成对比较；一侧长度为 1 时，先取出标量，再遍历另一侧。 |
| ② 验证与计时 · `bash` | 卡片里的命令形如 `python check.py <run_id> operators/equal_<run_id>.py`。最后一个参数应指向刚写入的文件。实际页面会展开 Python 路径和本轮 ID。 |
| ③ 保存开发报告 · `write_file` | 在上一步的工具输出里找到 `PASS: Equal correctness 75/75`，再看待写入 `reports/<run_id>.md` 的三行计时数据。批准后，Agent 会读回报告。 |

![第二次审批，右侧卡片显示 check.py 将验证的实现文件](https://raw.githubusercontent.com/wiki/zed123214/kitagent/media/equal/approval.png)

*图中停在第二次审批。左侧对话说明了目的，右侧命令给出了本次验证的具体文件。*

## 读懂报告里的三行数

75 个用例由 **8 个固定结果、3 个应抛出 `ValueError` 的形状组合、64 个固定种子的随机用例**组成。例如，`equal([], [2])` 返回空列表；`equal([], [2, 3])` 则应报错。这两个例子可以检验实现有没有把所有空输入都当成同一种情况。

下表来自一次完整的浏览器运行（主线 `947e858`，Python 3.12.13，Linux x86_64，CPU）。基线逐元素取模定位输入，候选实现按等长或广播选择循环。每组先预热 3 次，再交替交换执行顺序，各采样 9 次；中位耗时包含输出列表分配。

| 输入长度 A / B | 形状 | 基线中位耗时 | 候选中位耗时 | 基线 / 候选 |
| --- | --- | ---: | ---: | ---: |
| 1,024 / 1,024 | 等长 | 0.030 ms | 0.011 ms | 2.61× |
| 65,536 / 65,536 | 等长 | 2.053 ms | 0.681 ms | 3.01× |
| 65,536 / 1 | 右侧广播 | 1.816 ms | 0.328 ms | 5.53× |

最后两行的输出长度相同。等长时要依次取出两侧的元素；右侧只有一个值时，候选实现可以把它取一次、用完整轮。你可以在自己的机器上重跑，比较这两行的耗时变化。表中比值由舍入前的中位数计算。[本轮原始采样 JSON](https://raw.githubusercontent.com/wiki/zed123214/kitagent/media/equal/samples.json)

## 把结果带走

在右侧点击 **本轮运行报告已就绪 → 导出运行报告**，得到一份包含任务、工具输入输出和审批记录的 Markdown。要继续研究实现或复算中位数，可在终端一打印的工作目录找到同一 `run_id` 对应的三个文件。

| 文件 | 内容 |
| --- | --- |
| `operators/equal_<run_id>.py` | 本轮写入并实际执行的候选实现 |
| `benchmarks/<run_id>.json` | 环境、用例计数及每组的全部计时样本 |
| `reports/<run_id>.md` | Agent 写入工作目录并读回的算子开发报告 |

[查看本轮完成画面](https://raw.githubusercontent.com/wiki/zed123214/kitagent/media/equal/result.png) · [阅读基线和用例](https://github.com/zed123214/kitagent/blob/947e858/src/agent_runtime/web/demo_operator.py) · [查看浏览器验收](https://github.com/zed123214/kitagent/blob/947e858/frontend/e2e/workbench.spec.ts)

在自己的机器上跑过？欢迎到 [Equal 开发实录](https://github.com/zed123214/kitagent/discussions/26) 分享输入形状、Python 版本和测量结果。
