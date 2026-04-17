# Vercel 部署报错记录

本文档用于记录项目在 Vercel 部署过程中常见的构建报错、原因分析与修复方式。执行本 Skill 时，把它当作构建兼容性检查清单，而不是死板脚本。

## 背景结论

这类问题通常围绕两条主线：

- Vercel 构建环境没有稳定拿到 `devDependencies`
- Next.js 16 + Tailwind 4 + TypeScript 在构建阶段会直接使用一部分“开发期依赖”

因此，要优先关注：

- 构建期依赖是否被安装
- Next.js build 阶段的 TypeScript 检查是否通过

## 报错一：Failed to transpile `next.config.ts`

### 典型报错

```text
Build error occurred
Error: Failed to transpile "next.config.ts".
[cause]: Error: Cannot find module 'typescript'
```

### 原因

- 项目使用 `next.config.ts`
- Next.js 构建时需要先转译配置文件
- 构建环境里没有装好 `typescript`

### 修复方式

- 将 `typescript` 移到 `dependencies`
- 优先把 `next.config.ts` 改成 `next.config.mjs`，减少对配置转译的依赖

### 经验

- 如果 Vercel 安装依赖不稳定，`next.config.mjs` 通常比 `next.config.ts` 更稳

## 报错二：Cannot find module `@react-dev-inspector/babel-plugin`

### 典型报错

```text
Error evaluating Node.js code
Error: Cannot find module '@react-dev-inspector/babel-plugin'
```

### 原因

- 仓库根目录存在 `.babelrc`
- `.babelrc` 启用了 `@react-dev-inspector/babel-plugin`
- 该插件只适合开发调试，不应该进入 Vercel 生产构建链路

### 修复方式

- 删除 `.babelrc`
- 移除 `src/app/layout.tsx` 或其他生产代码中对 `react-dev-inspector` 的运行时引用

### 经验

- 本地调试插件不要挂进生产构建流程
- 尤其要警惕 Babel 插件、Inspector、调试面板等开发专用能力

## 报错三：Cannot find module `@tailwindcss/postcss`

### 典型报错

```text
Error evaluating Node.js code
Error: Cannot find module '@tailwindcss/postcss'
```

### 原因

- `postcss.config.mjs` 显式使用 `@tailwindcss/postcss`
- Tailwind 4 构建期一定会读取 PostCSS 配置
- 但相关包只在 `devDependencies`

### 修复方式

- 将 `@tailwindcss/postcss` 移到 `dependencies`
- 同时将 `tailwindcss` 移到 `dependencies`

### 经验

- 只要构建阶段会直接加载的包，就不要只放在 `devDependencies`

## 报错四：缺少 `@types/react`、`@types/node`

### 典型报错

```text
It looks like you're trying to use TypeScript but do not have the required package(s) installed.
Please install @types/react and @types/node
```

### 原因

- Next.js build 会执行 TypeScript 检查
- 构建环境没有拿到 React / Node 类型定义

### 修复方式

将以下包移到 `dependencies`：

- `@types/react`
- `@types/react-dom`
- `@types/node`

### 经验

- 在这种构建策略下，一部分类型包也属于构建必需依赖

## 报错五：Could not find a declaration file for module `pg`

### 典型报错

```text
Type error: Could not find a declaration file for module 'pg'
```

### 原因

- 服务端代码直接导入了 `pg`
- TypeScript 构建检查需要 `@types/pg`
- 但它仍留在 `devDependencies`

### 修复方式

- 将 `@types/pg` 移到 `dependencies`

### 经验

- 运行时代码直接导入的服务端库，其类型包也可能在 `next build` 时成为硬依赖

## 报错六：页面或数据层里的 `implicit any`

### 典型报错

```text
Type error: Parameter 'record' implicitly has an 'any' type.
Type error: Parameter 'item' implicitly has an 'any' type.
```

### 原因

- `tsconfig.json` 开启了 `strict: true`
- 某些 `map()`、数据转换或分页函数的参数没有显式类型

### 修复方式

- 为数据层函数补显式返回类型
- 为 `map()` 等回调参数补显式类型

例如：

```ts
type AdminPageResult<T> = {
  rows: T[];
  total: number;
};
```

以及：

```ts
rows.map((record: SqlRecordRow) => ({ ... }))
```

### 经验

- 数据层函数尽量显式声明返回类型
- `strict: true` 下，跨函数边界的推断容易变松

## 报错七：`tsup` 阶段找不到 `typescript`

### 典型报错

```text
Bundling server with tsup...
Error: Cannot find module 'typescript'
```

### 原因

- `pnpm build` 在 Next.js 构建完成后继续执行 `tsup src/server.ts`
- Vercel 部署 Next 项目时通常不需要这一步
- `npx` 在 CI / 云构建环境中的依赖解析也不够稳定

### 修复方式

- 将 `scripts/build.sh` 中的 `npx` 改成 `pnpm exec`
- 在 Vercel 环境下跳过 `tsup` 打包步骤

示例逻辑：

```bash
if [[ "${VERCEL:-}" == "1" ]]; then
  echo "Vercel environment detected, skipping custom server bundle."
else
  pnpm exec tsup src/server.ts ...
fi
```

### 经验

- 在 Vercel 上部署 Next.js 应用时，不要额外打包自定义 Node server，除非目标真的是独立 Node 进程
- 在 CI / 云构建环境中优先使用 `pnpm exec`

## 推荐排查顺序

1. 先看是否为 `Cannot find module ...`
2. 判断该模块是否在构建阶段会被直接加载
3. 若会，检查它是否还在 `devDependencies`
4. 再看是否为 TypeScript 报错
5. 若为 TS 报错，优先跑完整构建而不是只跑 `tsc`

推荐本地验证命令：

```bash
rm -rf .next tsconfig.tsbuildinfo
pnpm build
```

## Vercel 配置建议

还应额外检查：

- `Install Command` 是否被设置成只安装生产依赖
- 是否存在以下环境变量

```text
NPM_CONFIG_PRODUCTION=true
PNPM_PRODUCTION=true
YARN_PRODUCTION=true
```

如果存在，建议删除或改为 `false`。

## 额外建议

- `@types/bcryptjs` 可以考虑删除，`bcryptjs` 自带类型
- 尽量避免把仅本地开发需要的工具挂进生产构建流程
- 以 `pnpm build` 为准，不要只看 `pnpm exec tsc -p tsconfig.json --noEmit`
