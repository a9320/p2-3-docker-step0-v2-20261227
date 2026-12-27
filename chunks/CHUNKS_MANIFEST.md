# CHUNKS_MANIFEST · givegpt.rar · base64 分块（4 块）

**目标文件**：`givegpt.rar`，18485 字节，SHA-256 `4a7b1711ba7ee765443dd67ef9cbb039bf6ebf84e3fe424051d26353fbcf38f1`。
**拼法**：按 part01 → part04 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 24648 个字符的 base64 串；`base64.b64decode(...)` 后应为 18485 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `37b37c8b1dd9dff2de5f26f430ec1dec2ad940208c96070e109818622b7b8308` | 6000 | `42db21a4cdff762f07efbbb28c8720cfed678ab0fe96f58706534757af861dea` |
| `part02.txt` | 8000 | `e36ea475d2820e63fff0e9e83c89fa62072f7bc4e5d9c31a4ff5d15b2a4d23ca` | 6000 | `b88eda8ef310659ad7cf410389138e72bb16e751482ad731a67e09641c7688ad` |
| `part03.txt` | 8000 | `285257c746a822af514cdca510935b113575935e57860d3c3428a5cc6c43d187` | 6000 | `909e717c340e90b3fb1d3f525b66209204f68d83fe5d56c35e9378a36ac3b3f4` |
| `part04.txt` | 648 | `c1e9253482f5544ef576e7f4d1e8a9879c00501ce1d2c4b6ed7ce6f2a4f6460a` | 485 | `16ebbb0bba1e88897ed91af0fe48113a16e91d232fae3d53029e9235c4f2561b` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "37b37c8b1dd9dff2de5f26f430ec1dec2ad940208c96070e109818622b7b8308", "decoded_bytes": 6000, "decoded_sha256": "42db21a4cdff762f07efbbb28c8720cfed678ab0fe96f58706534757af861dea"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "e36ea475d2820e63fff0e9e83c89fa62072f7bc4e5d9c31a4ff5d15b2a4d23ca", "decoded_bytes": 6000, "decoded_sha256": "b88eda8ef310659ad7cf410389138e72bb16e751482ad731a67e09641c7688ad"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "285257c746a822af514cdca510935b113575935e57860d3c3428a5cc6c43d187", "decoded_bytes": 6000, "decoded_sha256": "909e717c340e90b3fb1d3f525b66209204f68d83fe5d56c35e9378a36ac3b3f4"}, {"part": "part04.txt", "chars": 648, "text_sha256": "c1e9253482f5544ef576e7f4d1e8a9879c00501ce1d2c4b6ed7ce6f2a4f6460a", "decoded_bytes": 485, "decoded_sha256": "16ebbb0bba1e88897ed91af0fe48113a16e91d232fae3d53029e9235c4f2561b"}]
```

