# Siv3D C++ Style Guide

## 命名規則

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

### 定数

✅ ユーザ API における定数は大文字から始まる mixed-case
```cpp
constexpr double Pi = 3.14159265358979323846;

constexpr double QuarterPi = Pi / 4.0;
```
✅📃  内部実装における定数の命名規則は変数と同じ
```cpp
constexpr int32 k = 20;

constexpr size_t maxSize = 1024;
```

---------------------------------------