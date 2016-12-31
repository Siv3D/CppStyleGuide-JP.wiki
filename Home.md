# Siv3D C++ Style Guide

## 命名規則

### 変数

✅ 変数名は小文字から始まる mixed-case

```cpp
int32 score = 0;

double currentSpeed = 1.0;

bool isPlaying = false;
```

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

### 列挙子

✅ 列挙子は大文字から始まる mixed-case

```cpp
enum class SpecialFolder
{
	Desktop,

	Documents,

	LocalAppData,
}
```

📌 列挙子の名前が `if` を含む場合、例外的に `if` の前後をアンダースコアで区切る

```cpp
enum class CopyOption
{
	Fail_if_Exists,

	Overwrite_if_Exists,
	
	Rename_if_Exists,
};
```

---------------------------------------

### 関数
✅ 非メンバ関数は大文字から始まる mixed-case

```cpp
void Sleep();

void SetTitle();

WindowState GetWindowState();
```

✅ メンバ関数は小文字から始まる mixed-case

```cpp
void Image::resize(int32 width, int32 height);

void Sound::setVolume(double volume);

Vec2 Vec2::movedBy(double x, double y);
```

📌 標準ライブラリのラッパークラスのメンバ関数などでは、単語をアンダースコアで区切る場合がある
```cpp
bool String::starts_with(wchar ch);

size_t Array::count_if(Fty f);

void Grid::remove_rows();
```

---------------------------------------

### 名前空間

✅ `s3d` 以外の名前空間は大文字からから始まる mixed-case

```cpp
namespace s3d
{
	namespace System
	{

	}

	namespace Window
	{

	}

	namespace Time
	{

	}
}
```

✅📃 `s3d` 名前空間内にある内部実装のための機能に関しては `detail` 名前空間に入れる

```cpp
namespace s3d
{
	namespace detail
	{
	
	}
	
	namespace System
	{
		namespace detail
		{

		}	
	}
}
```

---------------------------------------

### クラス・構造体

✅ クラスと構造体の名前は大文字から始まる mixed-case

```cpp
struct Date;

struct Circle;

class TextReader;
```

---------------------------------------

### メンバ変数

✅ private メンバ変数は `m_` プレフィックスをつける

```cpp
class Stopwatch
{
private:

	bool m_isStarted = false;
};

class Image
{
private:

	Array<Color> m_data;
};
```

---------------------------------------

### ループ変数

✅ 一般的なループでは `i`, `k`, `m` を使う

- ⚠️ `j` は `i` と誤読しやすいので避ける
```cpp
for (int32 i = 0; i < 10; ++i)
{
	for (int32 k = 0; k < 5; ++k)
	{

	}
}
```

✅ 座標に関するループでは `x`, `y`, `z` を使う

```cpp
for (int32 y = 0; y < height; ++y)
{
	for (int32 x = 0; x < width; ++x)
	{
		gird[y][x] = 0;
	}
}
```

✅ イテレータは `it` を使う

```cpp
for (auto it = v.begin(); it != v.end(); ++it)
{

}
```

---------------------------------------

### ソース・ヘッダファイル

✅ C++ ソースとヘッダファイルの名前は大文字から始まる mixed-case で、拡張子は .cpp と .hpp を使う

✅ 1 つのヘッダのみからインクルードされ、インラインメンバ関数の実装のみを記述したヘッダの拡張子は .inl を使う

---------------------------------------

### その他

✅ 略語やアクロニムは大文字を使う

- 📌 例外: 単語が変数名の先頭にくる場合は全て小文字にする

```cpp
class HTTPClient;

namespace MIDI;

unit8 midiMessage;
```

⚠️ 省略した名前はなるべく使わない

- 📌 例外: `pos` (position), `num` (number), `min` (minimum), `max` (maximum) は省略してよい

```cpp
// ❌ Vec2 dir;
Vec2 diretion;

// ❌ Color col;
Color color;

// ❌ double len;
double length;
```

---------------------------------------

## コーディングスタイル

### インデント

✅ インデントはハードタブを用いる

---------------------------------------

### 波括弧

✅ `if` / `for` / `while` / `switch` では波括弧を省略しない

```cpp
if (n > 20)
{
	n = 20;
}
```

✅ `if` / `for` / `while` / `switch` と関数定義での波括弧はオールマンスタイルを用いる

```cpp
int32 Max(const int32 a, const int32 b)
{
	if (a > b)
	{
		return a;
	}
	else
	{
		return b;
	}
}
```

✅ `if` / `for` / `while` / `switch` に続く `(` の直前には半角スペースを入れる

```cpp
while (System::Update())
{

}
```

---------------------------------------