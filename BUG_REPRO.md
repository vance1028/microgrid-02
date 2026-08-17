# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一个只是把参数写坏了的请求被答成了 404：POST /api/batteries/batt-1/recharge 传 {"soc":"not found"}，本该是 400 坏请求（SOC 不是个数字），实际拿到 404 找不到对象——而 batt-1 明明在账上。帮我修掉。

约定是：一次失败该答哪个状态码，取决于它到底是哪一种失败——找不到对象答 404，当前状态不允许这么做答 409，其余答 400。一句话里提到了某条规则，并不等于那条规则被违反了。现在的表现：

1. 把某条规则的说明一字不差地当成一个失败交给接入层分类，得到的是那条规则对应的状态码；九条规则逐个试，九次全中；
2. 把规则原文引在一句更长的话里（例如「配置校验失败：规则 “……” 未启用」），同样被答成那条规则的状态码，本该是 400；
3. 「配置文件 config/config.json not found，已使用默认值」被答成 404；「sampler for compartment batt-9 not found in registry」被答成 404；「metric label not found，跳过上报」也被答成 404——这三句都只是提到了这几个字，并不是「找不到对象」；
4. 真正的规则失败分类是对的：九种规则直接分类全部正确，被包一层、两层、三层之后也全部正确——这两条反而是对的；
5. 「boom」、空字符串、一句解析失败、「温度读数超出量程」这几种不相干的失败照旧落到 400——这一条也是对的；
6. 接口上：那一次 {"soc":"not found"} 从 400 变成 404，其余 21 次请求的状态码与响应体一模一样，账面数据一个字都没变。

复现：POST /api/batteries/batt-1/recharge，请求体 {"soc":"not found"}，看状态码。

期望行为：
- 一次失败是哪一类，只能由它本身是什么决定，不能由它读起来像什么决定；
- 照抄了规则措辞、或把规则原文引在更长句子里的失败，都必须落到 400；
- 九种真正的规则失败在直接给出与包一层、两层、三层之后都要分类正确；
- 不相干的失败照旧落到 400。

仓库里已有覆盖这个行为的测试。修完请保证 go test -timeout=120s -count=1 ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/microgrid-02
- 仓库地址：https://github.com/vance1028/microgrid-02.git
- parent SHA：5b4b582b77298c2e627d0ce82058f90894a3caed

## 复现步骤

```bash
git clone -- https://github.com/vance1028/microgrid-02.git bug-repro
cd bug-repro
git checkout --detach 5b4b582b77298c2e627d0ce82058f90894a3caed
go test ./internal/api/ -run TestStatus -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/api/ -run TestStatus -count=1 -v
=== RUN   TestStatusClassifiesEverySentinel
--- PASS: TestStatusClassifiesEverySentinel (0.00s)
=== RUN   TestStatusClassifiesThroughAnyDepthOfWrapping
--- PASS: TestStatusClassifiesThroughAnyDepthOfWrapping (0.00s)
=== RUN   TestStatusDoesNotClassifyByWording
    status_behavior_test.go:71: not found: 一个只是照抄了这句话、并不是该失败的错误被分类成 404，想要 400
    status_behavior_test.go:77: not found: 一个引用了这句话的配置错误被分类成 404，想要 400
    status_behavior_test.go:71: not applicable: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: not applicable: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: invalid mode transition: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: invalid mode transition: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: invalid battery state: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: invalid battery state: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: maintenance forbidden: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: maintenance forbidden: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: maintenance needs two: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: maintenance needs two: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: must discharge first: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: must discharge first: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: lower priority: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: lower priority: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: compartment busy: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: compartment busy: 一个引用了这句话的配置错误被分类成 409，想要 400
--- FAIL: TestStatusDoesNotClassifyByWording (0.00s)
=== RUN   TestStatusFallsBackToBadRequest
--- PASS: TestStatusFallsBackToBadRequest (0.00s)
=== RUN   TestStatusIsNotDecidedByAnotherSentinelsWording
    status_behavior_test.go:108: "配置文件 config/config.json not found，已使用默认值" 分类成 404，想要 400——它只是提到了这几个字，并不是「找不到对象」
    status_behavior_test.go:108: "sampler for compartment batt-9 not found in registry" 分类成 404，想要 400——它只是提到了这几个字，并不是「找不到对象」
    status_behavior_test.go:108: "metric label not found，跳过上报" 分类成 404，想要 400——它只是提到了这几个字，并不是「找不到对象」
--- FAIL: TestStatusIsNotDecidedByAnotherSentinelsWording (0.00s)
FAIL
FAIL	microgrid-duty/internal/api	0.003s
FAIL

```

stderr：

```text
warning: internal/api/status_behavior_test.go has type 100755, expected 100644
warning: internal/api/status_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/api/ -run TestStatus -count=1 -v
=== RUN   TestStatusClassifiesEverySentinel
--- PASS: TestStatusClassifiesEverySentinel (0.00s)
=== RUN   TestStatusClassifiesThroughAnyDepthOfWrapping
--- PASS: TestStatusClassifiesThroughAnyDepthOfWrapping (0.00s)
=== RUN   TestStatusDoesNotClassifyByWording
    status_behavior_test.go:71: not found: 一个只是照抄了这句话、并不是该失败的错误被分类成 404，想要 400
    status_behavior_test.go:77: not found: 一个引用了这句话的配置错误被分类成 404，想要 400
    status_behavior_test.go:71: not applicable: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: not applicable: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: invalid mode transition: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: invalid mode transition: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: invalid battery state: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: invalid battery state: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: maintenance forbidden: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: maintenance forbidden: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: maintenance needs two: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: maintenance needs two: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: must discharge first: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: must discharge first: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: lower priority: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: lower priority: 一个引用了这句话的配置错误被分类成 409，想要 400
    status_behavior_test.go:71: compartment busy: 一个只是照抄了这句话、并不是该失败的错误被分类成 409，想要 400
    status_behavior_test.go:77: compartment busy: 一个引用了这句话的配置错误被分类成 409，想要 400
--- FAIL: TestStatusDoesNotClassifyByWording (0.00s)
=== RUN   TestStatusFallsBackToBadRequest
--- PASS: TestStatusFallsBackToBadRequest (0.00s)
=== RUN   TestStatusIsNotDecidedByAnotherSentinelsWording
    status_behavior_test.go:108: "配置文件 config/config.json not found，已使用默认值" 分类成 404，想要 400——它只是提到了这几个字，并不是「找不到对象」
    status_behavior_test.go:108: "sampler for compartment batt-9 not found in registry" 分类成 404，想要 400——它只是提到了这几个字，并不是「找不到对象」
    status_behavior_test.go:108: "metric label not found，跳过上报" 分类成 404，想要 400——它只是提到了这几个字，并不是「找不到对象」
--- FAIL: TestStatusIsNotDecidedByAnotherSentinelsWording (0.00s)
FAIL
FAIL	microgrid-duty/internal/api	0.124s
FAIL

```

stderr：

```text
warning: internal/api/status_behavior_test.go has type 100755, expected 100644
warning: internal/api/status_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/api/ -run TestStatus -count=1 -v
2. 全量回归通过：go test -timeout=120s -count=1 ./...（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 gofmt -l . 均干净
4. 仓库自带的 Dockerfile 仍可 docker build 成功，容器起来后 GET /healthz 返回 200；docker build --target verify 在修复后的分支上通过
5. 断言的是公开行为：九种规则的直接分类、包一层/两层/三层之后的分类、照抄规则措辞的失败落到 400、把规则原文引在更长句子里的失败落到 400、三句只是提到「找不到」字样的消息落到 400，以及四种不相干失败的兜底
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「把匹配的文本改得更长更精确」来掩盖：用例里照抄的就是规则的原文本身，任何基于文本的判断都会继续命中
8. 不得改动九条规则的状态码映射本身：用例单独断言九种规则各自该答哪个码
