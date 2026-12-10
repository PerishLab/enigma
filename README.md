# Enigma

`perish/enigma` 是 Simplex 的现代密码原语和公钥验签 Lemma。密码计算使用纯 `.sx`，操作系统随机字节经 `enigma.entropy` 获取。

## 模块与时序边界

| 模块 | 能力 | 时序边界 |
| --- | --- | --- |
| `mask` | 字节掩码、选择与比较 | `mask.equal` 扫描等长输入的全部字节，长度可公开 |
| `hash`、`digest` | SHA-256、SHA-512 | 消息长度决定处理块数 |
| `tag`、`derive` | HMAC 和 HKDF，使用 SHA-256 或 SHA-512 | 密钥、摘要及标签字节使用固定流程，工作量随公开长度变化 |
| `cipher` | ChaCha20-Poly1305、AES-128-GCM、AES-256-GCM | 密钥与标签比较路径使用固定流程，认证失败时清零输出 |
| `curve` | X25519 密钥协商及 Ed25519 签名、验签 | 秘密标量运算使用固定步数和掩码，公开输入校验可提前拒绝 |
| `verify` | ECDSA P-256、RSA-PSS、RSA PKCS#1 v1.5 公钥验签 | 公开输入校验可提前拒绝，P-256 标量乘法使用固定步数和掩码 |
| `entropy` | 宿主 CSPRNG 字节填充 | 时序由操作系统决定 |

## 调用

- `import enigma.hash` 后调用 `hash.digest(&message)` 获取 32 字节 SHA-256 摘要。SHA-512 使用 `enigma.digest` 的 `digest.digest`。
- `enigma.tag.short` 和 `enigma.tag.long` 分别计算 HMAC-SHA-256 和 HMAC-SHA-512。HKDF 对应 `enigma.derive.Small` 和 `enigma.derive.Large` 的 `extract` 与 `expand`。
- `enigma.cipher.aead` 和 `enigma.cipher.gcm` 提供 `seal` 与 `open`。通过 `enigma.cipher.packet.Input` 传入密钥、nonce 和附加认证数据，只有 `open` 返回 `true` 时才使用明文。
- `enigma.curve.exchange.agree` 计算 X25519 共享值。`enigma.curve.edwards` 提供 `public`、`sign` 和 `verify`。
- `enigma.verify.signature.verify(public, message, signature)` 接收 65 字节 SEC1 非压缩公钥及 64 字节大端 `r || s`，内部计算 SHA-256。证书调用方负责解析和验证签名的 DER 编码，并将两个整数分别补足至 32 字节。
- `enigma.verify.modulus.Key` 接收无前导零的大端模数和指数，模数须为 2048 至 4096 位，签名须与模数等长。`enigma.verify.padding.short(message, signature, key)` 和 `.long` 分别以 SHA-256 和 SHA-512 检查完整 PKCS#1 v1.5 编码。`enigma.verify.salt.short` 和 `.long` 使用相同参数顺序及对应的 MGF1，盐长度分别为 32 和 64 字节。
- `enigma.entropy.fill(&var buffer)` 返回宿主状态。调用方仅在填充成功后使用随机字节，并处理 `Result.err(fault)`。

证书路径构建、信任锚与证书策略由调用方处理。外部测试向量位于 [Enigma 规格源](https://specs.enigma.perish.uk)。
