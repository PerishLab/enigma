# Enigma

开工与交付或关闭 Issue 前须阅读 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、pull request、验收、版本与发布政策；本文件仅保留本封域章程与硬约束，不复写组织法源。

## Question

纯 `.sx` 生态在严禁数据相关分支、严禁数据相关查表且隔离宿主副作用的前提下，如何确定性地提供恒定时间现代密码原语与服务端证书公钥验签能力？此前，生态缺乏独立审计的纯 `.sx` 现代密码底座，导致摘要、认证加密、椭圆曲线密钥协商与传输层证书验签无法在不依赖外部宿主密码库的情况下闭环。

## Responsibility

Enigma（正式封域 / Standing Bailiwick，`Project #19 · Simplex · Wenzi / Enigma / Wangluo`）拥有面向纯 `.sx` 的现代密码原语与服务端证书公钥验签 Lemma `perish/enigma`。根 `simplex.toml`（`simplex.workspace/v1`）声明 `lemmas/enigma` 成员；外部单元测试规格归档于 `https://specs.enigma.perish.uk`，公开源码包与机械印章经 Wharf 受控发布至 `https://simplex.perish.uk/perish/enigma/<x.y.z>/<channel>/{source.tar, seal.toml}`，发行元数据归档于 `https://releases.enigma.perish.uk`。

- `mask` 提供恒定时间掩码与等长字节比较。`hash` 和 `digest` 分别提供 SHA-256、SHA-512 与 4 路并行 `digest.quad`。`tag` 提供缓存中间态的 HMAC，`derive` 提供 HKDF。
- `cipher` 提供 ChaCha20-Poly1305、AES-128-GCM 和 AES-256-GCM，除兼容 `seal`/`open` 外，在 `aead` 与 `gcm` 模块均提供自由函数 `protect(buffer: &var [u8], input: packet.Input, code: &var [u8]) -> bool`、`recover(buffer: &var [u8], input: packet.Input, code: packet.Tag) -> bool`（经 `packet.Tag { bytes: &[u8] }` 接收动态标签切片）及可复用 `Cipher`（`protect`/`recover` 接收 `packet.Nonce` 与切片标签）。认证失败时与成功路径等量处理并恒定时间清零输出。
- `curve` 提供 X25519 密钥协商和 Ed25519 签名与验签，并校验相应的异常点输入。
- `verify` 提供传输层握手所需的 ECDSA P-256、RSA-PSS 和严格 DER RSA PKCS#1 v1.5 公钥验签。
- `entropy` 是语言内建宿主随机源的唯一封装，向调用方转发填充结果或宿主错误。

## Invariants

- **恒定时间红线**：凡触及私钥、对称密钥、认证标签比较或标量乘法的路径，一律采用位运算掩码与固定迭代步数，严禁出现秘密数据相关的条件分支、提前退出或内存下标查表。
- **单一随机源隔离**：全仓仅允许专设随机源封装模块导入语言内建 `entropy` 宿主能力；其余全部密码模块保持纯内存确定性计算，全仓严禁导入 `fs`、`net`、`process`、`clock`、`env` 或 `host`。
- **纯 `.sx` 结构、词法与反魔法铁律**：全部源码遵守零注释、单字词表、`No Magic` 自证常量、`file <= 300`、`fanout <= 10`、`field <= 6`、`param <= 4`、`block <= 4`、零 `{ ... }` 骨架桩及零 SSA 克隆门禁。
- **外部规格与无锁四元组封印**：`lemmas/enigma/simplex.toml` 严守 `simplex.lemma/v1` 四元组坐标契约，禁止引入 `simplex.lock` 或仓内 `tools/`；标准测试向量与篡改拒绝用例统一由 `[release.specs]` 托管核验。

## Non-goals

- 不收纳 `MD5`、`SHA-1`、`RC4`、`3DES`、`CBC` 裸填充模式或静态有限域密钥交换等历史弱算法。
- 不实现传输层状态机、套接字连接、HTTP 协议栈或证书在线吊销网络查询（归属 `wangluo`）。
- 不实现通用文本编码、归档打包或无状态数据压缩（归属 `wenzi`）。
- 不在没有专门硬件侧信道铅室隔离的前提下承诺跨进程微架构物理电磁侧信道免疫。

## Authorities

- [README.md](README.md) 记录模块入口、数据编码及各路径的时序边界。
- [plumb.toml](plumb.toml) 与 `simplex.toml`：仓库骨架席位声明、封域身份（`ns = "enigma"`）、Wharf 纯 Lemma 发布配置（`https://releases.enigma.perish.uk`）、外部规格源（`https://specs.enigma.perish.uk`）及 `simplex.workspace/v1` 成员清单。
- `lemmas/enigma/simplex.toml`：`perish/enigma` 四元组 Lemma 清单（`simplex.lemma/v1`）。
- 生态规划归于 [Project #19 (`Simplex · Wenzi / Enigma / Wangluo`)](https://github.com/orgs/PerishLab/projects/19)；边界变更、原语扩展与验收统一记录于 `PerishLab/enigma` GitHub Issues 与 pull requests。

## Verification

日常验证通过已安装的 `simplex` 驱动、`ectropy` 与 `plumb` 执行：
```sh
simplex format --check
simplex build --verify
simplex seal lemmas/enigma
ectropy .
plumb doctor .
```
提交与推送前须跑通 `simplex seal lemmas/enigma`、`ectropy .` 及 `plumb guard`。

## Exit

- **退役（Retire）**：若更高阶形式化验证密码底座完整覆盖本封域承诺且全生态完成无损迁移，则按治理程序冻结并退役本封域。
- **拆分（Split）**：若后量子密码套件或复杂零知识证明原语形成独立演进节奏与显著体积边界，则拆分为独立下游或平行封域。
