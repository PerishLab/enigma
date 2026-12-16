# Enigma

`perish/enigma` 是 Simplex 的现代密码原语和公钥验签 Lemma。从 v0.2.0 起使用 Simplex v0.3.0。密码计算使用纯 `.sx`，操作系统随机字节经 `enigma.entropy` 获取。

## 模块与时序边界

| 模块 | 能力 | 时序边界 |
| --- | --- | --- |
| `mask` | 字节掩码、选择与比较 | `mask.equal` 扫描等长输入的全部字节，长度可公开 |
| `hash`、`digest` | SHA-256、SHA-512 及 4 路并行 `digest.quad` | 消息长度决定处理块数 |
| `tag`、`derive` | HMAC 和 HKDF，使用 SHA-256 或 SHA-512 | 密钥、摘要及标签字节使用固定流程，工作量随公开长度变化 |
| `cipher` | ChaCha20-Poly1305、AES-128-GCM、AES-256-GCM | 密钥与标签比较路径使用固定流程，认证失败时清零输出 |
| `curve` | X25519 密钥协商及 Ed25519 签名、验签（5×51 位域算术、预计算基点表与双标量 `wNAF`） | 秘密标量路径（`exchange.{scalar,public,agree}`、`edwards.{public,sign,Key}`）采用固定步数、无分支位掩码选择与全表扫描；公开验签 `edwards.verify` 采用公开输入快通道 |
| `verify` | ECDSA P-256（4×64 位无乘法约减 Montgomery 域与双标量 `wNAF`）、RSA-PSS、RSA PKCS#1 v1.5 公钥验签（64 位 limb SOS 平方与 `e=65537` 17 步链） | 全部输入均为公开数据，采用公开输入快通道并提前拒绝非法编码或曲线外点 |
| `entropy` | 宿主 CSPRNG 字节填充 | 时序由操作系统决定 |

## 定宽字节尺寸

| 模块 | 公开常量 |
| --- | --- |
| `enigma.verify.signature` | P-256 的 `coordinate` 和 `scalar` 各 32 字节，`key` 为 65 字节，`signature` 为 64 字节 |
| `enigma.curve.exchange` | `size` 为 32 字节，适用于 X25519 标量、公钥坐标及共享值 |
| `enigma.curve.edwards` | `seed`、`key` 和签名标量 `response` 各 32 字节，`signature` 为 64 字节 |
| `enigma.hash`、`enigma.digest` | `size` 为摘要宽度，`block` 为 SHA-256 或 SHA-512 的分组宽度 |
| `enigma.cipher.aes` | `width` 为 16 字节分组，`short` 和 `long` 分别为 16 和 32 字节密钥 |
| `enigma.cipher.chacha` | `width` 为 64 字节分组，`secret` 为 32 字节密钥，`nonce` 为 12 字节 |
| `enigma.cipher.gcm`、`enigma.cipher.poly` | GCM 的 `nonce` 为 12 字节，GCM 的 `tag` 和 Poly1305 的 `width` 都为 16 字节标签 |

## 调用

- `import enigma.hash` 后调用 `hash.digest(&message)` 获取 32 字节 SHA-256 摘要。SHA-512 使用 `enigma.digest` 的 `digest.digest`，四路并行批量摘要使用 `digest.quad(digest.Batch { ... })`。
- `enigma.tag.short` 和 `enigma.tag.long` 分别计算 HMAC-SHA-256 和 HMAC-SHA-512，`tag.Short`、`tag.Long` 缓存内外垫中间态供复用。HKDF 对应 `enigma.derive.Small` 和 `enigma.derive.Large` 的 `extract` 与 `expand`。
- `enigma.cipher.aead` 和 `enigma.cipher.gcm` 除 `seal` 与 `open` 外，还提供就地免堆分配的自由函数 `protect(buffer: &var [u8], input: packet.Input, code: &var [u8]) -> bool` 与 `recover(buffer: &var [u8], input: packet.Input, code: packet.Tag) -> bool`（`packet.Tag { bytes: &[u8] }` 接收任意动态长度标签切片并恒定时间校验 16 字节标签），以及可复用会话类型 `Cipher`（`Cipher.start(raw: &[u8]) -> Cipher`、`ready(&self) -> bool`、`protect(&self, frame: packet.Nonce, buffer: &var [u8], code: &var [u8]) -> bool`、`recover(&self, frame: packet.Nonce, buffer: &var [u8], code: &[u8]) -> bool`）。只有 `open` 或 `recover` 返回 `true` 时才使用明文，认证失败时与成功路径执行等量解密后恒定时间清零输出缓冲区。
- `enigma.curve.exchange.agree`、`exchange.public` 与 `exchange.scalar` 提供 X25519 密钥协商与公钥派生。`enigma.curve.edwards` 除兼容 `public`、`sign` 与 `verify` 外，提供可复用密钥类型 `Key`（`Key.from(secret: &[u8; 32]) -> Key`、`public(&self, output: &var [u8; 32])`、`sign(&self, message: &[u8], output: &var [u8; 64])`）以复用派生公钥。
- `enigma.verify.signature.verify(public, message, signature)` 接收 65 字节 SEC1 非压缩公钥及 64 字节大端 `r || s`，内部计算 SHA-256。证书调用方负责解析和验证签名的 DER 编码，并将两个整数分别补足至 32 字节。
- `enigma.verify.modulus.Key` 接收无前导零的大端模数和指数，模数须为 2048 至 4096 位，签名须与模数等长；`enigma.verify.modulus.Prepared`（`Prepared.from(key: Key) -> Prepared`、`ready(&self) -> bool`、`recover(&self, signature: &[u8], output: &var [u8; 512]) -> usize`）可缓存预计算的 Montgomery 参数以加速重复验签。`enigma.verify.padding.short(message, signature, key)` / `.long` 与 `padding.narrow(padding.Input { message, signature }, &prepared)` / `.wide` 分别以 SHA-256 和 SHA-512 检查完整 PKCS#1 v1.5 编码；`enigma.verify.salt.short` / `.long` 与 `salt.narrow(salt.Input { message, signature }, &prepared)` / `.wide` 对应 RSA-PSS（盐长度 32 和 64 字节）。
- `enigma.entropy.fill(&var buffer)` 返回宿主状态。调用方仅在填充成功后使用随机字节，并处理 `Result.err(fault)`。

证书路径构建、信任锚与证书策略由调用方处理。外部测试向量位于 [Enigma 规格源](https://specs.enigma.perish.uk)。
