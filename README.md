# Godot Engine - Specialize for MCUE

## 简介
[**MCUE**](https://https://github.com/EarthDLL/MCUE) 是一个由 **EarthDLL** 基于 [Godot](https://godotengine.org) 引擎开发的MineC游戏
而 **godot For MCUE** 则是专门为 MCUE 定制化的 Godot 引擎

## 说明
1. **godotForMCUE** 基于 [**Godot 4.7.1-stable**](https://github.com/godotengine/godot/commit/a13da4feb8d8aefc283c3763d33a2f170a18d541) 版本构建，始终保持该版本不变
2. 该项目在构建时会抛弃旧版本API，因此所有代码均使用4.7的API，有必要时请查看godot-cpp内的api文件
<u>**(godot官方提供的godot-cpp为了兼容性默认使用4.5的API，因此外部资料可能有误)**</u>

## 开始构建我的 godotForMCUE
> 温馨提示：除非您需要修改该项目，否则强烈建议您使用Release页面发布的构建！
### 标题
1. Fork该项目，**并在Action栏启用Github Action**
2. 修改你的项目
3. 将修改提交到Github，等待Action自动构建你的编辑器和模板
### 构建产物
- Windows
  - 编辑器(Editor) - X86_64
  - 模板(Template)(debug & release) - X86_64 , X86_32
- Android
  - 编辑器(Editor) - arm64
  - 模板(Template)(debug & release) - X86_64 , arm64
- Linux
  - 编辑器(Editor) - X86_64
  - 模板(Template)(debug & release) - X86_64 , arm64

**提示：产物名末尾-d为debug模板，-r为release模板**
**<u>\*其余产物非MCUE的目标平台</u>**

## 使用 godotForMCUE
> MCUE的代码库会直接使用最新的GodotForMCUE发布版本，若您直接使用该版本，可直接跳到第三步
### 一.生成API文件
在您的godotForMCUE编辑器所在路径，使用终端执行：
```
godot --dump-extension-api --dump-gdextension-interface-json
```
若没有问题，目录应该会生成 **extension_api.json** 和 **gdextension_interface.json**文件
### 二、覆盖
重命名 **extension_api.json**
```
extension_api.json -> extension_api-4-7.json
```
将这两个文件移动到您的 MCUE 项目目录内并**直接覆盖原文件**
路径为: MCUE/godot-cpp/gdextension/
### 三、编译您的MCUE项目
详见MCUE
### 四、使用godotForMCUE编辑器
使用godotForMCUE编辑器打开您的MCUE项目
若弹出以下警告则配置完毕
```
[src\Level\Chunk\ChunkManager.cpp]Line43:Dimension Should not be construct directly!
```

