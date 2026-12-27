# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，15381 字节，SHA-256 `971575e18532e88abcbc50447a3c670253532003416b1d72181dbb82cec02a9d`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 20508 个字符的 base64 串；`base64.b64decode(...)` 后应为 15381 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `ce6a7424edce9539672ea3726c8c711719ce26f87c3809d0aea191ac9c03088c` | 6000 | `b502a4ee114776ae42943f6202292a6758dd7da181e6ecbaf0466dcfc6176bc8` |
| `part02.txt` | 8000 | `1a8ceffcc8167b676842cfb37e084fbffb8994e726fa654fdd772e1b6bfd07f4` | 6000 | `9e4a51d13fb7a5c8d741f64ce0f0c7221407de84368e102a20ab461da1bf04b0` |
| `part03.txt` | 4508 | `f34a440a9d6c4c3838ea932a456235c665f575f0d5ec39ea69fc6380576b97d7` | 3381 | `c17c60f93394d912ebe8907e3633f1da0fd96f368d49fdc89d4aa833f8133a87` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "ce6a7424edce9539672ea3726c8c711719ce26f87c3809d0aea191ac9c03088c", "decoded_bytes": 6000, "decoded_sha256": "b502a4ee114776ae42943f6202292a6758dd7da181e6ecbaf0466dcfc6176bc8"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "1a8ceffcc8167b676842cfb37e084fbffb8994e726fa654fdd772e1b6bfd07f4", "decoded_bytes": 6000, "decoded_sha256": "9e4a51d13fb7a5c8d741f64ce0f0c7221407de84368e102a20ab461da1bf04b0"}, {"part": "part03.txt", "chars": 4508, "text_sha256": "f34a440a9d6c4c3838ea932a456235c665f575f0d5ec39ea69fc6380576b97d7", "decoded_bytes": 3381, "decoded_sha256": "c17c60f93394d912ebe8907e3633f1da0fd96f368d49fdc89d4aa833f8133a87"}]
```

