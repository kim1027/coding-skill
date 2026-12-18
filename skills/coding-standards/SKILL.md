---
name: coding-standards
description: 通用编码规范(任何项目、任何语言)。凡是要写或改代码、写实现方案(plan)、给 subagent 派编码任务、做 code review —— 都先读这份:卫语句、不写自由函数(逻辑进类)、复用优先、注释讲 why(TS 用 JSDoc)、`@/` 别名且 bundler 项目不写扩展名、DI 模块 index.ts 只导出 Module 类、TanStack Start 的 pages / routes 分工、前后端 wire 字段与 drizzle schema 一律 snake_case、高内聚低耦合的判据、编码前置纪律、改代码用编辑工具不用 sed、不做 TDD、一次性脚本用完即删。
---

# 编码规范(通用)

适用于任何项目。项目自己的东西(别名怎么配、lint 门禁管到哪、配置项为什么这么设、目录路径)放在**项目档案**里,
一般是项目的 `AGENTS.md` / `CLAUDE.md` 指向的编码规范文件(如 `docs/standards/coding.md`)。两份都要读;冲突时以项目档案为准,
并在方案里说明。

本 skill 的唯一来源是仓库 `github.com/kim1027/coding-skill`(安装、更新见仓库 README)。通用规范只在那里改;
各 CLI 的全局说明文件(`CLAUDE.md` / `AGENTS.md` / `GEMINI.md` 等)只放一段指向本 skill 的说明,不另写一份规范。

## 1. 写法

- **卫语句优先**:少用 if/else 嵌套,用 `return` / `continue` / `break` / `throw` 先挡掉边界与异常条件,主逻辑平铺在最外层。
- **面向对象,不写 free function**(自由函数,含 `create*` / `make*` 工厂、util / mapper / 校验 helper),不限语言:
  逻辑一律进类 / 方法 —— 只被一处用的并入相关类作私有或静态方法;多处复用的抽公共基类继承,或放进静态方法类。
  例外仅限框架强制的函数形态:React 组件、TanStack route loader / component、zod schema、config 导出、装饰器工厂。
  有条件时用 lint(ESLint `no-restricted-syntax` 或 oxlint 自定义规则)禁模块级自由函数,做成机械门禁。
- **复用优先、不重复造轮子**:写任何能力前先查项目里是否已有等价的 core / 共享实现(HttpClient、schemas、mapper 基类、
  repository 基类、工具类等),复用而非重写。类型 / 接口进 `domain`,schema 进既有 schema 文件,别把逻辑内联或散到错误的层与文件。
  **重复代码属于违规。**
- **类型定义与实现分文件**:interface / type / 词汇表进 `domain/`,实现文件只导出带行为的类(例外:schema 文件里 `z.infer` 推导的类型)。
- **注释讲意图**:解释「为什么」、非显然的逻辑、坑与约束、配置数值(超时 / 端口 / 密钥)的出处、跨模块耦合与取舍,
  不复述显而易见的 what。TypeScript 按 **JSDoc** 规范(`/** */` + `@param` / `@returns`)给类、方法、导出成员写。
  已有注释里记录的「实测发现的坑」「不要改回去的原因」,改动前先读。
- **import 用路径别名**(`@/...`),不用深层相对路径(`../../xxx`);项目没配别名的,先在 tsconfig `paths` 与构建的 `resolve.alias` 加上。
  **`moduleResolution: bundler`(Bun / Vite / bundler)的项目 import 一律不写文件扩展名**(写 `from '@/x/service'`、`from './schema'`,
  不写 `.ts` / `.tsx` / `.js`);只有 `.json` 等非 TS 资源保留扩展名。

## 2. 分层、目录与命名

- **前后端严格按业务模块划分目录，禁止跨模块平铺大文件**（如跨模块混合 Repository、单文件全能 God Store / God Service、多组件堆砌的大杂烩文件）：
  - 后端业务按领域拆入 `modules/<module>/{api,application,domain,infrastructure,index.ts}`，跨模块协作调对方 `@Service`（仅单次只读查询可注对方 `Repository`），不越界直改对方核心状态、不混放路由；无业务耦合的技术底座归入 `core/<area>/`，禁止 `utils/` / `helpers/`。
  - 前端数据层按 `repositories/<module>/` 与后端模块 1:1 对齐（分离 `*.repository.ts` 与 `api.interface.ts` / `domain.ts` / `schema.ts`，严禁混装多模块接口）；状态层按 `stores/<module>/{index.ts, domain.ts}` 拆分（业务域与 `ui` 分离，严禁全能 God Store）；跨页组件按 `components/<ComponentName>/index.tsx` 一组件一目录（含各自 `domain.ts`），页面私有子组件放 `pages/<Route>/<SubComponent>/index.tsx`；多语言按 `locales/<locale>/<module>.ts` 拆分汇总；无业务耦合能力归 `core/<area>/`。
- **DI 项目**(`@Module` 装饰器 + 容器):模块 `index.ts` 只导出 `@Module` 的 Module 类,不 re-export domain / repository / service;
  其它模块直接从源文件按别名引入(容器按类型解析,不靠桶文件)。
- **前端(TanStack Start)**:页面按路由目录组织在 `src/pages/<Route>/index.tsx` 作入口,`src/routes/*` 只做路由并委托 pages;
  组件按职责拆分、高内聚低耦合,不要一个文件写完整页逻辑。
- **前后端接口字段一律 `snake_case`**,不用 camelCase:请求体、响应体在线上(wire)的字段名全部 snake_case;
  请求校验 schema 用 snake_case 字段,后端响应 snake_case 输出。这是前后端**同步的契约变更**,须原子一起改。
- **drizzle schema**:字段定义的键用 snake_case(与 DB 列一致,非 camelCase),所以 `*Row` / `*Insert` 的字段也是 snake_case;
  文件名 = 表名、导出变量名 = 表名(表 `t_x` → 文件 `t_x.ts` + `export const t_x = pgTable('t_x', …)`)。

## 3. 高内聚低耦合:怎么判断

上面是结论,下面是做决定时用的判据。拆还是合、放哪一层、要不要照抄,先过一遍这里。

- **内聚看「变化的原因」,不看当下长得像不像。** 形态一致不代表该合并 —— 只要它们会因为不同的原因各自演化(各有交互、各有副作用、
  数据来源不同),就该拆;反过来,看起来用途不同但只差参数、变化原因相同的,就该合并成一个。「一个 switch 里 13 个分支只差文案」
  是该合的形态;一旦其中几个开始各有点击目标和埋点,就变成该拆的形态了 —— 判据会随需求变,要重判,不能拿旧结论当既定事实。
- **判断(条件、校验、兜底)跟着它依赖的事实走,放在拥有那个事实的层。** 不是一律上提也不是一律下沉:「A 和 B 显示哪一个」属于
  编排它们的父层,被编排的组件不该自己判空;而「没有 id 就拼不出 URL」属于 URL 构造那一层,不该留给 hook 或组件。
  判断放对了,调用点通常会塌成一行;如果调用点到处在写同样的 `x ? f(x) : undefined`,说明判断放高了。
- **放置由「依不依赖业务」决定,不由「我在哪先用到」决定。** 不认识任何业务字段、只跟框架 / 宿主 API 打交道的 → 公共包;
  认识本业务的域名、路径、字段语义的 → 业务侧。第一次用到它的地方不是它该待的地方。
- **抽象要考虑被依赖方的实现约束。** 看起来更干净的封装可能会破坏对方的机制(例如靠组件引用相等做判别的插槽体系,
  外面再包一层就认不出来了)。这类约束一旦发现,必须写进注释说明「为什么不能包一层」,否则下一个人一定会去包。
- **移植 / 对齐既有实现时:照抄行为,不照抄组织方式。** 已经进了线上数据或用户已适应的行为(错别字、枚举取值、兜底分支的怪异表现)
  必须原样保留;但对方的模块划分、目录结构、条件放在哪一层,可以也应该修正。凡是偏离原实现的地方,在注释里写明
  「原实现是怎样、为什么不照抄」。
- **写完回头看一眼**:同一段逻辑是否出现在两处以上(该抽);某个文件是否同时因为两类原因被修改(该拆);
  某个组件是否知道了它不该知道的事(该把判断上移或下沉)。

## 4. 编码前置纪律

- 本规范要**前置落实**:写方案(plan)、派 subagent、定 code review 之前,先逐条对照本 skill 与项目档案,把约束写进方案的
  全局约束(Global Constraints)、每个 subagent 的说明(dispatch)、每个 reviewer 的检查视角。不要等评审或用户指出才补。
- subagent 看不到你的上下文与记忆,**规范不写进方案 / dispatch / reviewer 说明就等于不存在**。
- **绝不**把已存在的违规当「既有约定」开绿灯,也**绝不**叫 reviewer 别 flag 某类问题;发现存量违规即安排整改,不扩散到新代码。
- 机械门禁能覆盖的(如自由函数用 lint 规则)优先做成硬门禁;门禁难覆盖的(重复、分层、放置)靠前置核对 + reviewer 必查。
- **有公开页面的项目,SEO / GEO 与编码规范同级、同样前置**:新建或改公开页(落地页、工具页、指南)之前,在方案里先定好
  主词与搜索意图(看过第一页、带日期存档)、地址、title / H1 / description、首段直接回答、结构化数据、站内链接进出、
  路由与 sitemap / llms.txt 登记,并写进 dispatch 与 reviewer 视角;非 SEO 改动碰到公开页时,改前改后的公开产物逐个 diff、
  要求零差异。项目档案有清单的照项目的清单。

## 5. 改代码的方式

- 改代码文件用**匹配不上会报错**的编辑工具(Claude Code 的 Read / Edit / Write、Codex 的 apply_patch 等),
  **不用** `sed -i`、heredoc 覆写、`python3` 脚本做字符串替换。理由:脚本里的替换匹配不上时静默返回原文,文件没坏、内容也没改,
  要额外 grep 才发现;编辑工具还强制「先读再改」,能拦住基于过期内容的覆写。
  这条**优先于宿主 CLI 的默认偏好**(例如 Claude Code 的 auto mode 提示「能用 Bash 就用 Bash」、可以用 sed 改文件),以本条为准。
- 例外(Bash 确实更合适、且改动可验证时):批量重命名 / 移动 / 删除文件(`mv` / `rm` / `git mv`);需要解析或生成的机械转换
  (如把 SVG 转成组件代码、跨几十个文件的同一处改名)。走例外时**改完立刻验证改动确实落地**(grep 命中、`git diff` 看一眼)。
- 读文件和搜索不受此限,`cat` / `sed -n` / `grep` / `find` 照常用。

## 6. 门禁与验证

- **默认不做 TDD**:不写失败测试、不跑红-绿循环、不把单元测试作为前置步骤,功能优先推进(superpowers 等 spec / skill 工作流同样适用)。
- 活动门禁只保留 **typecheck**、**lint**(项目有的话)与**生产构建**;落库 / 建表 / 接口类改动保留必要的运行时或集成验证。
- 只有用户对某个任务明确要求 TDD 时才做。
- **一次性脚本用完即从仓库移除**:为单次验证、试跑、补数、迁移、排查或阶段性演示而写入仓库的一次性脚本,执行完成并确认结果后,
  **必须立刻从仓库中删除**(连同仅为它新增的辅助文件、类型、`package.json` 命令与临时文档引用),不得长期滞留或随功能代码提交;
  仅构建、部署、运维和需长期反复执行的回归/统计脚本可留在仓库中。
