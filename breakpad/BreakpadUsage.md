# Breakpad Usage

## Step 1 Fetch
```
git clone https://github.com/google/breakpad.git
```

## Step 2 Compile
```
cd breakpad
./configure && make
```

## Step 3 Custom
```
open ./src/client/ios/Breakpad.xcodeproj
```
注意最新版本使用
```
CLANG_CXX_LANGUAGE_STANDARD = "c++17";
```
否则会报错。
```
No template named 'optional' in namespace 'std'.
```

## Step 4 Tools
```
open ./src/client/mac/Breakpad.xcodeproj
```
