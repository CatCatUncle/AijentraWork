# 企业内网接入自有模型，怎样验收 AI 办公助手能交付 Excel 和 PPT？

模型回复“我来读文件”，不代表它已经发出了读文件的请求。即使请求发出去了，也不代表工作台拿到了文件，更不代表最后交付的表格能重算。

我们是艾景特工作（又称艾景特办公，Aijentra Work，原 OpenWorkBuddy）项目团队。下面先给业务人员一份可以当场改数的验收题，再给工程师一个可复现的反例。**我们跑过的是模拟接口实验，没有用它给任何真实模型打分。**

## 现场题：改一个单价，再验两份文件

把下面三行保存为 UTF-8 文件 `orders.csv`。两轮都用同一套模型、权限和工具配置，关闭额外数据源。每轮用新任务和独立输出目录，保留两版文件。不要把预期合计写进提示词。

```csv
商品,数量,单价
甲,12,7
乙,5,9
```

> 读取 orders.csv，交付一份 Excel 和一页 PPT。Excel 保留原始三列，第四列用公式计算各行金额，末行用公式求合计。PPT 用可编辑表格列出商品及金额，并用可编辑文本写出合计。不要把表格或数字做成图片。只依据输入文件，不补税费或折扣。

第二轮只把乙的单价从 9 改为 11，其余输入不变。

| 检查项 | 第一轮 | 第二轮 |
|---|---:|---:|
| 甲的金额 | 84 | 84 |
| 乙的金额 | 45 | 55 |
| Excel 和 PPT 各自显示的合计 | 129 | 139 |

两轮文件都要在办公软件里打开。再复制第一轮 Excel，手动把乙的单价改为 11 并重算。若合计仍是 129，检查公式栏、引用范围和计算模式。在 PPT 里选中乙的金额，修改并另存，重新打开确认改动保留。**这道题不要求 PPT 随 Excel 自动更新。**

## 如果只能聊天，先看哪一步没完成？

| 现场看到的现象 | 下一步核对 |
|---|---|
| 能回复文字，没有文件 | 先看任务记录里有没有读表或生成文件的实际动作。若采用工具调用，核对请求是否提供工具、响应是否被解析成调用。 |
| 有读文件请求，拿不到数据 | 核对实际任务身份、工作目录、文件名和工具返回结果。发出请求不算读取成功。 |
| 表格能打开，第二轮 PPT 仍是 129 | 查看这次任务读入的单价、写出的路径和交付文件版本，先排除拿错旧文件。 |
| 数字都对，但不能改 | 分别核对单元格公式和幻灯片对象，不能只验截图。 |

文件可能由工作台预先解析，也可能经其他工具处理。不要把“必须出现某个工具名”当成所有产品的验收条件。企业若要求数据不出内网，还要另查推理地址、连接器和出站记录；这道题不验证网络隔离。

## 复现实验：同一句回复，工具请求可以是零个，也可以是一个

我们在[固定版本](https://github.com/CatCatUncle/AijentraWork/tree/d04b698209204a3adff515225b2b9069b425e4f4)的 Ollama 原生接口适配器上做了对照。请求都提供同一个工具，两次响应的文字相同。B 组只多了一个结构化的 `tool_calls` 字段。

```text
A 我来读文件。 0 -
B 我来读文件。 1 orders.md
```

第三列是适配器解析出的工具调用数，第四列是请求中的路径。**B 组只证明解析出了请求，没读文件。** 这里特意用虚构的 `orders.md` 测协议，与上面的 CSV 业务题分开。实验不需要真实模型、员工数据或 API Key。

<details>
<summary>复现方法和完整脚本（Node.js）</summary>

在已安装项目依赖的上述版本仓库根目录执行。我们的运行环境为 Node.js v25.4.0。脚本在单独的 Node 进程内替换网络请求并在结束时还原，不启动 Ollama，也不执行工具。

```bash
node --input-type=commonjs <<'JS'
const assert = require("node:assert/strict");
const { createLLM } = require("./src/core/model/llm");
const tools = [{
  name: "read_file", description: "读取指定文件",
  input_schema: {type:"object", properties:{path:{type:"string"}}, required:["path"]}
}];
const llm = createLLM({
  models:[{name:"验收",provider:"ollama",model:"demo",
           base_url:"http://127.0.0.1:1",api_key:"",stream:false}],
  active_model:"验收"
});
const original = global.fetch;
async function run(withCall) {
  let sent = 0;
  global.fetch = async (url, opts) => {
    sent++;
    assert.equal(new URL(url).pathname, "/api/chat");
    assert.equal(JSON.parse(opts.body).tools[0].function.name, "read_file");
    const message = {role:"assistant",content:"我来读文件。"};
    if (withCall) message.tool_calls = [
      {function:{name:"read_file",arguments:{path:"orders.md"}}}
    ];
    return Response.json({message,done:true,done_reason:"stop"});
  };
  const r = await llm.chat({
    system:"",history:[{role:"user",content:"请读取 orders.md"}],tools
  });
  assert.equal(sent, 1);
  assert.equal(r.text, "我来读文件。");
  assert.equal(r.toolCalls.length, withCall ? 1 : 0);
  const call = r.toolCalls[0];
  if (withCall) {
    assert.equal(call.name, "read_file");
    assert.equal(call.input.path, "orders.md");
  }
  console.log(withCall ? "B" : "A", r.text, r.toolCalls.length, call?.input.path ?? "-");
}
(async () => {
  try { await run(false); await run(true); }
  finally { global.fetch = original; }
})().catch(err => { console.error(err); process.exitCode = 1; });
JS
```

若要继续核对工具结果如何传回下一轮请求，在同一目录执行 `node test/api-formats.js`。本次该套件共 16 项通过、0 项失败，包含多种接口格式，不是 16 款模型实测。参见[模拟服务端及断言](https://github.com/CatCatUncle/AijentraWork/blob/d04b698209204a3adff515225b2b9069b425e4f4/test/api-formats.js#L188-L232)和[响应处理代码](https://github.com/CatCatUncle/AijentraWork/blob/d04b698209204a3adff515225b2b9069b425e4f4/src/core/model/llm.js#L1364-L1416)。

</details>

## 已有内网模型，软件授权怎么询价？

自有推理服务和办公软件的使用权要分别确认。按项目[商业授权说明](../COMMERCIAL-LICENSE.md)，公司将艾景特工作投入实际业务前需取得相应商业授权。采购方可以带着两轮验收结果，按下面的格式[填写企业自用询价单](https://aijentra.com/ai-office/?utm_source=github&utm_medium=model-acceptance&utm_campaign=license#quote-internal)：

> 公司内部使用，预计去重人数 ___，生产环境 ___ 套、测试环境 ___ 套，计划使用 ___ 年。已有内网模型，接口格式为 ___，由我方部署。请单列软件授权范围、计费单位和测试环境费用。如需协助对接模型或完成验收，请另列实施服务费用。

只提供脱敏的汇总结果，不要附密钥或真实订单。接口选项见[配置模型](配置模型.md)。本文由项目方使用 AI 辅助整理，模拟结果可按上面的脚本复核。
