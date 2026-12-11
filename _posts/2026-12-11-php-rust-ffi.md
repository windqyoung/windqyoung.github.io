---
title:  "PHP FFI 调用 Rust 动态库：从 Hello World 到多类型传参"
---

# PHP FFI 调用 Rust 动态库：从 Hello World 到多类型传参

## Cargo.toml

```toml
[package]
name = "php-ffi"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]
```

## src/lib.rs

```rust
use std::ffi::{c_char, c_void, CStr, CString, NulError};
use std::str::Utf8Error;

static HELLO_WORLD: &CStr = c"Hello, world!";

#[repr(C)]
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Point {
    pub x: i32,
    pub y: i32,
}

// 纯 Rust 函数：不暴露给 C，只处理 Rust 类型。
fn rust_hello_world() -> &'static CStr {
    HELLO_WORLD
}

fn rust_add_i32(a: i32, b: i32) -> i32 {
    a.wrapping_add(b)
}

fn rust_add_i64(a: i64, b: i64) -> i64 {
    a.wrapping_add(b)
}

fn rust_add_f64(a: f64, b: f64) -> f64 {
    a + b
}

fn rust_string_length(s: &CStr) -> usize {
    s.to_bytes().len()
}

fn rust_duplicate_string(s: &CStr) -> CString {
    s.to_owned()
}

fn rust_cstring_to_string(s: &CStr) -> Result<String, Utf8Error> {
    s.to_str().map(str::to_owned)
}

fn rust_string_to_cstring(s: &str) -> Result<CString, NulError> {
    CString::new(s)
}

fn rust_free_string(value: CString) {
    drop(value);
}

fn rust_point_add(a: Point, b: Point) -> Point {
    Point {
        x: a.x.wrapping_add(b.x),
        y: a.y.wrapping_add(b.y),
    }
}

fn rust_point_sum(p: Point) -> i32 {
    p.x.wrapping_add(p.y)
}

fn rust_add_out(a: i32, b: i32, out: &mut i32) {
    *out = a.wrapping_add(b);
}

fn rust_sum_array(values: &[i32]) -> i64 {
    values.iter().map(|&value| i64::from(value)).sum()
}

// extern "C" 边界：只做指针/引用转换，然后调用上面的 Rust 函数。
#[no_mangle]
pub extern "C" fn hello_world() -> *const c_char {
    rust_hello_world().as_ptr()
}

#[no_mangle]
pub extern "C" fn add_i32(a: i32, b: i32) -> i32 {
    rust_add_i32(a, b)
}

#[no_mangle]
pub extern "C" fn add_i64(a: i64, b: i64) -> i64 {
    rust_add_i64(a, b)
}

#[no_mangle]
pub extern "C" fn add_f64(a: f64, b: f64) -> f64 {
    rust_add_f64(a, b)
}

#[no_mangle]
pub extern "C" fn string_length(s: *const c_char) -> usize {
    if s.is_null() {
        return 0;
    }
    rust_string_length(unsafe { CStr::from_ptr(s) })
}

#[no_mangle]
pub extern "C" fn duplicate_string(s: *const c_char) -> *mut c_void {
    if s.is_null() {
        return std::ptr::null_mut();
    }
    rust_duplicate_string(unsafe { CStr::from_ptr(s) })
        .into_raw()
        .cast()
}

#[no_mangle]
pub extern "C" fn free_string(ptr: *mut c_void) {
    if !ptr.is_null() {
        rust_free_string(unsafe { CString::from_raw(ptr.cast::<c_char>()) });
    }
}

#[no_mangle]
pub extern "C" fn cstring_string_roundtrip(s: *const c_char) -> *mut c_void {
    if s.is_null() {
        return std::ptr::null_mut();
    }

    let text = match rust_cstring_to_string(unsafe { CStr::from_ptr(s) }) {
        Ok(text) => text,
        Err(_) => return std::ptr::null_mut(),
    };

    let converted = format!("CString -> String -> CString: {}", text);
    match rust_string_to_cstring(&converted) {
        Ok(value) => value.into_raw().cast(),
        Err(_) => std::ptr::null_mut(),
    }
}

#[no_mangle]
pub extern "C" fn point_add(a: Point, b: Point) -> Point {
    rust_point_add(a, b)
}

#[no_mangle]
pub extern "C" fn point_sum(p: Point) -> i32 {
    rust_point_sum(p)
}

#[no_mangle]
pub extern "C" fn add_out(a: i32, b: i32, out: *mut i32) {
    if !out.is_null() {
        rust_add_out(a, b, unsafe { &mut *out });
    }
}

#[no_mangle]
pub extern "C" fn sum_array(values: *const i32, len: u32) -> i64 {
    if values.is_null() || len == 0 {
        return 0;
    }
    rust_sum_array(unsafe { std::slice::from_raw_parts(values, len as usize) })
}
```

## hello.php

```php
<?php

declare(strict_types=1);

if (!class_exists(FFI::class)) {
    fwrite(STDERR, "PHP FFI 扩展未启用，请加载 ffi 扩展并设置 ffi.enable=1\n");
    exit(1);
}

$library = getenv('PHP_FFI_LIB') ?: match (PHP_OS_FAMILY) {
    'Windows' => __DIR__ . '/target/release/php_ffi.dll',
    'Darwin' => __DIR__ . '/target/release/libphp_ffi.dylib',
    default => __DIR__ . '/target/release/libphp_ffi.so',
};

if (!is_file($library)) {
    fwrite(STDERR, "未找到动态库：$library\n请先执行 cargo build --release\n");
    exit(1);
}

$cdef = <<<'C'
typedef struct {
    int x;
    int y;
} Point;

const char *hello_world(void);
int add_i32(int a, int b);
long long add_i64(long long a, long long b);
double add_f64(double a, double b);
size_t string_length(const char *s);
void *duplicate_string(const char *s);
void free_string(void *ptr);
void *cstring_string_roundtrip(const char *s);
Point point_add(Point a, Point b);
int point_sum(Point p);
void add_out(int a, int b, int *out);
long long sum_array(const int *values, unsigned int len);
C;

$ffi = FFI::cdef($cdef, $library);

$rs = $ffi->hello_world();

var_dump($rs);

var_dump([
    'add_i32(20, 22)' => $ffi->add_i32(20, 22),
    'add_i64(4611686018427387904, 1)' => $ffi->add_i64(4611686018427387904, 1),
    'add_f64(1.5, 2.25)' => $ffi->add_f64(1.5, 2.25),
    "string_length('hello')" => $ffi->string_length('hello'),
]);

$dup = $ffi->duplicate_string('from PHP');
var_dump([
    "duplicate_string('from PHP')" => FFI::string($ffi->cast('char *', $dup)),
]);
$ffi->free_string($dup);

$roundtrip = $ffi->cstring_string_roundtrip('hello cstring');
var_dump([
    "cstring_string_roundtrip('hello cstring')" => FFI::string($ffi->cast('char *', $roundtrip)),
]);
$ffi->free_string($roundtrip);

$p1 = $ffi->new('Point');
$p1->x = 3;
$p1->y = 4;
$p2 = $ffi->new('Point');
$p2->x = 10;
$p2->y = 20;
$sum = $ffi->point_add($p1, $p2);

var_dump([
    'point_add((3,4), (10,20))' => $sum,
    'point_sum(3,4)' => $ffi->point_sum($p1),
]);

$out = $ffi->new('int');
$ffi->add_out(7, 8, FFI::addr($out));

var_dump([
    'add_out(7, 8, &out)' => $out->cdata,
]);

$values = $ffi->new('int[5]');
for ($i = 0; $i < 5; $i++) {
    $values[$i] = $i + 1;
}

var_dump([
    'sum_array([1,2,3,4,5], 5)' => $ffi->sum_array(FFI::addr($values[0]), 5),
]);
```

## 执行命令

```bash
cargo build --release
php -l hello.php
php hello.php
```

## PHP 执行结果

```text
No syntax errors detected in hello.php
D:\projects\rust-projects\php-ffi/hello.php:45:
string(13) "Hello, world!"
D:\projects\rust-projects\php-ffi/hello.php:47:
array(4) {
  'add_i32(20, 22)' =>
  int(42)
  'add_i64(4611686018427387904, 1)' =>
  int(4611686018427387905)
  'add_f64(1.5, 2.25)' =>
  double(3.75)
  'string_length(\'hello\')' =>
  int(5)
}
D:\projects\rust-projects\php-ffi/hello.php:55:
array(1) {
  'duplicate_string(\'from PHP\')' =>
  string(8) "from PHP"
}
D:\projects\rust-projects\php-ffi/hello.php:61:
array(1) {
  'cstring_string_roundtrip(\'hello cstring\')' =>
  string(43) "CString -> String -> CString: hello cstring"
}
D:\projects\rust-projects\php-ffi/hello.php:74:
array(2) {
  'point_add((3,4), (10,20))' =>
  class FFI\CData#6 (2) {
    public $x =>
    int(13)
    public $y =>
    int(24)
  }
  'point_sum(3,4)' =>
  int(7)
}
D:\projects\rust-projects\php-ffi/hello.php:82:
array(1) {
  'add_out(7, 8, &out)' =>
  int(15)
}
D:\projects\rust-projects\php-ffi/hello.php:91:
array(1) {
  'sum_array([1,2,3,4,5], 5)' =>
  int(15)
}
```
