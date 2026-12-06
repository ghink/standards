# 极科宇视通用代码规范

各仓库遵循第 0 章的通用约定，并按使用的语言和交付的产物执行相应章节。各类项目的合并检查见第 6.2 节。

Vue 项目同时适用第 4、5 章。

使用关系型数据库的后端同时适用第 6.3 节。

## 目录

0. [Git 仓库与语言规范](#0-git-仓库与语言规范)
1. [Go 后端规范](#1-go-后端规范)
2. [Rust 后端规范](#2-rust-后端规范)
3. [Rust 嵌入式规范](#3-rust-嵌入式规范)
4. [TypeScript 前端规范](#4-typescript-前端规范)
5. [Vue 前端规范](#5-vue-前端规范)
6. [附则](#6-附则)

## 0. Git 仓库与语言规范

### 0.1 代码注释规范

- 同一项目统一使用中文或英文注释，具体语言由项目约定。英文拼写遵循第 0.2 节。
- 对外公开的接口、类型、函数、常量等必须有文档注释。对函数，说明调用者能观察到的行为，包括适用的输入约束、返回值、失败条件和副作用。
- 私有函数在命名、类型和代码无法充分表达意图时补充注释。复杂逻辑就地说明维护者需要知道的不变量、执行顺序或实现原因。
- 长函数优先按职责拆分。仍需保留在同一函数中的处理步骤用空行分段，必要时添加段落注释。跨模块的设计取舍写入架构决策记录ADR或独立文档。
- 普通单行注释末尾不加中英文句号。文档注释遵循相应语言的文档格式，工具指令保留规定的语法。
- 修改代码时同步更新相关注释，过期注释视为缺陷。`TODO` 和 `FIXME` 使用项目统一格式，建议关联 issue 编号，避免使用人名。

### 0.2 英语规范

- 团队撰写的英文和新定义的英文标识符统一使用英式拼写，适用于注释、错误消息、日志、文档、测试名称和提交说明。
- 常用拼写包括 `behaviour`、`colour`、`initialise`、`organisation`、`prioritise`、`analyse`、`centre`、`defence`、`cancelled`、`travelled` 和 `catalogue`。`licence` 是名词，`license` 是动词。
- 标准库、第三方 API、协议字段和外部数据格式沿用原拼写。已发布的自有 API 按项目的兼容承诺处理拼写变更。
- 拼写检查使用 `en-GB` 词典（仅针对代码，不针对产物内容）。项目术语表记录领域词、缩写、外部标识符及约定的错误消息措辞。

### 0.3 署名与提交

- 仓库内容和提交说明均不得添加模型署名。源文件、README、文档、测试数据、配置和示例均适用。
- 生成工具关闭自动添加作者、邮箱、生成器署名和 `Co-authored-by` 的功能。保留仓库版权文件、贡献者手动添加的署名，以及工具识别生成文件所需的标记。
- 自动化工具执行 Git 提交、推送、打标签或创建 PR，须取得对相应操作的明确授权。

### 0.4 示例规范

- 临时实验或一次性演示默认放在仓库外的独立目录。供用户参考的公开 API 示例随实现入库、随版本维护，并由 CI 编译或运行。
- 示例应能独立运行，使用公开接口，避免给正式发布的代码引入仅供演示的依赖。确需访问内部接口的示例，由项目明确用途和存放路径。
- 示例的注释、英文拼写和署名遵循本章约定。

## 1. Go 后端规范

### 1.1 错误处理规范

- 对调用方需要稳定判别的失败，由所属领域包定义哨兵错误或具体错误类型。哨兵按领域或操作命名为 `ErrXxx`，在包级创建一次，例如 `var ErrNotFound = errors.New("device not found")`。各失败路径返回或包装同一个哨兵。
- 调用方用 `errors.Is` 判断哨兵，用 `errors.As` 提取具体错误类型。例如，`errors.Is(err, context.Canceled)` 中的 `Canceled` 沿用 Go 标准库的拼写。错误消息供人阅读，程序分支不得依赖字符串匹配。
- 需要按字段携带资源 ID 等上下文时，使用项目约定的 `WithResourceID`、`WithContext` 等方法。每次调用返回新的包装值，避免把请求数据写入共享哨兵。包装类型实现 `Unwrap`，保留约定可供调用方判断的错误链。
- 当底层错误属于公开契约时，允许用 `fmt.Errorf("read config: %w", err)` 补充操作信息。属于实现细节的错误在领域边界映射为承诺给调用方的错误，避免把数据库驱动等内部依赖变成公开 API 的一部分。例如，设备仓储将单条查询返回的 `sql.ErrNoRows` 映射为 `ErrNotFound`，将创建设备时因设备编号重复而触发的唯一约束错误映射为 `ErrConflict`。服务层用 `errors.Is` 判断相应的领域错误。[Go 错误包装指南](https://go.dev/blog/go1.13-errors)
- 测试覆盖直接返回和包装后的判别行为。对公开哨兵验证 `errors.Is`，对公开错误类型验证 `errors.As`。包装器携带请求上下文时，应验证两次包装得到的上下文互不影响。
- 错误消息应稳定、简短。英文消息建议使用小写开头，保持单行，末尾不加标点，也不附带堆栈。错误消息及对外上下文不得泄露敏感信息。
- 同一错误只在最终处理点记录一次日志。HTTP、gRPC 或 CLI 入口负责把领域错误映射为对应的状态码或退出码。
- 业务失败通过 `error` 返回。`panic` 仅用于不可恢复的编程错误。

### 1.2 Go 提交与版本兼容

- 提交说明根据本次改动相对父提交的差异编写。项目的兼容承诺以已发布版本为基线，提交说明不得对任意两个提交作兼容保证。
- 涉及兼容性变更时，说明对公开 API、错误哨兵或类型、配置项、CLI 参数及序列化格式的影响。破坏性变更须显著标注，并按语义化版本处理。
- 发布说明基于同一模块上一个发布 tag 到待发布提交的差异生成。尚无 tag 时写明比较基线。发布前检查公开 API 兼容性，可使用 API diff 工具。
- 弃用的公开标识符先在文档注释中用 `Deprecated:` 标记并说明替代方式，再按项目的版本策略移除。
- 推荐跟进 Go 稳定版本。最低支持版本和用于日常构建的工具链版本按项目约定维护。

### 1.3 Go 工具库

- 推荐复用极科宇视的 Go 开源工具库 `go.gh.ink`。其中已有实现能够满足需求时，优先复用。

### 1.4 Go 可执行示例

- 可在 `_test.go` 文件中编写 `ExampleXxx` 示例函数。需要校验输出时添加 `// Output:`，由 `go test` 执行并核对结果。[Go 可执行示例](https://go.dev/blog/examples)
- 演示需要独立管理依赖时，可使用单独的 `go.mod`。也可提供脚本作为运行入口。

### 1.5 请求上下文与 goroutine 生命周期

- 需要感知请求取消或截止时间的函数，将 `ctx context.Context` 作为首个参数，并沿调用链传递。如需更早的截止时间，从调用方的 `ctx` 派生上下文，并在操作结束时调用 `cancel()`。不得用 `context.Background()` 替换仍属于当前请求的上下文。[Google Go 上下文约定](https://google.github.io/styleguide/go/decisions#contexts)
- 启动 goroutine 的一方须明确其退出条件。请求内的 goroutine 应响应取消，需要在返回前完成的工作由启动方等待。独立于请求的后台任务由服务或任务队列管理，并响应相应的停止信号。[Google Go 的 goroutine 生命周期约定](https://google.github.io/styleguide/go/decisions#goroutine-lifetimes)
- 测试取消传播时，先确认下游任务已开始，再取消上游请求。在限定时间内等待下游发出退出信号，例如等待任务退出时关闭的通道。

## 2. Rust 后端规范

### 2.1 工具链与格式化

- 日常构建、测试和 Clippy 使用稳定版工具链。在 `rust-toolchain.toml` 中固定日常使用的稳定版本，并列出 `rustfmt` 和 `clippy` 组件。
- 项目使用 Rust 2024 Edition，最低支持 Rust 版本（MSRV）不得低于 1.85.0。在 `Cargo.toml` 的 `rust-version` 字段声明项目实际支持的最低版本，在 README 或 `CONTRIBUTING` 中引用该字段。CI 使用声明的版本单独测试。[Rust 1.85.0 发布说明](https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/)
- 格式化统一使用 `rustfmt`。`rustfmt.toml` 设置 `edition = "2024"`、`style_edition = "2024"`、4 空格缩进和 100 字符行宽。默认用项目的稳定版工具链运行 `cargo fmt --all`。仅当 `rustfmt.toml` 启用 nightly 专属选项时，才为格式化任务单独固定带日期的 nightly 版本。本地提交前的格式化和 CI 格式检查使用同一版本。[rustfmt 配置说明](https://github.com/rust-lang/rustfmt#configuring-rustfmt)
- Clippy 执行零警告门禁。workspace 统一将 `clippy::all` 和 `clippy::pedantic` 设为 `deny`，各成员继承配置。`nursery` 和 `restriction` 中的 lint 按项目需要选用。
- `#[allow(...)]` 限定在最小作用域，并注明理由。禁止在整个 crate 上笼统关闭检查。
- 使用 Cargo resolver 3。虚拟 workspace 在根 `Cargo.toml` 的 `[workspace]` 中显式设置 `resolver = "3"`。[Cargo workspace 配置](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- 本地和 CI 使用第 6.2 节约定的同一检查入口，统一 Clippy 的包、目标和 feature 范围。

### 2.2 错误处理

- 库 crate 使用 `thiserror` 为可失败的子系统定义结构化错误枚举。调用方通过 `match` 判断失败模式。公开错误枚举标注 `#[non_exhaustive]`，为以后新增变体保留空间。
- 库的公开 API 不暴露 `anyhow::Error`。应用层（服务、二进制程序、CLI）使用 `anyhow` 或 `eyre` 补充上下文并传播错误，在最外层统一呈现。只需呈现的错误可直接沿用应用层错误类型。
- 使用 `#[source]` 或 `#[from]` 保留因果链。`#[from]` 仅用于转换含义明确的情形。错误类型实现 `Debug + Display + Send + Sync + 'static`，较大的载荷可装箱以控制错误体大小。
- 路径、资源 ID 和参数等上下文应易于定位。使用 `anyhow` 时，可通过 `with_context(|| ...)` 惰性构造上下文。同一错误只在处理点记录一次日志。
- 生产路径禁止使用 `unwrap()`。`expect()` 仅用于由程序保证的不变量，消息须说明该不变量为什么成立。用户输入和可预见的业务失败通过 `Result` 处理。
- `panic` 仅用于开发者缺陷或无法恢复的程序状态。CLI 的退出码在唯一入口决定。向标准输出写入时遇到下游正常关闭管道（broken pipe），按正常结束处理。

### 2.3 英语与命名

- Rust 后端默认使用英式英语撰写注释、错误消息、日志、文档、测试名称和提交说明。项目可按第 0.1 节约定使用中文注释，英文文本和自有标识符的拼写遵循第 0.2 节。
- 函数、方法、模块、局部变量和结构体字段使用 `snake_case`。类型、trait 和枚举变体使用 `PascalCase`。常量使用 `SCREAMING_SNAKE_CASE`。
- 命名应准确表达职责。公开接口、复杂逻辑和安全前提按第 0.1 节注释。
- 错误的 `Display` 消息使用小写开头，末尾不加标点。程序判断错误时使用枚举变体或错误类型。

### 2.4 公开 API 文档示例

- 库 crate 的公开 API 示例能在主机运行时，优先写成 rustdoc 文档测试，通过公开接口调用库，并校验示例承诺的结果。[CloudWeGo Volo 文档测试约定](https://github.com/cloudwego/volo/blob/main/CONTRIBUTING.md#documentation-tests)
- `cargo test` 默认运行所选库已启用的文档测试，也可用 `cargo test --doc` 单独验证。依赖板级环境的示例按第 3.1 节选用相应的 target 和 feature 编译，依赖真实外设的行为在目标板上验证。[Cargo 文档测试](https://doc.rust-lang.org/cargo/commands/cargo-test.html#documentation-tests)

## 3. Rust 嵌入式规范

### 3.1 工程结构与 no_std 验证

- 裸机固件使用 `rust-firmware` 类工程模板。工程中必须能找到交叉编译目标、链接和内存布局、烧录方式、panic 策略，以及使用堆时的分配器配置。
- 固件项目提供 `.cargo/config.toml`、`memory.x` 或等效链接脚本，以及与目标板匹配的运行或烧录配置，例如 `Embed.toml` 或 probe-rs 配置。
- 裸机固件的 crate 根使用 `#![no_std]`。无需堆分配时使用 `core` 及兼容的依赖。需要分配时显式引入 `alloc`，由最终固件或其运行时提供全局分配器。
- 固件 CI 针对实际交付的芯片 target 和板级 feature 运行 Clippy，并成功链接最终固件。
- 可复用库按其声明支持的模式分别检查。以下参数假定库将相应 feature 命名为 `std` 和 `alloc`。项目使用其他名称时，采用实际配置。[Cargo feature 说明](https://doc.rust-lang.org/cargo/reference/features.html)

| 库承诺支持的模式 | feature 配置 | 验证环境 |
| --- | --- | --- |
| 使用 `std` | `std` 为默认配置时直接使用默认值，否则显式启用 | 在主机运行 Clippy、构建和测试 |
| 仅使用 `alloc` | `--no-default-features --features alloc` | 针对支持的裸机 target 运行 Clippy 和构建 |
| 无 `std`、无堆分配 | `--no-default-features` | 针对支持的裸机 target 运行 Clippy 和构建 |

### 3.2 Panic 与 Unsafe

- 固件必须声明目标支持的 panic 策略，例如在 Cargo profile 中设置 `panic = "abort"`。最终链接的裸机 `no_std` 可执行文件必须有且只有一个 `#[panic_handler]`，由固件自身或依赖提供。工程中应写明提供者和 panic 发生后的行为，并通过最终链接验证配置。[Rust panic 处理器文档](https://doc.rust-lang.org/nomicon/panic-handler.html)
- 生产固件须显式处理可能的索引越界、整数溢出和缺失值。对依赖输入或硬件状态的失败使用检查或错误返回，避免在这些路径上调用 `unwrap()` 或 `expect()`。
- `unsafe` 限于经过审查的 FFI、MMIO、DMA 等边界。每个 `unsafe` 块须在邻近位置用 `// SAFETY:` 说明操作成立的前提，以及当前代码如何保证这些前提。例如，涉及 DMA 的代码应说明缓冲区何时可以复用。改动说明中还须写明采用 `unsafe` 的技术理由，例如所需的外设寄存器只能通过原始指针访问。以性能为由时，按第 3.3 节给出测量依据。例外清单记录范围、理由和复审触发条件。
- 常规 Rust 应用建议将 `unsafe_code` 设为 `forbid`。嵌入式项目对审查过的边界按上一条管理。
- 禁止在中断上下文或实时路径中进行堆分配。优先使用固定容量容器，例如 `heapless` 提供的容器。

### 3.3 复杂度与资源约束

- 建议单个函数参数不超过 7 个，生产函数不超过 100 行，圈复杂度不超过 10，嵌套不超过 4 层。在 `clippy.toml` 配置参数数量、函数长度等阈值，并启用对应 lint。使用 Clippy 的认知复杂度检查时，单独配置该指标的阈值。圈复杂度用相应工具或评审核对。
- 中断处理、DMA 回调和实时任务禁止引入无法确定延迟上界的操作。允许阻塞的调用必须设置明确的超时。
- 因性能或资源限制引入更复杂的实现时，在相同目标芯片、构建配置和输入下与较简单的实现比较。因性能使用 `unsafe` 时，以能完成同一操作的安全实现为基线。在改动说明或基准报告中记录实测结果，例如用耗时验证速度收益，用峰值 RAM 占用验证内存收益。[Meta Velox 基准测试约定](https://github.com/facebookincubator/velox/blob/main/CONTRIBUTING.md)
- FFI 边界两侧明确所有权、生命周期和错误传递方式。C 错误码在 Rust 侧映射为 `Result`，对外只暴露约定的错误信息。
- 将 `Cargo.lock` 纳入版本控制。运行 `cargo deny check`，覆盖 advisories、licenses、bans 和 sources 四类检查。

## 4. TypeScript 前端规范

### 4.1 严格类型配置

- `tsconfig.json` 必须开启 `"strict": true`，并启用 `noUncheckedIndexedAccess`、`noImplicitReturns`、`noFallthroughCasesInSwitch`、`noUnusedLocals`、`noUnusedParameters` 和 `exactOptionalPropertyTypes`。
- 禁止使用 `any`。未类型化的输入以 `unknown` 接收，在读取属性或调用方法前校验并收窄。
- 导出函数及导出类的公开方法显式标注参数和返回类型。内部函数的返回类型难以从实现读出时补充标注，其余局部实现可依赖推断。
- 使用可辨识联合类型建模互斥状态。需要覆盖所有变体的 `switch`，通过 `never` 检查或穷尽性 lint 验证。
- 泛型确需约束时使用 `extends` 表达。校验某个值是否符合目标类型时优先使用 `satisfies`，避免通过类型断言绕过检查。

### 4.2 ESLint 与格式化

- 使用 ESLint flat config，例如 `eslint.config.js`。组合 `@eslint/js` 的 `configs.recommended`、`tseslint.configs.strictTypeChecked` 和 `tseslint.configs.stylisticTypeChecked`。
- 启用类型感知检查，确保每个源文件归属正确的 TypeScript 项目。按仓库结构选择 `parserOptions.project`（可设为 `true` 或指定配置路径）或 `parserOptions.projectService`，只启用其中一项。[typescript-eslint 解析器配置](https://typescript-eslint.io/packages/parser/)
- 将 `@typescript-eslint/no-explicit-any` 和 `@typescript-eslint/explicit-module-boundary-types` 设为 `error`，分别检查第 4.1 节中的显式 `any` 和导出边界缺少类型标注的问题。同一插件的 `no-floating-promises`、`await-thenable`、`prefer-nullish-coalescing` 和 `prefer-optional-chain` 也设为 `error`。[导出边界类型规则](https://typescript-eslint.io/rules/explicit-module-boundary-types/)
- ESLint 的文件匹配覆盖项目的 `**/*.ts` 和 `**/*.tsx`。Vue 项目还须启用 `eslint-plugin-vue` 的 flat 配置并覆盖 `**/*.vue`。单文件组件由 `vue-eslint-parser` 解析，TypeScript 脚本交给 TypeScript 解析器。可用 `@vue/eslint-config-typescript` 完成该配置。[Vue ESLint 配置](https://eslint.vuejs.org/user-guide/)
- 确需使用 `@ts-expect-error` 豁免下一行的类型检查时，在指令所在行写明预期错误和豁免理由。允许这类豁免的项目，在生效的 `@typescript-eslint/ban-ts-comment` 配置中对 `ts-expect-error` 使用 `allow-with-description`。当目标行不再产生类型错误时，移除编译器报告为多余的指令。[阿里巴巴 TypeScript 规约](https://github.com/alibaba/f2e-spec/blob/main/docs/coding/typescript.md) · [类型检查注释规则](https://typescript-eslint.io/rules/ban-ts-comment/)
- 仓库自行编写或修改的 ESLint 规则至少保留一个应通过和一个应报错的最小用例，通过规则测试验证两种结果。
- Prettier 独立负责格式化，ESLint 负责代码规则。合并前执行第 6.2 节规定的类型检查、lint 和行为测试。

### 4.3 英语与命名

- 注释、错误消息、日志、测试名称和提交说明中的英文遵循第 0.2 节。引用 CSS 属性时沿用标准拼写，例如 `color`。
- 变量和函数使用 `camelCase`，类型、接口和枚举使用 `PascalCase`，常量使用 `SCREAMING_SNAKE_CASE` 或项目统一的约定。
- 有默认导出的模块，文件名与默认导出名称保持一致。使用 `index.ts` 集中导出时，避免引入循环依赖或影响 tree-shaking。

## 5. Vue 前端规范

### 5.1 Composition API 与 `<script setup>`

- 组件统一使用 Composition API，单文件组件使用 `<script setup lang="ts">`。模板直接使用脚本的顶层绑定。
- `defineProps` 使用 TypeScript 接口或类型字面量声明 props。`defineEmits` 使用类型化签名，为每个事件显式声明参数。
- Vue 3.4 及以上使用 `defineModel` 实现组件的 `v-model`。父组件需要通过模板引用调用子组件方法时，子组件用 `defineExpose` 明确公开的成员。
- 原始值使用 `ref()`。对象默认使用 `reactive()`，需要整体替换时可使用 `ref()`。解构响应式对象且仍需保持属性响应性时，使用 `toRefs()`。
- 在 `setup` 中同步创建的 `watch` 和 `watchEffect` 会随组件卸载自动停止。异步回调中创建且未绑定组件的侦听器须显式停止。计时器、订阅等在卸载时清理，随侦听值失效的请求可在回调的 `onCleanup` 中取消。[Vue 侦听器生命周期](https://cn.vuejs.org/guide/essentials/watchers)
- 异步请求失败时，由组件展示失败状态，或将错误交给负责展示该状态的上层。成功返回零条记录时显示空状态。因切换条件或卸载而主动取消的请求按正常清理处理，过期请求的结果不得覆盖当前状态。

### 5.2 Composables 与文件组织

- 将可复用的有状态逻辑或副作用抽取为 composable。文件名和导出函数均使用 `use` 前缀，例如 `useAuth.ts` 导出 `useAuth`。
- composable 返回包含 ref 的普通对象，使调用方解构后仍能保留响应性和类型推断。
- 按功能组织代码，在 `src/features/<Feature>/<UseCase>/` 内维护相关页面、composable、store、路由和 UI 类型。跨功能共享的代码放入 `src/shared/`。
- 组件文件使用 `PascalCase.vue`，composable 文件使用 `useFeatureName.ts`。路由组件和重型组件按需懒加载，避免在 `setup` 顶层无条件执行耗时的同步计算。

### 5.3 类型安全与 Pinia

- props、emits、composable 返回值和模板引用均须具有准确类型。模板引用按实际对象推断或标注，并处理尚未挂载或已卸载时的 `null`。
- 原生元素使用对应 DOM 类型，例如输入框可标注为 `HTMLInputElement | null`。普通子组件使用组件实例类型，例如 `InstanceType<typeof Player> | null`，使父组件能按类型访问 `defineExpose` 公开的方法。[Vue 模板引用类型](https://cn.vuejs.org/guide/typescript/composition-api#typing-component-template-refs)
- 事件处理器使用 `MouseEvent`、`KeyboardEvent` 等具体事件类型，禁止隐式 `any`。
- Pinia 可使用 Setup Store 或 Option Store，并显式声明 state 接口。解构 state 或 getter 时使用 `storeToRefs()` 保持响应性，action 可直接从 store 解构。[Pinia 的 store 解构](https://pinia.vuejs.org/core-concepts/#destructuring-from-a-store)
- Provide/Inject 使用 `InjectionKey<T>` 约束类型。组件优先通过响应式状态驱动界面，确需直接操作 DOM 时，在 `onMounted` 之后通过受控的模板引用操作。

### 5.4 表单标签与按钮

- 带可见文字标签的表单控件须与标签关联。可用 `<label>` 包裹控件，或将 `label` 的 `for` 与控件的唯一 `id` 对应。封装输入组件时，将关联所用的 `id` 传到实际的输入元素。[百度 EFE 表单约定](https://github.com/ecomfe/spec/blob/master/html-style-guide.md)
- 原生 `<button>` 显式声明 `type`。提交按钮使用 `type="submit"`，取消等普通操作使用 `type="button"`。封装按钮组件时，将 `type` 传到实际的 `<button>` 元素。

## 6. 附则

### 6.1 跨章节通用约束

- 第 0 章适用于第 1 至第 5 章。项目在 README 或 `CONTRIBUTING` 中写明注释语言、所用工具链及支持的版本范围，具体版本以仓库的配置为准。
- 项目可根据交付和安全要求收严检查。偏离本规范时，记录适用范围、理由和复审时间。

### 6.2 合并检查

本地开发与 CI 调用仓库中同一份检查脚本或任务配置。维护者在该入口指定源码范围、构建目标和配置组合。各类项目按以下要求执行。

- 修复可自动复现的行为缺陷时，补充或复用覆盖公开接口或用户可观察行为的回归用例。确认用例在修复前因该缺陷失败、在修复后通过，并纳入仓库的 CI 测试入口。
- 单元测试须能自动、独立、重复运行。测试依赖的时钟、网络或外部状态应可控制，结果不得取决于用例的执行顺序。

#### Go

- 对仓库维护的 `.go` 文件运行 `gofmt -l`，输出文件列表非空即判为失败。
- 在每个 Go 模块目录运行 `go vet ./...` 和 `go test ./...`。测试包括第 1.1 节约定的错误判别行为，以及第 1.4 节中带输出断言的公开 API 示例。

#### Rust 后端

- 使用项目指定的格式化工具链运行 `cargo fmt --all -- --check`。
- workspace 全部成员都是主机后端且 feature 可同时启用时，运行 `cargo clippy --workspace --all-targets --all-features -- -D warnings` 和 `cargo test --workspace`。
- 混合 workspace 用 `-p` 选择后端包。存在互斥 feature 时，对承诺支持的组合分别运行 Clippy 和测试。Clippy 保留 `--all-targets` 和 `-- -D warnings`。在声明的 MSRV 上单独运行兼容性测试。
- 默认运行 `cargo deny check`。仅要求检查已知漏洞的后端项目可使用 `cargo audit`。有许可证、依赖禁用或来源限制的项目须检查相应规则。

#### Rust 嵌入式

- `cargo clippy` 和 `cargo build` 选择同一固件包、二进制目标、芯片 `--target` 和板级 feature。编译警告按错误处理，Clippy 传入 `-- -D warnings`。使用实际交付的 profile 完成最终链接，例如使用标准 release 配置时运行 `cargo build --release`，以验证链接脚本、panic 处理器及适用的分配器。
- 共享库按第 3.1 节的表格逐项验证其声明支持的模式。嵌入式项目同时运行格式检查和第 3.3 节规定的四类依赖检查。
- 仅能在硬件上复现的缺陷，在 PR 中记录目标板、固件构建配置、复现步骤、预期结果和修复后的实测结果。有板级自动化环境时，将可重复执行的回归用例接入该环境。

#### TypeScript

- 对包含实际源码的项目配置运行 `tsc --noEmit`。使用分项目配置时，通过 `-p` 选择对应配置。
- 运行 `eslint .`，由第 4.2 节的 flat 配置确定检查范围。通过仓库的测试入口运行行为测试。类型检查、lint 和行为测试均须通过。

#### Vue

- 对包含 `.vue` 文件的应用配置运行 `vue-tsc --noEmit`。例如，应用使用 `tsconfig.app.json` 时运行 `vue-tsc --noEmit -p tsconfig.app.json`。仓库内独立的纯 TypeScript 项目按上一项检查。[Vue 单文件组件类型检查](https://cn.vuejs.org/guide/typescript/overview)
- 运行 `eslint .`，确保第 4.2 节的 Vue 配置覆盖脚本和模板。首次接入或调整 CI 时，可选一个类型只有 `name` 字段的对象，临时把模板中的 `device.name` 写成 `device.nmae`，确认类型检查失败后还原。
- 评审时检查 props 和 emits 的类型、composable 的 `use` 前缀、模板引用的实际类型，以及解构 store 时是否保留了响应性。
- 通过仓库的测试入口运行组件行为测试，失败时阻止合并。变更涉及异步列表时，覆盖加载失败、成功但列表为空、主动取消三种结果。变更涉及表单封装时，验证相应交互，例如点击标签可聚焦关联的文本框、点击取消按钮不会提交表单。[网易云音乐组件测试实践](https://musicfe.com/web-unit-test/)

### 6.3 后端关系型数据库访问

- 外部输入作为 SQL 数据值时，通过驱动绑定参数，将 SQL 文本和参数值分开传入。例如，按设备 ID 查询时，按驱动语法使用 `WHERE device_id = ?` 或 `WHERE device_id = $1`，再单独传入设备 ID。占位符不加引号。
- 调用方可选择的列名、表名和排序方向须映射到预定义的 SQL 片段。例如，排序选项 `newest` 可映射为 `created_at DESC`。禁止将外部输入原样拼入 SQL。遇到未支持的选择项时，返回约定的错误或采用文档声明的默认值。[腾讯代码安全指南中的 SQL 操作](https://raw.githubusercontent.com/Tencent/secguide/main/Go%E5%AE%89%E5%85%A8%E6%8C%87%E5%8D%97.md)
- 仓储测试覆盖合法选项和未支持的选项，并断言查询结果或约定的错误。对接受文本值的查询，还应覆盖含引号的正常输入。
