# 跨版本模组开发

> **本模组及文档（Github Wiki）即可作为教程的实例示范**

## 教程说明

这个教程旨在**简化模组开发入门**时不必要了解的内容，并让你写的模组能够**更好地移植**并**支持多版本/多平台**，而不是一个详细且完整的 _Minecraft_ 模组开发文档大全。
> 即使`平台抽象层`早已用在很多知名模组上，无奈“老师傅”们因种种原因没留下文档以传授该思想，因此在**模组开发教程**中并**不常见**
> - 对于模组开发入门：提供**多版本/多平台模组**开发的一个开发流程/框架，并学习结合本模组（作为**实例参考**）自学开发任何内容（物品/实体/机制/渲染……）的**方法论**
> - 对于有经验的开发者：可以考虑对已有模组项目封装全部/部分平台API（建立平台无关的接口）的方式，以减少移植版本/跨平台的阻力

### 开发方式对比

|开发方式|适用场景|前期投入|版本移植|后续更新|
|:--|:--|:--|:--|:--|
|基于`特定MC版本`开发|只专注于几个热门版本（如1.20.1/1.21.1）、项目已经成熟|只包含必要设计及实现，能**快速发布**第一个版本|代码里充满Forge/NeoForge类导入，移植版本时对任意兼容性变化都需要**修改所有调用**|对N个版本分别维护**N份代码**，需要**记住各版本API**使用方式|
|基于`平台抽象层`开发|现在或未来有移植计划（如1.20.1-最新）、尚未开发或希望如此|需理解`平台抽象层`，并额外封装Forge/NeoForge API（物品/实体注册、事件、网络通信等）|代码只包含平台无关的接口（interface）的导入，移植版本时提供了**做1处适配**即可**避免大幅修改核心代码**的可能性|**1份代码**直接应用于**多个版本**，几乎没有额外修改，只需记住封装的**平台无关接口**|

Forge/NeoForge提供的MDK、现有的模组开发教程大多都局限于**特定MC版本**，而本模组在 _0.4.0_ 创建了`平台抽象层`并**抽离**与Forge/NeoForge无关的**核心部分**，即可**“一劳永逸”**地享受上述`版本移植`及`后续更新`带来的**益处**。
> - 本教程致力于通过介绍自学模组开发的方法论+提供可参考的代码实例（本模组），以减少`前期投入`的学习压力和对实现方式的茫然，**凸显**基于`平台抽象层`开发的**益处**
> - 本模组就可作为一个`平台抽象层`的示范，并附有详细文档说明，作为新手入门时推荐效仿的一个参考

#### 开发策略举例

> 以下观点仅供参考，可用于确定自己模组开发的策略，而不是教条式地无脑建立`平台抽象层`：
- [自定义大逃杀](https://github.com/XColorful/BattleRoyale)（本模组）：支持多版本+多平台，移植前建立`平台抽象层`，后续更新**同时发布所有版本**（目前为10个）
- [JourneyMap](https://teamjm.github.io/journeymap-docs/latest/)：支持多版本+多平台，但新功能**不向后更新（不更新Minecraft旧版本）**，移植时直接修改不兼容部分而没有`平台抽象层`
- [PUBGMC](https://github.com/Toma1O6/PUBGMC)：仅1.12.2（热门版本），作者**明确表示**无移植计划（1.12.2→1.20.1+移植成本较高，且时间久远已**没有兴趣**）
- [TaCZ](https://github.com/MCModderAnchor/TACZ)：仅1.20.1/1.21.1（热门版本），项目已成熟且移植成本较高而受限，需要等后续出现新的 _Minecraft_ 热门版本才**值得移植**

> 本模组为玩法机制类模组，其独特性质（核心小游戏逻辑几乎独立于 _Minecraft_ 和Forge/NeoForge）就决定了**大部分代码与平台无关**，天然适合同时支持多版本/多平台，并能快速跟上 _Minecraft_ 最新版本

### 平台抽象层

> 例如创建一个带有自定义功能的方块实体（_BlockEntity_）的过程为：
> 1. 调用Forge/NeoForge API注册到 _Minecraft_
> 2. （第一版模组）初始功能实现
> 3. 后续模组更新，对功能进行微调或重做等
> 
> 这个过程中只有 _第1步_ 是与平台相关且不超过几十行代码，其余为主要部分且在各版本功能相同，`平台抽象层`则用于在移植时**复用这类通用部分**以避免修改/仅可能保留大部分代码

将模组代码分为`core`、`forge-compat`、`neoforge-compat`三部分，分别对应项目根目录下三个文件夹：
- `core`：模组所有核心逻辑，只使用纯Java及 _Minecraft_ 原版API，不包含任何`net.minecraftforge`或`net.neoforged`等导入
- `forge-compat`：建立的平台无关接口的Forge实现，在Forge环境下编写
- `neoforge-compat`：建立的平台无关接口的NeoForge实现，在NeoForge环境下编写

与Forge/NeoForge MDK不同的是，本模组除了在项目根目录有一个 _build.gradle_，还有 _./core/build.gradle_，_./forge-compat/build.gradle_，_neoforge/build.gradle_
> - 这是标准的Gradle多项目，但实际上我也不知道gradle的用法，只需要参考别的开源模组/求助AI即可
> - 在已有**1个可用示范**（如本模组Github仓库）后，开发新模组时只需要**照搬前一个项目**里的这些文件并**修改相应参数**，而不需要**记住**或者**学会**

> 本教程旨在**简化模组开发入门**时不必要了解的内容，因此教程中会有多处“不必要了解”的提示

# English

> **This Mod and its Documentation (GitHub Wiki) Serve as the Practical Instance for this Tutorial.**

## Tutorial Overview

This tutorial aims to **streamline mod development entry** by excluding unnecessary details, enabling your mod to **port more effectively** and **support multiple versions/platforms**, rather than serving as a detailed and comprehensive _Minecraft_ mod development document.
> Although the `Platform Abstraction Layer (PAL)` is already employed by many well-known mods, the "veteran developers" have unfortunately not left sufficient documentation to pass on this methodology, making it **uncommon** in **mod development tutorials**.
> - For New Developers: Provides a development process/framework for **multi-version/multi-platform mod** creation, and teaches the **methodology** of self-learning any content (items/entities/mechanics/rendering...) using this mod as a **practical reference**.
> - For Experienced Developers: Consider encapsulating all or parts of the platform API (establishing platform-independent interfaces) in existing projects to reduce the friction of version porting and cross-platform shifts.
>     

### Development Strategy Comparison

|Development Method|Use Case|Initial Investment|Version Porting|Subsequent Updates|
|---|---|---|---|---|
|Based on `Specific MC Version`|Focuses only on a few popular versions (e.g., 1.20.1/1.21.1), project is already mature.|Only includes necessary design and implementation, allowing for **rapid release** of the first version.|Code is full of Forge/NeoForge class imports; porting requires **modifying all calls** for any compatibility change.|Maintaining **N copies of code** for N versions; requires **memorizing each version's API** usage.|
|Based on `Platform Abstraction Layer`|Has or plans for future porting (e.g., 1.20.1-latest), not yet developed or aiming for this.|Requires understanding the `PAL` and encapsulating Forge/NeoForge APIs (item/entity registration, events, networking).|Code only contains platform-independent interface imports; offers the possibility of making **one adaptation** to **avoid major core code changes**.|**1 copy of code** applies directly to **multiple versions** with minimal extra changes; only requires memorizing the encapsulated **platform-independent interfaces**.|

The MDKs provided by Forge/NeoForge and existing mod development tutorials are mostly confined to a **specific MC version**. However, this mod established a `Platform Abstraction Layer` in _0.4.0_ and **extracted** the **core logic** independent of Forge/NeoForge, allowing you to **"solve once and for all"** the **benefits** of `Version Porting` and `Subsequent Updates` mentioned above.
> - This tutorial aims to reduce the learning pressure of the `Initial Investment` and the uncertainty of implementation by introducing the self-learning methodology for mod development + providing reference code instances (this mod), thereby **highlighting the benefits** of `PAL`-based development.
> - This mod serves as a demonstration of the `Platform Abstraction Layer`, complete with detailed documentation, and is recommended as a reference for beginners to emulate.

#### Examples of Development Strategies

> The following points are for reference only, to help determine your mod's development strategy, not to blindly establish a `Platform Abstraction Layer`:
- [Custom BattleRoyale](https://github.com/XColorful/BattleRoyale) (This Mod): Supports multiple versions + multiple platforms; established `Platform Abstraction Layer` before porting; subsequent updates **release all versions simultaneously** (currently 10).
- [JourneyMap](https://teamjm.github.io/journeymap-docs/latest/): Supports multiple versions + multiple platforms; but new features are **not backported (do not update older Minecraft versions)**; porting involves direct modification of incompatible parts without a dedicated `Platform Abstraction Layer`.
- [PUBGMC](https://github.com/Toma1O6/PUBGMC): Only 1.12.2 (popular version); the author **explicitly stated** no porting plans (the cost of porting 1.12.2 → 1.20.1+ is high, and they **lost interest** over time).
- [TaCZ](https://github.com/MCModderAnchor/TACZ): Only 1.20.1/1.21.1 (popular versions); the project is mature and porting costs are high and constrained; porting only becomes **worth the investment** when a new popular _Minecraft_ version emerges.

> The nature of this mod, which is a game mechanic type, dictates that its uniqueness (core minigame logic is largely independent of _Minecraft_ and Forge/NeoForge) makes it inherently suitable for supporting multiple versions/platforms simultaneously and quickly keeping up with the latest _Minecraft_ version.

### The Platform Abstraction Layer (PAL)

> For example, the process of creating a block with custom functionality Block Entity (_BlockEntity_) involves:
> 1. Calling the Forge/NeoForge API to register it with _Minecraft_.
> 2. (First Mod Version) Initial functionality implementation.
> 3. Subsequent mod updates, where functionality is tweaked or rewritten.
> 
> In this process, only _Step 1_ is platform-specific and amounts to less than a few dozen lines of code. The rest is the main bulk of the work and remains functionally identical across versions. The `Platform Abstraction Layer` is used to **reuse these common parts** during porting to avoid modification or to preserve most of the code.

The mod code is divided into three parts: `core`, `forge-compat`, and `neoforge-compat`, corresponding to three folders in the project root:
- `core`: All core mod logic, using only pure Java and _Minecraft_ vanilla API, **excluding** any `net.minecraftforge` or `net.neoforged` imports.
- `forge-compat`: The Forge implementation of the established platform-independent interfaces, coded for the Forge environment.
- `neoforge-compat`: The NeoForge implementation of the established platform-independent interfaces, coded for the NeoForge environment.

Unlike the Forge/NeoForge MDKs, this mod has a _build.gradle_ in the project root, as well as _./core/build.gradle_, _./forge-compat/build.gradle_, and _neoforge/build.gradle_:
> - This is a standard Gradle multi-project setup. You don't need to know the full usage of Gradle; simply reference other open-source mods/ask AI.
> - After having **one working example** (like this mod's GitHub repository), developing a new mod only requires **copying these files** from the previous project and **modifying the corresponding parameters**, without needing to **memorize** or **learn** the full system.

> This tutorial aims to **streamline mod development entry** by excluding unnecessary content, hence there will be multiple "unnecessary to understand" prompts throughout the guide.