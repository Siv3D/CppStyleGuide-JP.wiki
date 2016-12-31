## Siv3D C++ スタイルガイド

## 命名規約

### 変数
✅ 変数名は小文字から始まる mixed-case
```cpp
int32 score = 0;

double currentSpeed = 1.0;

bool isPlaying = false;
```
⚠️ 省略した名前はなるべく使わない
- `dir` → `direction` or `directory`
- `col` → `color`
- `len` → `length`
- 📌 例外: `pos` (position), `num` (number), `min` (minimum), `max` (maximum) は省略してよい

---------------------------------------