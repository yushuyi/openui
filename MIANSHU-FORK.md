# MianShu fork（mianshu-swift-6.2 分支）

基于 thesysdev/openui@760f25f（1.3.0），仅为了让本机 Xcode 26.3 / Swift 6.2.4 能编译，内容与上游一致（含完整的
OpenUI / OpenUILang / OpenUIIntelligentUI 三个产品）。改回上游 Swift 6.4 + body 宏即可删除本分支。

改动 3 处：
1. `Package.swift`：`swift-tools-version:6.4` → `6.2`。
2. `packages/swift-lang/Sources/OpenUIMacros/OpenUIComponentMacro.swift`：去掉 `MemberAttributeMacro`（不再给 `body` 加 `@_OpenUIBody`）。
3. `packages/swift-lang/Sources/OpenUI/API/Typed/TypedComponent.swift`：宏声明去掉 `@attached(memberAttribute)` 与 `@attached(body)`；
   `_typedView` 里用 `_OpenUIComponentBody(_owner) { view }` 包一层，模拟 body 宏在 NodeHost 路径上的效果。
   限制：组件作为类型化属性 / union case 被父组件直接绘制时不经过 `_typedView`，缺这层包装（走 OpenUIChildren 的组件不受影响）。
