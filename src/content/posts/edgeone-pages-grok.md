---
title: "EdgeOne Pages（其它建议）"
date: "2026-12-07"
description: "EdgeOne Pages 的补充建议，供对照 edgeone-pages.md 整理。"
tags: ["项目", "EdgeOne Pages", "边缘计算"]
---

<style>
  article section > h1,
  article section > h2,
  article section > h3,
  article section > p,
  .track,
  .track * {
    box-sizing: border-box;
  }

  article section > h1 {
    margin: 0 0 1.1rem;
    font-size: 1.35rem;
    line-height: 1.4;
  }

  article section > h2 {
    margin: 2rem 0 0.8rem;
    padding-bottom: 0.4rem;
    border-bottom: 1px solid #e5e7eb;
    font-size: 1.2rem;
    line-height: 1.4;
  }

  article section > h3 {
    margin: 1.4rem 0 0.4rem;
    padding-left: 0.65rem;
    border-left: 3px solid #94a3b8;
    font-size: 1.02rem;
    line-height: 1.45;
  }

  article section > p {
    margin: 0.7rem 0;
    line-height: 1.75;
    color: #1f2937;
    overflow-wrap: break-word;
  }

  article section code {
    font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    font-size: 0.88em;
    background: #f3f4f6;
    padding: 0.1em 0.35em;
    border-radius: 5px;
    overflow-wrap: anywhere;
  }

  .track {
    margin: 28px 0;
    padding: 0;
    border: 0;
    background: transparent;
  }

  .track h3 {
    margin: 0 0 14px;
    font-size: 1.15rem;
  }

  .track h4 {
    margin: 18px 0 10px;
    font-size: 14px;
    color: #374151;
  }

  .qa {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin: 0 0 16px;
  }

  .card {
    border: 1px solid #e5e7eb;
    border-radius: 14px;
    padding: 12px 14px;
    background: #fff;
  }

  .card p {
    margin: 0;
    line-height: 1.7;
    font-size: 15px;
    overflow-wrap: break-word;
  }

  .card ul,
  .card ol {
    margin: 0;
    padding-left: 1.15rem;
  }

  .card li {
    margin: 0.4rem 0;
    line-height: 1.7;
    overflow-wrap: break-word;
  }

  .with-tree > li {
    margin: 0 0 14px;
  }

  .with-tree > li:last-child {
    margin-bottom: 0;
  }

  .with-tree .tree {
    margin-top: 8px;
  }

  .bits {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .bit + .bit {
    padding-top: 14px;
    border-top: 1px solid #e4efe6;
  }

  .bit .k {
    margin: 0 0 6px;
    font-size: 14px;
    font-weight: 700;
    line-height: 1.4;
    color: #14532d;
  }

  .bit .k:not(:first-child) {
    margin-top: 0.75rem;
  }

  .bit p + p,
  .bit p + ul,
  .bit ul + p,
  .bit ul + .tree,
  .bit p + .tree {
    margin-top: 0.55rem;
  }

  .tree,
  .tree p {
    margin: 0;
    padding: 0;
    border: 0;
    background: transparent;
    color: inherit;
    font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    font-size: 15px;
    font-weight: 400;
    font-style: normal;
    line-height: 1.55;
    white-space: pre;
  }

  .tree {
    padding: 10px 12px;
    overflow-x: auto;
    background: #f3f6f4;
    border-radius: 10px;
  }

  .tag {
    display: inline-block;
    margin-bottom: 8px;
    padding: 2px 8px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
  }

  .card-q {
    background: #f8fafc;
    border-color: #dbe4f0;
  }

  .card-q .tag {
    background: #dbe6ff;
    color: #1e3a8a;
  }

  .card-a {
    background: #f7faf7;
    border-color: #d7eadb;
  }

  .card-a .tag {
    background: #dceddf;
    color: #14532d;
  }

  .empty {
    color: #9ca3af;
  }

  @media (min-width: 720px) {
    article section > h1 { font-size: 1.55rem; }
    .card { padding: 16px 18px; }
    .card p,
    .tree,
    .tree p { font-size: 16px; }
  }
</style>

# Tencent EdgeOne Pages 项目介绍（面试版）

## 项目背景与产品定位

当时腾讯云已经积累了大量 CDN 和 EdgeOne 边缘计算用户与存量资源。典型场景是官网、活动页、文档站走 CDN 加速，动态逻辑则由用户自己配置边缘函数或回源到一台 Node 服务。但开发者侧的痛点非常集中：控制台是按桶、域名、证书、函数等底层资源维度组织的，前端同学仍需自行串联 Git、构建、上传和回源配置；静态托管与动态能力割裂，SSR 或 API 需要自己拼装；缺少“每次 push 生成独立可访问地址”的协作体验，预览与生产发布高度依赖人工操作。底层资源齐备，但面向开发者的应用托管层缺失。

对比 Cloudflare Pages 这类现代前端托管平台时，开发者体验上的差距非常清晰：绑定 Git、自动构建、Preview URL、边缘/无服务器函数跑动态逻辑。但在国内落地上存在明显约束：海外访问链路稳定性不足，账号与计费体系不在腾讯云内，面向国内用户的业务还涉及备案与合规要求，无法直接复用现有腾讯云 CDN 的流量、账号与基础设施底座。

因此，我规划并推进了 EdgeOne Pages（参考 Vercel / Cloudflare Pages 等现代前端托管平台在开发者体验上的最佳实践，结合腾讯云现有 CDN 与边缘计算底座进行本土化架构落地）。产品形态上围绕 Git 触发构建、不可变部署快照、别名指针切换预览与生产、动态请求交由函数处理展开，让开发者无需自购主机或维护 Nginx 即可完成全栈托管。整体采取分阶段递进的演进策略：先打通静态托管，再补齐全栈函数与路由分发，接着用 CLI 承接本地与 CI 流程，再通过框架适配器接入主流前端框架，最后以场景模板和最佳实践文档固化规范。我在其中负责产品规划，并主导了核心工程能力与生态接入的技术落地。

## 分层架构与核心能力

### 1. GitHub 静态资源部署

作为第一条主链路，项目绑定 GitHub 仓库后，每次 push 按 commit SHA 拉取代码并构建，生成一份不可变的 Deployment。访问路径按部署维度组织：提交级 URL 始终指向该次不可变构建，分支级 URL 跟随对应分支最新提交，生产域名则作为别名指针指向目标 Deployment。主干推进生产别名，其他分支生成 Preview 环境；回滚本质上是切换别名指针而非重新构建，SPA 路由刷新支持 fallback 到 `index.html`。这一层依托现有 CDN 底座，跑通了“提交代码即可访问”的基础闭环。

### 2. 全栈部署方案

单一静态托管无法覆盖 SSR 与服务端 API 场景，因此一次部署的产物按“静态文件 + 函数集合 + 路由表”进行拆分。静态资源继续由 CDN 分发，动态入口编译为 EdgeOne 函数；请求进入边缘后先通过 Host 定位所属 Deployment，再依据路由表决定命中静态文件还是动态函数，并在执行时按 Preview 与 Production 环境隔离注入环境变量。

函数执行结果直接映射为 HTTP 响应；当需要流式输出时，响应按数据块（chunk）透传，且对应路径不进入静态/HTML 缓存，SSR 与流式对话等接口共用同一条流式传输管道。在工程取舍上，当时优先保障主链路稳定可用，单次执行时长上限、单实例多并发复用上游以及按函数粒度选择区域等能力，尚未做到类似 Vercel Fluid Compute 的精细化调度程度。

### 3. 脚手架（CLI）

除 Git 自动发布外，本地调试与 CI 流水线同样需要命令行闭环。CLI 覆盖登录、项目关联、构建与发布流程，使本地/CI 构建产物与云端构建保持一致；发布时采用增量上传，全部上传完成后再原子切换生效版本，避免发布中途出现半成品状态。本地 `dev` 模式也尽量对齐线上路由与运行时行为，而不是仅起一个静态文件服务。

### 4. 框架适配器

主流前端框架（如 Next.js、Nuxt、Astro）都有各自的构建输出与路由约定，不会天然按平台目录结构打包。适配器的核心职责是在构建期读取各框架的路由与构建清单，翻译为统一的“静态资源 + 函数 + 路由表”；在运行时将边缘侧的 HTTP 请求（Host、Cookie、Body、流式载荷）转换为框架预期的请求对象，再将框架返回的响应流交还给边缘层。若转换不完整，SSR 或 POST 请求容易出现隐性异常。通过适配器解耦后，新增框架只需补充对应适配器，平台运行时无需随之修改。

在流式场景下，流式透传是适配器的硬性要求：如果包装层或中间环节对响应做了缓冲，流式对话接口就会退化为“卡顿数秒后整段弹出”。线上排障时遇到的重定向 Location 误跳 localhost 以及 SSE 响应被缓存等问题，根因也多集中在请求上下文转换与响应缓冲/缓存策略上。

### 5. 场景模板与最佳实践

基础链路跑通后，通过模板与文档降低接入门槛。围绕官网、博客、电商、SaaS、对话/生成等典型场景结合主流框架提供一键部署模板，每个模板都必须走通静态或全栈链路，充当平台功能与体验的验收样板。其中对话类模板用于验证“函数流式输出 + 敏感 Key 保留在服务端 + Preview 环境隔离”的完整实践；用户可基于模板调整代码后继续通过 Git 或 CLI 发布。同时配套输出架构选型与避坑指南，明确静态与函数的边界、环境变量分环境管理、SPA 刷新 404 防治以及流式接口禁用 HTML 缓存等规范。

### 6. 自定义域名

Preview 链接解决的是协作与验证，用户长期沉淀品牌与业务流量仍依赖自有域名。生产别名最终绑定到客户自定义 Host 上：接入时先完成 DNS 所有权校验，校验通过后签发证书并写入别名映射，严格保证同一 Host 只归属单一项目，且在证书就绪前不切换线上流量。根域名（apex）与 `www` 等子域按独立 Host 完成校验，在业务配置上可指向同一项目。自定义域名打通后，发布与回滚依然建立在同一套别名指针机制之上，只是指针落在了客户自有域名上。

<section class="track track-fe" id="track-fe">
  <h3>前端技术问题</h3>

  <div class="topic">
    <h4>现代前端框架与构建产物适配</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 1</span><p>不同框架的路由约定、SSG 静态页、SSR 服务端入口、Middleware 产物完全不同。你们的框架适配器在构建期是怎么读取框架清单（Manifest），并拆解映射成统一的“静态资源 + 函数 + 路由表”的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 三个框架打出来的目录就不一样</p>
        <ul class="with-tree">
          <li>
            Next 打出 <code>.next</code>。路由清单、预渲染清单、Middleware 清单分开。已经生成的页面和静态资源是一套文件，还要在服务端算的页面和接口是另一套。
            <pre class="tree">.next/
  routes-manifest.json
  prerender-manifest.json
  middleware-manifest.json
  static/chunks/app.aaa.js
  server/app/page.js
  server/app/about.html</pre>
          </li>
          <li>
            Nuxt 由 Nitro 打出 <code>.output</code>。公开文件、预渲染页面、Nitro server、路由规则各放一处。
            <pre class="tree">.output/
  public/index.html
  public/_nuxt/entry.js
  server/index.mjs
  nitro.json</pre>
          </li>
          <li>
            Astro 按页面拆。静态页就是文件，要服务端渲染的页面另留一个 server 入口。
            <pre class="tree">dist/
  client/index.html
  client/_astro/page.aaa.js
  server/entry.mjs</pre>
          </li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">2. 服务端真正被调用的函数也不一样</p>
        <ul class="with-tree">
          <li>
            Next 是自己的 request handler。入参是 Node 的 req / res。
            <pre class="tree">export default function handler(req, res) {
  return nextServer.getRequestHandler()(req, res)
}</pre>
          </li>
          <li>
            Nuxt 是 Nitro 的 server。调用的是 Nitro 自己的 localCall。
            <pre class="tree">export default function handler(req, res) {
  return nitroApp.localCall({ req, res })
}</pre>
          </li>
          <li>
            Astro 是 <code>App.render</code>。入参是 Web Request，返回 Web Response。
            <pre class="tree">const app = new App()
export function handler(request) {
  return app.render(request)
}</pre>
          </li>
        </ul>
        <p>这三个函数的入参和返回值对不上。平台不能直接调用它们。</p>
      </div>
      <div class="bit">
        <p class="k">3. 适配器把它们收成同一份目录</p>
        <p>构建结束后不上传框架自己的目录，只上传 <code>.vercel/output</code>。里面三格：</p>
        <ul class="with-tree">
          <li>
            <code>static</code>：已经生成好的页面和脚本。请求来了直接返回文件。
            <pre class="tree">static/
  index.html
  _next/static/chunks/app.aaa.js</pre>
          </li>
          <li>
            <code>functions</code>：还要现算的页面、接口、Middleware。一个入口一个 <code>.func</code> 文件夹，里面是框架打好的 server。
            <pre class="tree">functions/
  index.func/
  middleware.func/</pre>
          </li>
          <li>
            路由表写在 <code>config.json</code>。这个网址是拿文件，还是去调某一个函数。
            <pre class="tree">config.json
  routes
    /about  -> static 里的页面
    /api/*  -> functions/api.func</pre>
          </li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">4. 不一致的入口，收成平台的两种调用</p>
        <p>每个 <code>.func</code> 里再加一个平台规定的入口文件。平台只调这个文件，不调框架自己的函数。</p>
        <ul class="with-tree">
          <li>
            普通服务端代码走 Node。调哪个文件，写在 <code>.vc-config.json</code> 的 <code>handler</code> 里。
            <pre class="tree">export default function handler(req, res) {
  return frameworkHandler(req, res)
}</pre>
          </li>
          <li>
            Middleware 走 Edge。入口是 Web 标准的 <code>fetch(Request)</code>。
            <pre class="tree">export default {
  fetch(request) {
    return frameworkHandler(request)
  }
}</pre>
          </li>
        </ul>
        <p>适配器在这个文件里做转换：请求进来，装成 Next、Nitro 或 Astro 要的对象，调用它们自己的那个函数，再把状态码、响应头和响应流交回平台。</p>
      </div>
      <div class="bit">
        <p class="k">5. 清单只负责把代码放进对应的格子</p>
        <ul>
          <li>Next 读那三张清单：已经生成的进 <code>static</code>，还要现算的打进 <code>functions</code>，Middleware 单独做成 Edge 入口。</li>
          <li>Nuxt 不用另写一套。Nitro 的 Vercel 预设直接吐出这三格。</li>
          <li>Astro 在构建结束时看每个页面。静态页进 <code>static</code>，服务端页面打成函数。</li>
        </ul>
        <p>请求来了只查路由表。写的是文件就返回文件，写的是函数就按 Node 或 Edge 去调。框架换了，这一步不变。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 2</span><p>很多前端框架在本地跑在 Node.js 环境里（依赖 IncomingMessage、ServerResponse、Node 内置模块或 process.env），而边缘函数往往基于 Web Standard（Request / Response / ReadableStream）。适配器在运行时是怎么做这层请求/响应桥接的？遇到 Node API 不兼容时怎么处理？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 两种运行时，请求对象不是同一套</p>
        <ul class="with-tree">
          <li>
            Node 函数里就是 <code>IncomingMessage</code> 和 <code>ServerResponse</code>。平台先把这次 HTTP 装成这一对，适配器再交给框架。
            <pre class="tree">export default function handler(req, res) {
  return frameworkHandler(req, res)
}</pre>
          </li>
          <li>
            Edge（Middleware）里只有 Web 标准的 <code>Request</code>、<code>Response</code>、<code>ReadableStream</code>。没有 Node 那一对对象。
            <pre class="tree">export default {
  fetch(request) {
    return frameworkHandler(request)
  }
}</pre>
          </li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">2. Node 上这三样都在，适配器原样交进去</p>
        <ul>
          <li><code>process.env</code>：函数启动前，平台把项目的环境变量写进去。框架照旧用 <code>process.env.DATABASE_URL</code> 读。</li>
          <li>Node 内置模块：<code>path</code>、<code>Buffer</code>、<code>stream</code>、<code>fs</code> 可以按 Node 的方式用。</li>
          <li>适配器不做第二套实现。请求已经是 <code>req</code> / <code>res</code>，调用框架，再把 <code>res</code> 上写出的状态码、头和正文交回平台。</li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">3. Edge 上不伪造一整套 Node 对象</p>
        <p>Middleware 本身就按 Web 标准写。Next 的 <code>NextRequest</code> / <code>NextResponse</code> 是 <code>Request</code> / <code>Response</code> 的一层包装。适配器把平台给的 <code>Request</code> 交进去，把返回的 <code>Response</code> 交回来。</p>
      </div>
      <div class="bit">
        <p class="k">4. 不兼容的 API，提前公布，让用户自己选</p>
        <p>平台把 Edge 能用的 Node API 写成一份清单。用户写代码时就决定这段放哪，而不是等请求进来再临时兼容。</p>
        <ul>
          <li>清单里有的，例如 <code>process.env</code>、<code>Buffer</code>，可以放进 Edge。</li>
          <li>清单里没有的，例如 <code>fs</code>、<code>net</code>、<code>child_process</code>，一开始就写成 Node 函数。</li>
        </ul>
        <p>放错了会在构建期被拦住。Edge 代码引用了 <code>fs</code>，构建直接失败，并指出是哪个包。用户把它挪到 Node 函数再发布。平台不去把缺的 API 在 Edge 上补齐。</p>
      </div>
      <div class="bit">
        <p class="k">5. 两种函数的差别和场景</p>
        <ul>
          <li>Edge 跑在离用户近的节点上，冷启动短，只能做短请求。适合登录后跳转、按地区改写路径、在页面返回前改请求头。Middleware 就是这种。</li>
          <li>Node 跑在区域里的 Node 运行时上，能用完整 Node。适合服务端渲染、查数据库的接口、用 <code>sharp</code> 处理图片，以及任何 Edge 清单里没有的 API。</li>
        </ul>
        <p>Edge 做请求进来后的轻判断。Node 做要算、要连外部系统的那段。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 3</span><p>前端项目里，像 NEXT_PUBLIC_* / VITE_* 是在构建期直接打包进 JS bundle 的，而服务端密钥是在运行时读取的。在同一个代码仓库同时生成 Preview 和 Production 环境时，构建产物能不能复用？环境变量注入时机是怎么设计的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 用一个商店项目看两类变量</p>
        <p>预览环境的接口是 <code>https://preview-api.shop.com</code>，生产环境的接口是 <code>https://api.shop.com</code>。数据库连接串两边也不同，而且不能让浏览器看到。</p>
        <ul class="with-tree">
          <li>
            <code>NEXT_PUBLIC_API_URL</code> 会在构建时写进发给浏览器的 JS。构建完成后，源码里的变量名已经没了，文件里是具体地址。
            <pre class="tree">const api = "https://preview-api.shop.com"</pre>
          </li>
          <li>
            <code>DATABASE_URL</code> 没有 <code>NEXT_PUBLIC_</code> 前缀，不会出现在这个 JS 里。页面在服务端查库时，才从 <code>process.env</code> 读。
            <pre class="tree">const url = process.env.DATABASE_URL</pre>
          </li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">2. 两套值都在平台上配，预览和生产各打一次包</p>
        <p>接口地址和数据库连接串都在平台的项目设置里配，分成预览和生产两套。构建机器启动时，平台把这一套放进这次构建。功能分支只能拿到预览的接口地址和预览库，主干只能拿到生产的。不会打一份包，两处一起用。</p>
        <p>你电脑上的 <code>.env</code> 只给本地 <code>next dev</code> 用。线上这次构建读的是平台上的配置。</p>
      </div>
      <div class="bit">
        <p class="k">3. 为什么预览打出来的 JS 不能直接当生产用</p>
        <p>预览包里的地址已经写成 <code>https://preview-api.shop.com</code>。把这个文件放到生产域名下，用户的浏览器仍会请求预览接口。</p>
        <p>数据库连接串不在这个文件里。函数进程启动时，平台再把服务端变量放进 <code>process.env</code>。改了生产库的密码，要重新部署，新启动的函数才会读到新值。</p>
        <p>把这次预览部署直接提升成生产，也不会重新打包。JS 里的接口地址还是预览的那个。</p>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>流式传输与前端交互体验</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 4</span><p>在做 AI 对话（SSE）或 React Suspense 流式 SSR 时，一旦中间任何一层做了缓冲，前端就会变成“白屏/卡顿几秒后整段弹出”。从前端 fetch / EventSource 消费流、适配器 ReadableStream 转发，到边缘层和 CDN 的缓存控制，整条链路是怎么保证不缓冲、不截断、不误缓存的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 卡住的原因只有一件事</p>
        <p>对话或流式 SSR 已经写出第一句，浏览器还在等最后一句，就是中间某一环把流读完整了才往下传。规则是：函数写出一块，边缘立刻推出一块。</p>
      </div>
      <div class="bit">
        <p class="k">2. 浏览器要边到边读</p>
        <ul class="with-tree">
          <li>
            AI 对话用 <code>fetch</code> 的 reader 读。每到一块就画出来。<code>await res.text()</code> 会等整段结束，页面就会空几秒再整段弹出。
            <pre class="tree">const reader = res.body.getReader()
const { value, done } = await reader.read()</pre>
          </li>
          <li>
            标准 SSE 用 <code>EventSource</code>。服务端每推一条 <code>data</code>，页面就接一条。
            <pre class="tree">const es = new EventSource("/api/chat")
es.onmessage = (e) => append(e.data)</pre>
          </li>
          <li>
            流式 SSR 不用前端再写 reader。浏览器收到第一段 HTML 就开始解析。Suspense 的区域先显示 fallback，后面的块到了再补上。
          </li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">3. 适配器把流原样交回去</p>
        <p>框架返回的是 <code>ReadableStream</code>。适配器不把流读成字符串再返回。中间件只看状态码和响应头，不等 body 结束。</p>
        <ul class="with-tree">
          <li>
            Edge 直接把这条流放进响应。
            <pre class="tree">return new Response(stream, {
  headers: { "Content-Type": "text/event-stream" }
})</pre>
          </li>
          <li>
            Node 按块写到 <code>res</code>，不先拼成一个字符串。
            <pre class="tree">for await (const chunk of stream) {
  res.write(chunk)
}
res.end()</pre>
          </li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">4. 边缘不攒，CDN 不缓存这条路径</p>
        <ul class="with-tree">
          <li>
            响应头先发出去，不先算 <code>Content-Length</code>。长度要等流结束才知道，一算就等于攒完。
          </li>
          <li>
            <code>text/event-stream</code> 关掉网关缓冲和整包压缩。压缩会把小块扣住，等攒够再压，后面的字就出不来。
            <pre class="tree">Content-Type: text/event-stream
Cache-Control: no-cache, no-transform
X-Accel-Buffering: no</pre>
          </li>
          <li>
            <code>no-transform</code> 让中间代理不要改 body。<code>X-Accel-Buffering: no</code> 让前面的网关不要缓冲。
          </li>
          <li>
            这条路径再加 <code>Cache-Control: no-store</code>，不进 CDN 的静态缓存。缓存住的话，下一个用户会拿到上一次已经生成完的那段字。响应头 <code>x-vercel-cache</code> 是 <code>HIT</code>，就是被缓存了。
          </li>
        </ul>
        <p>流由函数自己结束。整段时间算进 <code>maxDuration</code>，到点返回 504，错误码 <code>FUNCTION_INVOCATION_TIMEOUT</code>。这是超时结束，不是某一层把后半段丢掉。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 5</span><p>用户在前端页面点击“停止生成”（触发 AbortController 断开连接）或弱网断流时，请求信号是怎么一路传导到边缘函数并释放资源的？前端和接口层分别要做什么处理？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 顺序是客户端 → 边缘 → 函数 → 大模型</p>
        <p>页面调用 <code>/api/chat</code>，请求进服务器时先到边缘，边缘再进入函数，函数再去请求大模型。边缘是平台运行时，不是 <code>/api/chat</code>。断开也按这个顺序往下传。</p>
      </div>
      <div class="bit">
        <p class="k">2. 客户端</p>
        <p>发起对话时把 signal 挂上。点停止就 <code>abort()</code>，浏览器这条连接关掉。读流得到 <code>AbortError</code> 时，留下已经画出的字。弱网不点按钮，连接自己断，服务器收到的同样是关闭。</p>
        <pre class="tree">async function sendChat(prompt) {
  const controller = new AbortController()
  stopButton.onclick = () => controller.abort()
  const res = await fetch("/api/chat", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ prompt }),
    signal: controller.signal,
  })
  const reader = res.body.getReader()
  const decoder = new TextDecoder()
  try {
    while (true) {
      const { value, done } = await reader.read()
      if (done) break
      append(decoder.decode(value))
    }
  } catch (error) {
    if (error.name === "AbortError") return
    throw error
  }
}</pre>
      </div>
      <div class="bit">
        <p class="k">3. 边缘：平台夹在客户端和函数中间</p>
        <p>这是平台运行时，用户不写。浏览器和边缘之间是一条 HTTP 连接，对话内容走响应流，SSE 就是 <code>text/event-stream</code>。之前写的 <code>clientSocket</code> 只是在表示这条连接断了，不是说两边用裸 socket 传字。</p>
        <p>边缘新建 <code>edgeController</code>，放进交给函数的 <code>Request</code>，再调用下面的 <code>POST</code>。函数里的 <code>request.signal</code> 就是 <code>edgeController.signal</code>，不是页面里的 <code>controller.signal</code>。客户端把 HTTP 连接关掉以后，进来的 <code>clientRequest.signal</code> 变成 aborted，边缘再 abort 自己的 controller，函数里打给模型的那次 <code>fetch</code> 才会断。返回给浏览器的仍是函数的响应流。</p>
        <p>两边不会一起变。点停止时，页面先 <code>abort()</code> 并关掉连接，边缘收到后再把 <code>request.signal</code> 标成 aborted。弱网没有调用 <code>abort()</code> 时，<code>controller.signal</code> 可能还没取消，函数这边仍然会因为连接断了而被标成 aborted。</p>
        <pre class="tree">async function handleEdgeConnection(clientRequest) {
  const edgeController = new AbortController()
  clientRequest.signal.addEventListener("abort", () => {
    edgeController.abort()
  })
  const functionResponse = await runFunction(new Request(clientRequest.url, {
    method: "POST",
    headers: clientRequest.headers,
    body: clientRequest.body,
    signal: edgeController.signal,
  }))
  return new Response(functionResponse.body, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-store, no-transform",
    },
  })
}</pre>
      </div>
      <div class="bit">
        <p class="k">4. 函数，也就是 /api/chat</p>
        <p>边缘调用的就是这个 <code>POST</code>。函数把上面的 <code>request.signal</code> 挂到打给模型的 <code>fetch</code> 上，再把模型的响应流原样返回。这个 signal 被标成 aborted 以后，模型那边的请求一起断，函数不用再单独关一次。</p>
        <pre class="tree">export async function POST(request) {
  const { prompt } = await request.json()
  const modelRes = await fetch("https://api.openai.com/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: "Bearer " + process.env.OPENAI_API_KEY,
    },
    body: JSON.stringify({
      model: "gpt-4o",
      stream: true,
      messages: [{ role: "user", content: prompt }],
    }),
    signal: request.signal,
  })
  return new Response(modelRes.body, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-store, no-transform",
      "X-Accel-Buffering": "no",
    },
  })
}</pre>
      </div>
      <div class="bit">
        <p class="k">5. 大模型</p>
        <p>模型进程里没有我们的业务代码。函数那边的 <code>fetch</code> 一中断，模型看到自己这条请求连接关闭，就停止继续吐字。下面只是这一跳的示意。</p>
        <pre class="tree">function handleModel(req, res) {
  const timer = setInterval(() => {
    res.write(nextToken())
  }, 30)
  req.on("close", () => {
    clearInterval(timer)
    res.end()
  })
}</pre>
        <p>函数如果没把 <code>request.signal</code> 传给这次 <code>fetch</code>，模型收不到关闭，还会继续生成。整段时间算进 <code>maxDuration</code>，到点返回 504，错误码 <code>FUNCTION_INVOCATION_TIMEOUT</code>。<code>waitUntil</code> 里的任务受同一次超时约束，函数超时后一起取消。</p>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>路由、缓存与版本一致性</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 6</span><p>单页应用（React/Vue）刷新前端子路由需要 fallback 到 index.html，但如果请求的是一个不存在的 .js / .css / 图片文件，如果也返回 index.html 就会导致浏览器报 Unexpected token '&lt;'。你们的路由表优先级和文件匹配规则是怎么规避这个经典问题的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 同一个网站里有两种请求</p>
        <p>服务器上只有 <code>index.html</code>、<code>/assets/app.a1b2.js</code>、<code>/assets/app.a1b2.css</code> 和 <code>/logo.png</code>。<code>/about</code> 不是文件，是前端路由。刷新 <code>/about</code> 时要回 <code>index.html</code>，脚本才能把关于我们画出来。</p>
        <p><code>/assets/app.a1b2.js</code> 这个文件在，就回这份脚本。<code>/assets/app.old.js</code> 已经不在了，如果还用 200 回 <code>index.html</code>，浏览器会把正文当脚本执行。网页开头是 <code>&lt;</code>，控制台就报 <code>Unexpected token '&lt;'</code>。样式和图片也一样，拿到的是网页，格式对不上。</p>
      </div>
      <div class="bit">
        <p class="k">2. Vercel 先查文件系统，存在的文件直接返回</p>
        <p>一次部署的路由在 <code>config.json</code> 的 <code>routes</code> 里。表的前面是 <code>handle: filesystem</code>，先到 <code>static/</code> 里找这个路径。文件在，就按后缀返回，脚本、样式、图片不会被换成 <code>index.html</code>。</p>
        <pre class="tree">static/index.html
static/assets/app.a1b2.js
static/assets/app.a1b2.css
static/logo.png</pre>
      </div>
      <div class="bit">
        <p class="k">3. 找不到文件时，带后缀的回 404，页面路径才回 index.html</p>
        <p>文件系统没命中以后，带 <code>.js</code>、<code>.css</code>、<code>.png</code> 这类后缀的请求直接 404，不再改写。浏览器收到 404，不会把正文当脚本执行。<code>/about</code> 这种没有后缀的页面路径，走到最后一条 fallback，用 200 改写到 <code>/index.html</code>。</p>
        <pre class="tree">{ "handle": "filesystem" }
{ "src": "/.*\\.(js|css|png|jpg|svg|webp|ico|woff2)", "status": 404 }
{ "src": "/(.*)", "dest": "/index.html" }</pre>
        <p>这张表里，查文件在前，<code>index.html</code> 的改写在最后。改写如果排到查文件前面，连存在的 <code>app.a1b2.js</code> 也会变成网页。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 7</span><p>前端打包带 Content Hash 后，每次发版都会生成新的 JS chunk 文件名。当生产别名瞬间切换到新 Deployment 时，如果用户还停留在旧 HTML 页面并触发路由懒加载，请求旧 chunk 可能会 404。平台侧（保留旧快照）和应用侧（错误捕获与刷新策略）是如何配合解决的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 别名切了，打开着的旧页面还在要旧文件名</p>
        <p>内容变了，chunk 文件名就变。旧页面写的是 <code>app.aaa.js</code>，新部署里这个文件叫 <code>app.bbb.js</code>。生产域名已经指向新部署。用户没刷新，一点进懒加载路由，浏览器仍向这个域名要 <code>app.aaa.js</code>。新部署里没有这个文件，就是 404，页面白掉。</p>
        <p>每次部署都是一份不改的快照。别名只是换「这个域名现在打开哪一份」，旧的那一份还在，里面仍有 <code>app.aaa.js</code>。</p>
      </div>
      <div class="bit">
        <p class="k">2. 平台把后续请求钉回发出这个页面的那份部署</p>
        <p>这是 Vercel 的 Skew Protection。框架从浏览器再要脚本、样式，或做前端路由跳转时，带上生成这个页面的部署编号。边缘按编号去那一份里取文件，不看生产域名现在指向谁。</p>
        <ul class="with-tree">
          <li>
            Next.js、Astro 把编号放在查询参数 <code>dpl</code>，或请求头 <code>x-deployment-id</code>。
            <pre class="tree">GET /assets/app.aaa.js?dpl=dpl_old</pre>
          </li>
          <li>
            SvelteKit、Nuxt、Qwik、React Router 用 cookie <code>__vdpl</code>，同域名的后续请求都带着它。
          </li>
        </ul>
        <p>编号不写进路径。固定查询参数名是 <code>dpl</code>，请求头名是 <code>x-deployment-id</code>。构建时平台把这次部署的编号放进 <code>VERCEL_DEPLOYMENT_ID</code>。Next.js 14.1.4 及以上在 Vercel 上构建不用再配，框架给自己发出的脚本、样式地址加上 <code>?dpl=</code>。13.4.7 到 14.1.3 要在 <code>next.config.js</code> 里开 <code>experimental.useDeploymentId: true</code>。本地先构建再上传时，把同一个编号写进 <code>deploymentId</code>，Build Output 的 <code>config.json</code> 里也有这个字段。</p>
        <p>地址栏输入、刷新、新开标签，这三种是整页文档请求，不钉旧部署，直接打开域名现在指向的那一份。2024 年 11 月 19 日之后新建、且框架在支持名单里的项目默认开着。编号还能用的时间默认是 Pro 12 小时、Enterprise 1 天，从那份部署创建时算起。过了这个时间，或者那份部署已经删除，边缘就忽略编号，改回域名现在的那一份。</p>
      </div>
      <div class="bit">
        <p class="k">3. 页面侧发现对不上，就整页刷新一次</p>
        <p>Next.js 在前端跳转的响应里看部署编号。和当前页面不一致，就整页打开目标地址，不再在旧页面里接着做客户端跳转。整页请求拿到的是当前生产，HTML 里的文件名已经是 <code>app.bbb.js</code>。</p>
        <p>懒加载的 chunk 如果仍然 404，页面抓住这次加载失败，只刷新一次。刷新是整页请求，会进当前部署。再用 <code>sessionStorage</code> 记住已经刷新过，避免新页面也缺文件时无限刷新。</p>
        <pre class="tree">window.addEventListener("unhandledrejection", (event) => {
  if (event.reason?.name !== "ChunkLoadError") return
  if (sessionStorage.getItem("reloaded")) return
  sessionStorage.setItem("reloaded", "1")
  location.reload()
})</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 8</span><p>带 hash 的静态资源可以设长效强缓存（immutable），但入口 index.html、SSR 页面和 API 接口绝不能随便长缓存。在你们的路由和响应头默认策略里，这几类资源的 Cache-Control 是怎么分层的？回滚时怎么确保用户不会拿到缓存里的旧页面？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 先分清谁可以在浏览器里放很久</p>
        <p>带内容哈希的脚本、样式、字体，文件名变了内容一定变。浏览器把 <code>app.aaa.js</code> 存一年，下次还是这个地址，字节也不会变。回滚后旧页面如果还要 <code>aaa</code>，要的仍是同一份字节。</p>
        <p><code>index.html</code>、SSR 页面和 API 的地址不随内容变，生产域名一直是同一个。这些如果也放进浏览器长缓存，别名切回去以后，用户还会看到缓存里的那一页。</p>
      </div>
      <div class="bit">
        <p class="k">2. 响应头按三类给</p>
        <ul class="with-tree">
          <li>
            哈希静态资源，放在 <code>/_next/static/immutable/</code> 或 <code>/_vercel/immutable/</code>。Vercel 固定给一年，并标 <code>immutable</code>。
            <pre class="tree">Cache-Control: public, max-age=31536000, immutable</pre>
          </li>
          <li>
            没单独设置时，函数和页面的默认值是浏览器和 CDN 都不缓存。
            <pre class="tree">Cache-Control: public, max-age=0, must-revalidate</pre>
          </li>
          <li>
            所有人看到的 SSR 页面，CDN 可以先存着，浏览器不能存。函数写出 <code>s-maxage=86400</code>，CDN 用它决定自己能存多久。这个字段只给共享缓存，浏览器不认。Vercel 记下之后，从发给浏览器的响应头里拿掉它，浏览器实际收到的是 <code>public, max-age=0, must-revalidate</code>。
            <pre class="tree">Cache-Control: max-age=0, s-maxage=86400</pre>
          </li>
          <li>
            跟登录用户有关的 API 不进 CDN。敏感或一生成就过时的响应用 <code>no-store</code>。
            <pre class="tree">Cache-Control: private, max-age=0</pre>
          </li>
        </ul>
        <p><code>index.html</code> 走页面这一档，不走 <code>immutable</code>。入口页被浏览器存住，后面的哈希文件名就一起锁死了。</p>
      </div>
      <div class="bit">
        <p class="k">3. 回滚时浏览器不会接着用旧 HTML</p>
        <p>CDN 的缓存键里有这次部署自己的地址。生产域名切回上一份部署，读的是那一份自己的缓存，不会把另一份部署缓存的 HTML 交出去。上一份的缓存也不用先清掉，所以回滚不用重新生成页面。</p>
        <p>浏览器这边，HTML 和 SSR 的 <code>max-age=0, must-revalidate</code> 让它下次打开必须再向服务器要。要到的是别名现在指向的那一份，不是本地存着的上一页。哈希文件可以继续用本地缓存，因为那个地址对应的内容没有变。</p>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>HTTP 协议细节与排障</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 9</span><p>你在介绍里提到排障时遇到过“重定向 Location 误跳 localhost”。从前端全栈视角看，这个 Bug 为什么会发生？（比如边缘代理转发时 Host、X-Forwarded-Host、X-Forwarded-Proto 缺失，导致框架内部拼接绝对 URL 时读到了本地绑定地址。）当时是怎么定位并修复的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 框架用自己看见的地址拼跳转</p>
        <p>用户在 <code>https://shop.com</code> 登录成功，代码写的是 <code>redirect("/")</code>。Next.js 要给浏览器一个绝对地址，就拿 <code>request.url</code> 的协议和主机来拼。函数进程实际听在本机，比如 <code>127.0.0.1:3000</code>。适配器如果按这个内部地址去调用，框架看见的就是 <code>http://127.0.0.1:3000</code>。</p>
        <pre class="tree">Location: http://127.0.0.1:3000/</pre>
        <p>本地 <code>next dev</code> 看不出来，因为浏览器本来就开在 localhost。线上构建可以是绿的，这是运行时把请求交进去时丢了公网地址，不是打包产物缺文件。</p>
      </div>
      <div class="bit">
        <p class="k">2. 对照同一次路径的 Location</p>
        <p>同一条登录接口，看响应头 <code>Location</code>。本地是当前开发地址，线上却出现 <code>localhost</code>、<code>127.0.0.1</code>，或者生产域名却是 <code>http://</code>，就是主机或协议被换成了内部连接。canonical、OG 图片地址错成内网，也是同一处：页面在用这份错误的 origin 拼绝对 URL。</p>
      </div>
      <div class="bit">
        <p class="k">3. Vercel 按浏览器实际访问的域名交进去</p>
        <p>请求先到边缘。Vercel 交给函数时，<code>host</code> 和 <code>x-forwarded-host</code> 都是浏览器地址栏里的域名。自定义域名就是这个自定义域名，不是部署的内部地址。生产环境 <code>x-forwarded-proto</code> 是 <code>https</code>，本地开发是 <code>http</code>。这两个头由平台按到达边缘的那次请求来写，不沿用调用方自己填的值，避免别人伪造 Host 把跳转指走。</p>
        <pre class="tree">host: shop.com
x-forwarded-host: shop.com
x-forwarded-proto: https</pre>
        <p>适配器再用这组值组装框架看到的 <code>request.url</code>，路径和查询串保持原样。登录跳转拼出来的就是 <code>https://shop.com/</code>。Next.js 部署在 Vercel 上时，也是用这份可信的 Host 填 middleware 和 <code>request.nextUrl</code>。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 10</span><p>在适配器把原始边缘请求转给框架处理时，POST 表单/JSON 的 Body（流只能消费一次）、多值 Set-Cookie 头、以及 Preview 域名与自定义域名之间的跨域（CORS）问题，踩过哪些坑、是怎么处理的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 请求体只能读一次，适配器不要先读</p>
        <p>POST 的 JSON 或表单是一条流。适配器为了打日志先执行 <code>request.json()</code>，框架里再读，字段就是空的。Server Action 也是这条流，先读完，动作里的表单同样是空的。</p>
        <p>Vercel 把原始 body 交给函数，平台自己不消费。适配器原样把这个 <code>request</code> 交给框架。确实要看正文时，只缓冲一次，用同一份字节新建一个请求再交进去。</p>
        <pre class="tree">const bytes = await request.arrayBuffer()
const next = new Request(request, { body: bytes })
return frameworkHandler(next)</pre>
      </div>
      <div class="bit">
        <p class="k">2. 多条 Set-Cookie 不能并成一条</p>
        <p>登录常常同时写访问令牌和刷新令牌，这是两条 <code>Set-Cookie</code>。其它头可以用逗号拼，这一条不行：<code>Expires</code> 的日期里本身就有逗号，拼完浏览器往往只认第一条。</p>
        <p>Web <code>Headers</code> 的 <code>get("set-cookie")</code> 会把多条折成一条。适配器交回边缘时用 <code>getSetCookie()</code>，每条单独 append。请求进来的 <code>Cookie</code> 头原样交给框架，不去拆开再重拼。</p>
        <pre class="tree">for (const cookie of response.headers.getSetCookie()) {
  edgeHeaders.append("set-cookie", cookie)
}</pre>
      </div>
      <div class="bit">
        <p class="k">3. 预览页请求自己的接口，不跨到正式站</p>
        <p>正式站是 <code>shop.com</code>，预览链接是 <code>shop-git-feature.vercel.app</code>。浏览器把它们当成两个网站。页面里写相对路径 <code>/api/orders</code>，请求会发到当前这个网站。人开着预览链接，订单就向预览链接要；人开着正式站，订单就向正式站要。域名相同，浏览器不拦。</p>
        <pre class="tree">页面在 https://shop-git-feature.vercel.app
请求 /api/orders
实际地址 https://shop-git-feature.vercel.app/api/orders</pre>
        <p>坑出在页面里写死了 <code>https://shop.com/api/orders</code>。预览链接上的页面去读正式站，浏览器不把结果交给页面。Vercel 不会自动放行。正式站只在来源是自己人时才点头：把对方的地址原样写回，并允许带上 cookie。不能写成星号。</p>
        <pre class="tree">请求来自 https://shop-git-feature.vercel.app
access-control-allow-origin: https://shop-git-feature.vercel.app
access-control-allow-credentials: true
vary: Origin</pre>
        <p>自己人只包括这个正式域名和本项目的预览链接。代码里不记录每一条临时地址，只判断来源是不是 <code>shop.com</code>，或是不是这个项目的预览域名。符合就把这次的来源原样写回去。</p>
        <pre class="tree">const origin = request.headers.get("origin")
const host = origin ? new URL(origin).host : ""
const allowed = host === "shop.com"
  || (host.startsWith("shop-") &amp;&amp; host.endsWith("-our-team.vercel.app"))
if (allowed) {
  headers.set("access-control-allow-origin", origin)
  headers.set("access-control-allow-credentials", "true")
  headers.set("vary", "Origin")
}</pre>
        <p>你在正式站登录得到的 cookie 也不会跟着去预览链接。预览也要处于登录状态，就把预览放在自己的域名下，例如 <code>feature.preview.shop.com</code>。</p>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>CLI 工具链与本地开发体验</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 11</span><p>为什么不能只用 vite preview 或静态服务器做本地预览？CLI 的 dev 模式是如何基于适配器产出的同一份路由表来模拟线上路由分发、环境变量隔离和函数执行的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 静态预览只认识文件，不执行路由和函数</p>
        <p><code>vite preview</code> 或一个静态文件服务器，只把磁盘上已经生成的文件按路径交出去。它不是 Next.js。Next.js 的 SSR 要由 <code>next dev</code> 或 <code>next start</code> 启动服务进程，请求进来才现算页面、执行接口。把构建结果丢给静态服务器，这个进程没启动，服务端渲染和函数都不会跑。</p>
        <ul class="with-tree">
          <li>刷新 <code>/about</code> 时，要么 404，要么把所有找不到的路径都回 <code>index.html</code>。后一种会让不存在的 <code>.js</code> 也变成网页。</li>
          <li><code>vercel.json</code> 里配置的跳转、改写、响应头不会生效。线上 <code>/old</code> 会 301，本地仍去找这个文件。</li>
          <li><code>/api/login</code> 是函数。静态服务器把它当成文件来找，找不到就是 404，不会去核对密码。</li>
        </ul>
      </div>
      <div class="bit">
        <p class="k">2. vercel dev 按同一套规则分发</p>
        <p>线上那份 <code>config.json</code> 的 <code>routes</code>，是构建时由 <code>vercel.json</code>、函数目录和静态文件收出来的。<code>vercel dev</code> 不读取上一次构建留下的 <code>config.json</code>。它在启动时把当前的 <code>vercel.json</code> 收成内存里的同一份 <code>routes</code>，本地代理按这个顺序处理请求。</p>
        <pre class="tree">先执行跳转和改写
再看静态文件在不在
路径是函数，就在本地执行
都没有，页面路径才回 index.html</pre>
        <p>框架自己的开发命令已经覆盖这些能力时，直接用它。Next.js 就是 <code>next dev</code>，它本身会处理函数、跳转和改写。Vite 这种前端开发服务器不执行 Vercel 函数，也不读 <code>vercel.json</code>，所以要用 <code>vercel dev</code> 挡在前面：页面仍交给 Vite，<code>/api</code> 和路由规则由 CLI 处理。</p>
      </div>
      <div class="bit">
        <p class="k">3. 本地只用 Development 的变量，函数在本机进程里跑</p>
        <p><code>vercel dev</code> 自动拉取项目里 Development 这一套变量，不使用 Preview 或 Production。<code>vercel dev --local</code> 不连平台，只读本地的 <code>vercel.json</code> 和本机环境。</p>
        <p>带 <code>NEXT_PUBLIC_</code> 或 <code>VITE_</code> 的值进前端开发服务器，会进浏览器。数据库连接串只放进本地函数进程的 <code>process.env</code>。函数由 CLI 在本机拉起，请求体、cookie 和响应按线上的方式交回，不把函数源码当成静态文件发出去。</p>
        <pre class="tree">vercel dev
页面 /about        → 前端开发服务器
接口 /api/login    → 本机函数，读 Development 的 DATABASE_URL
跳转 /old          → 按 vercel.json 返回 301</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">前端 12</span><p>CLI 发布时，前端项目通常包含大量静态资源和编译产物。你们是怎么计算增量文件（比如按文件 Hash 对比）、避免重复上传，以及如何保证本地构建的产物结构和云端构建完全一致的？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 按文件内容算 SHA1，不按路径</p>
        <p>CLI 读出每个要上传的文件，用 SHA1 算内容摘要。两个路径的字节一样，就是同一个摘要，只保留一份内容，路径记在这个摘要下面。符号链接算的是链接本身的文本，不是它指到的文件。</p>
        <pre class="tree">sha1(fileBytes) → a1b2c3
a1b2c3 → static/app.aaa.js
同样的字节再出现，仍是 a1b2c3，不再传第二份</pre>
      </div>
      <div class="bit">
        <p class="k">2. 先问平台缺哪些，只传缺的</p>
        <p>CLI 把「摘要 → 路径」交给平台去创建部署。平台已经有的摘要不用再传，响应里用 <code>missing_files</code> 列出缺少的摘要。CLI 只把这些摘要对应的字节传到 <code>/v2/files</code>，请求头 <code>x-now-digest</code> 就是这个 SHA1。终端上的进度是「要传的数量 / 总文件数」。缺的传完，再继续创建部署。</p>
        <pre class="tree">{ "code": "missing_files", "missing": ["a1b2c3"] }</pre>
        <p>传到一半失败，这次部署不会就绪，生产域名仍指向上一份已经成功的部署。源码上传会跳过 <code>node_modules</code>、<code>.git</code>、<code>.env.local</code> 这类默认忽略的路径。<code>vercel deploy --prebuilt</code> 才把 <code>.vercel/output</code> 纳入上传。</p>
      </div>
      <div class="bit">
        <p class="k">3. 本地和云端都写成同一份 .vercel/output</p>
        <p>一致靠的是 Build Output API，不是保证两台机器打出的字节逐个相同。云端构建和本地 <code>vercel build</code> 都把结果放进 <code>.vercel/output</code>：<code>static/</code>、<code>functions/</code>、<code>config.json</code>。线上只认这个目录。</p>
        <pre class="tree">vercel deploy
上传源码，平台按同一套构建器写出 .vercel/output

vercel build
本地先写出 .vercel/output
vercel deploy --prebuilt
上传这份已经写好的目录</pre>
        <p><code>--prebuilt</code> 的目标环境必须和构建时一致。这份产物是按 preview 构建的，却用生产发布，CLI 会直接拒绝。有些变量只有平台构建机上才有，例如这次部署的编号。框架在打包时把它们写进页面的话，本地预构建和 Git 构建会不同。这种项目用云端构建，不用 <code>--prebuilt</code>。</p>
      </div>
    </div>
  </div>
</div>
  </div>
</section>

<section class="track track-be" id="track-be">
  <h3>后端技术问题</h3>

  <div class="topic">
    <h4>HTTP 请求处理、流与协议细节</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 1</span><p>在 Node.js 中，IncomingMessage 是一个可读流（Readable），只能消费一次。在转发请求或适配框架（如 POST JSON / 表单 / 文件上传）时，如何避免请求体被提前读完或卡死？透传时如何处理 Content-Length 与 Transfer-Encoding: chunked？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 登录正文只能读一次</p>
        <p>浏览器提交登录，正文就是这 48 个字节，发出去之后浏览器这边就结束了。</p>
        <pre class="tree">await fetch("/api/login", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: '{"email":"a@shop.com","password":"secret"}'
})</pre>
        <p>请求先到平台入口。浏览器连的就是这里。入口不调用 <code>text()</code>、<code>json()</code>，也不自己拼字符串。它连上函数进程，把头上的 <code>Content-Length: 48</code> 原样带上，再用 <code>pipe</code> 把浏览器这根流接到函数那根连接上。字节还是原来那 48 个。</p>
        <pre class="tree">function platformEntry(clientReq, clientRes) {
  const toFunction = http.request({
    hostname: "127.0.0.1",
    port: 3001,
    method: clientReq.method,
    path: clientReq.url,
    headers: {
      "content-type": clientReq.headers["content-type"],
      "content-length": clientReq.headers["content-length"]
    }
  }, (fromFunction) => fromFunction.pipe(clientRes))
  clientReq.pipe(toFunction)
}</pre>
        <p><code>http.request</code> 是 Node 自带的发请求方法。调用它会向 <code>127.0.0.1:3001</code> 再开一条 HTTP 连接，返回值 <code>toFunction</code> 就是这条连接的请求流。浏览器连的是平台入口。<code>clientReq</code> 是入口上的 IncomingMessage，到 <code>pipe</code> 之前还没人读过。<code>clientReq.pipe(toFunction)</code> 把那 48 个字节写进这条新连接，函数才收得到。</p>
        <p>函数进程里，框架先把这个 IncomingMessage 包成 <code>request</code>，再调用你写的 <code>POST</code>。包的这一层也不读正文。读正文的是 <code>POST</code>，而且只读一次。要做签名校验就留下 <code>raw</code>，再 <code>JSON.parse</code>，不要读完又调用 <code>request.json()</code>。</p>
        <pre class="tree">export async function POST(request) {
  const raw = await request.text()
  const user = JSON.parse(raw)
  return Response.json({ ok: true })
}</pre>
        <p><code>raw</code> 等于 <code>{"email":"a@shop.com","password":"secret"}</code>。平台入口如果在 <code>pipe</code> 之前先把正文读掉，这根流就已经空了，函数里的 <code>raw</code> 就是空字符串。</p>
        <p>请求体上限开到更大之后，前面的 Routing Middleware 只看请求头，不碰这段正文，避免被读掉两遍。</p>
      </div>
      <div class="bit">
        <p class="k">2. 没人读，上传就会堵住；太大就直接拒绝</p>
        <p>用户上传一张图，浏览器还在往这根水管里灌字节。谁都不读，水管满了，浏览器就一直转圈。平台入口自己不调用 <code>request.text()</code>，用 <code>pipe</code> 把字节写进 <code>toFunction</code>。<code>toFunction</code> 就是上面 <code>http.request</code> 的返回值。</p>
        <pre class="tree">clientReq.pipe(toFunction)</pre>
        <p>默认超过 4.5 MB，平台不把正文交给函数，直接返回 413，错误码 <code>FUNCTION_PAYLOAD_TOO_LARGE</code>。头上的 <code>Content-Length</code> 已经写着 10 MB 时，看头就拒绝，不必等用户传完。Node、Python、Bun 可以设 <code>VERCEL_SUPPORT_LARGE_REQUEST_BODY=1</code>，上限到 20 MiB，同时函数内存要 4 GB。再大的文件不进函数，浏览器直接传到 Vercel Blob。</p>
      </div>
      <div class="bit">
        <p class="k">3. 告诉对方一共多少字节，还是边收边转</p>
        <p>浏览器带了 <code>Content-Length: 48</code>，透传时把这个数字写到下一跳的请求头上，正文仍用 <code>pipe</code> 把那 48 个字节写完。<code>pipe</code> 会在浏览器这根流结束时自己调用 <code>end()</code>。对方按头上的 48 字节收满就结束。这时不要再写 <code>Transfer-Encoding: chunked</code>。两个都写，对方按 48 字节去等，实际却按一块一块结束，连接会停在那里。</p>
        <p><code>toFunction</code> 的类型是 <code>http.ClientRequest</code>。这个类本身就是一条可写流，所以同一个对象上既有 <code>setHeader</code>，也能 <code>pipe</code>、<code>write</code>。<code>setHeader</code> 改的是还没发出去的请求头，要写在第一块正文之前。第一块正文写出之后，头已经跟着发出去了。</p>
        <pre class="tree">toFunction.setHeader("content-length", clientReq.headers["content-length"])
clientReq.pipe(toFunction)</pre>
        <p>浏览器没带 <code>Content-Length</code>，下一跳也不写这个头。正文一样要写到浏览器这根流结束，结束时调用 <code>toFunction.end()</code>。下面两行就是 <code>pipe</code> 拆开后的样子。Node 不知道总长度，会改用 <code>Transfer-Encoding: chunked</code>，<code>end()</code> 就是结束标记。</p>
        <pre class="tree">clientReq.on("data", (chunk) => toFunction.write(chunk))
clientReq.on("end", () => toFunction.end())</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 2</span><p>使用 Node Stream 或 Web ReadableStream 做流式输出时，如果下游消费慢或上游生成快，如何处理背压（Backpressure）与内存水位？在中间层做转发时，哪些 Node API 或中间件会无意中把流缓冲成整块？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 浏览器读得慢，就先别生产下一块</p>
        <p>对话接口把模型的字一块块推给浏览器。模型一秒钟能吐很多字，弱网的浏览器读得很慢。你在 <code>start</code> 里按生成速度不停 <code>enqueue</code>，读不走的块就堆在函数内存里。</p>
        <p>Web <code>ReadableStream</code> 的水位是 <code>controller.desiredSize</code>。大于 0，队列还没到 <code>highWaterMark</code>，可以再放。到了 0 或变成负数，队列已经满了。普通流默认按块计数，水位是 1 块。Vercel 的写法是用 <code>pull</code>：运行时只在还有空位时才调用它，所以不用自己判断水位。浏览器没来读，<code>iterator.next()</code> 就停在原地，模型这边不再往下取。</p>
        <pre class="tree">function tokensToStream(tokens) {
  return new ReadableStream({
    async pull(controller) {
      const { value, done } = await tokens.next()
      if (done) controller.close()
      else controller.enqueue(value)
    },
  })
}
return new Response(tokensToStream(modelTokens), {
  headers: { "Content-Type": "text/event-stream" },
})</pre>
      </div>
      <div class="bit">
        <p class="k">2. Node 转发时，write 返回 false 就停</p>
        <p>自己用 <code>res.write</code> 往外写时，Node 的可写流也有一条 <code>highWaterMark</code>。缓冲里的字节到了这条线，<code>write</code> 返回 <code>false</code>。这时停住上游，等 <code>drain</code> 再写下一块。不看返回值继续写，这条线只是提醒，多出来的块仍堆在内存里。</p>
        <pre class="tree">import { once } from "node:events"
for await (const chunk of modelStream) {
  if (!res.write(chunk)) await once(res, "drain")
}
res.end()</pre>
        <p><code>pipeline</code> 会自己做这件事：下游写满就暂停上游，<code>drain</code> 之后再继续。模型响应已经是一条 Web 流时，先转成 Node 流再接上。</p>
        <pre class="tree">import { Readable } from "node:stream"
import { pipeline } from "node:stream/promises"
await pipeline(Readable.fromWeb(modelRes.body), res)</pre>
        <p>只监听 <code>data</code> 再 <code>write</code>，等于把上游开成一直流，返回值也不看。模型多快，内存就多快地涨。</p>
        <pre class="tree">modelStream.on("data", (chunk) => res.write(chunk))</pre>
      </div>
      <div class="bit">
        <p class="k">3. 这些写法会把流收成一整块</p>
        <p>转发时把模型的流原样放进响应，平台按块往下送，背压一路传到模型。</p>
        <pre class="tree">return new Response(modelRes.body)</pre>
        <p>下面几种会先收完整段再发出去。聊天时页面就会空一段时间，然后整段一起出现，函数内存里一直放着全文字。</p>
        <ul class="with-tree">
          <li>
            把每块推进数组，结束时再拼起来。等价的还有 <code>text()</code>、<code>arrayBuffer()</code>、<code>json()</code>、<code>Buffer.concat</code>。
            <pre class="tree">const chunks = []
modelStream.on("data", (chunk) => chunks.push(chunk))
modelStream.on("end", () => res.end(Buffer.concat(chunks)))</pre>
          </li>
          <li>
            先算 <code>Content-Length</code>。长度要等流结束才知道，一算就等于攒完。
          </li>
          <li>
            压缩中间件要先攒一小窗再压。<code>text/event-stream</code> 配上 <code>Cache-Control: no-cache, no-transform</code>，就是不让它改这段 body。
          </li>
          <li>
            Vercel 上 <code>pages/api</code> 的响应会等到 <code>res.end()</code> 才整段发出。流式输出写在 App Router 的 <code>app/api/.../route.ts</code>，返回 <code>Response</code> 的流。
          </li>
        </ul>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 3</span><p>当 Node 服务或框架运行在反代/边缘网关后方时，为什么会出现重定向 Location 变成 http://localhost:3000/... 或协议变成 http？Node 应用层和适配器应如何依赖并校验 Host、X-Forwarded-Host、X-Forwarded-Proto 等头信息，同时防范 Host Header 注入风险？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 跳转用了函数进程自己的地址</p>
        <p>用户在 <code>https://shop.com</code> 登录成功，代码写的是 <code>redirect("/")</code>。框架要给浏览器一个绝对地址。函数进程实际听在 <code>127.0.0.1:3000</code>。平台入口连函数时如果把这个内部地址当成请求地址，框架拼出来的就是它。</p>
        <pre class="tree">Location: http://127.0.0.1:3000/</pre>
        <p>边缘到函数这段连接是普通 HTTP。入口没有另写协议时，框架看见的协议就是这段内部连接的 <code>http</code>，生产域名也会变成 <code>http://shop.com/</code>。本地 <code>next dev</code> 看不出来，浏览器本来就开在 localhost。构建可以是绿的，这是运行时交进去的地址错了。</p>
      </div>
      <div class="bit">
        <p class="k">2. 用边缘看到的域名和协议交给函数</p>
        <p>Vercel 交给函数时，<code>host</code> 和 <code>x-forwarded-host</code> 都是浏览器这次访问的域名，两者相同。自定义域名就是 <code>shop.com</code>，不是部署的内部地址。生产环境 <code>x-forwarded-proto</code> 是 <code>https</code>，本地开发是 <code>http</code>。</p>
        <pre class="tree">host: shop.com
x-forwarded-host: shop.com
x-forwarded-proto: https</pre>
        <p>平台入口连 <code>127.0.0.1</code> 时，请求头仍写浏览器这次的域名和协议，不写成函数的监听地址。路径和查询串保持原样。</p>
        <pre class="tree">toFunction.setHeader("host", clientReq.headers.host)
toFunction.setHeader("x-forwarded-host", clientReq.headers.host)
toFunction.setHeader("x-forwarded-proto", "https")</pre>
        <p>函数用这两个头拼跳转。<code>https</code> 这一行是生产；本地开发写成 <code>http</code>。</p>
        <pre class="tree">const host = request.headers.get("x-forwarded-host")
const proto = request.headers.get("x-forwarded-proto")
return Response.redirect(proto + "://" + host + "/")</pre>
        <p>Next.js 部署在 Vercel 上时，用这份 Host 填 middleware 的 <code>request.url</code> 和 <code>request.nextUrl</code>。自己托管时，Next 不用 Host 来填 <code>request.url</code>，因为这个头可以被伪造。要在自己的反代后面拼绝对地址，就直接读 <code>x-forwarded-host</code> 和 <code>x-forwarded-proto</code>。</p>
      </div>
      <div class="bit">
        <p class="k">3. 拼链接用平台写下的域名</p>
        <p>部署在 Vercel 上，浏览器的请求都先到平台。函数的 <code>127.0.0.1:3000</code> 只是平台内部的下一跳，外面打不到这个端口。浏览器这次打开的是 <code>shop.com</code>，平台交给函数的 <code>host</code> 和 <code>x-forwarded-host</code> 都写成这个域名，两个值相同。函数看到的就是这次访问的域名，再核对它是不是允许写进邮件的域名。</p>
        <p>用户点「忘记密码」。函数发邮件时，链接里的域名读平台写下的 <code>host</code>。三步都是 <code>shop.com</code>。</p>
        <pre class="tree">1. 浏览器发给平台：
POST https://shop.com/forgot
Host: shop.com

2. 平台再发给函数。连接地址是 127.0.0.1:3000，头仍写 shop.com：
POST http://127.0.0.1:3000/forgot
host: shop.com
x-forwarded-host: shop.com
x-forwarded-proto: https

3. 函数拼出链接，发出邮件：
https://shop.com/reset?token=abc

4. 用户点开邮件，浏览器再发给平台：
GET https://shop.com/reset?token=abc
Host: shop.com

5. 平台再交给函数，头仍是 shop.com 和 https。函数核对 token，页面打开在 shop.com。</pre>
        <p>函数如果改用连接地址 <code>127.0.0.1:3000</code> 来拼，邮件就变成 <code>https://127.0.0.1:3000/reset?token=abc</code>。这个地址只存在于平台到函数的那一跳。拼链接用平台写下的 <code>shop.com</code> 和 <code>https</code>。</p>
        <p>预览部署同样先到平台，平台写下的域名是 <code>shop-git-feature.vercel.app</code>。重置密码的邮件只接受正式域名 <code>shop.com</code>。预览链接要另做允许时，才接受 <code>shop-</code> 开头、并且以 <code>-our-team.vercel.app</code> 结尾的域名。</p>
        <pre class="tree">const allowed = host === "shop.com"
  || (host.startsWith("shop-") &amp;&amp; host.endsWith("-our-team.vercel.app"))</pre>
        <p>坐在 <code>shop.com</code> 前的店员不改 <code>Host</code>，也没有人去碰他的电脑。另一个人在自己的电脑上发请求。自己托管、反代又把对方写的 <code>Host</code> 原样交给函数时，才会走到下面这条。他不改你的代码。浏览器里的页面改不了 <code>Host</code>。他用自己的工具直接发请求，自己写 <code>Host: evil.com</code>。忘记密码这个接口本来就不用登录。他知道邮箱是 <code>a@shop.com</code>，函数仍用你写的拼接，邮件进了店员的邮箱，链接却是 <code>evil.com</code>。店员一点，<code>token=abc</code> 出现在 <code>evil.com</code> 的地址里。他的网站记下这个令牌，再自己打开 <code>https://shop.com/reset?token=abc</code>，把店员的密码改掉。</p>
        <pre class="tree">1. 这个人发给反代：
POST /forgot
Host: evil.com
email=a@shop.com

2. 反代原样交给函数：
host: evil.com

3. 函数发出的邮件，收件人是 a@shop.com：
https://evil.com/reset?token=abc

4. 店员点开，浏览器打开 evil.com，token 在地址里
5. 他用这个 token 打开 shop.com/reset，改掉店员的密码</pre>
        <p>部署在 Vercel 上，第 2 步按这次真正打开的域名写成 <code>shop.com</code>，对方写的 <code>evil.com</code> 到不了函数。预览部署会写成预览域名，所以邮件链接仍只接受 <code>shop.com</code>。Express 自己跑在反代后面时，<code>trust proxy</code> 设成 <code>1</code>，只采用紧挨着的这一层写下的协议和主机。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 4</span><p>多值响应头（如多个 Set-Cookie）、大小写不敏感的 Header 合并、以及针对静态资源、HTML、SSR 和 SSE 接口设置不同的 Cache-Control 响应头，在 Node 应用层有哪些常见坑点？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 两次 setHeader 会盖住第一条 Set-Cookie</p>
        <p>登录要写两块饼干，访问令牌和刷新令牌各一条 <code>Set-Cookie</code>。Node 里同名头再 <code>setHeader</code> 一次，后一次换成新值，浏览器只剩刷新令牌。</p>
        <pre class="tree">res.setHeader("Set-Cookie", "access=aaa; HttpOnly")
res.setHeader("Set-Cookie", "refresh=bbb; HttpOnly")</pre>
        <p>两条都要留，用 <code>appendHeader</code>，或一次传入数组。日期里的逗号留在各自那一行里。</p>
        <pre class="tree">res.appendHeader("set-cookie", "access=aaa; HttpOnly; Expires=Wed, 08 Dec 2027 08:00:00 GMT")
res.appendHeader("set-cookie", "refresh=bbb; HttpOnly; Expires=Wed, 08 Dec 2027 08:00:00 GMT")</pre>
        <p>适配器把函数的响应交回平台时，<code>headers.get("set-cookie")</code> 会用逗号折成一条。<code>Expires</code> 的日期里本身有逗号，折完浏览器认不出两块饼干。用 <code>getSetCookie()</code>，每条单独 append。</p>
        <pre class="tree">for (const cookie of response.headers.getSetCookie()) {
  edgeHeaders.append("set-cookie", cookie)
}</pre>
      </div>
      <div class="bit">
        <p class="k">2. 头的名称不分大小写</p>
        <p><code>Cache-Control</code> 和 <code>cache-control</code> 是同一个头。函数按单词首字母大写写一次 <code>no-store</code>。函数自己用 <code>getHeader</code> 读，大小写都能读到。</p>
        <pre class="tree">res.setHeader("Cache-Control", "no-store")
res.getHeader("Cache-Control")</pre>
        <p>平台拿到的 <code>headers</code> 是普通对象，Node 把键收成全小写。用 <code>Cache-Control</code> 去取是空的。平台以为函数没写这个头，就补上没写时的默认值 <code>public, max-age=0, must-revalidate</code>。这份和 <code>no-store</code> 不一样，浏览器按默认值处理这段对话。</p>
        <pre class="tree">fromFunction.headers["Cache-Control"]
fromFunction.headers["cache-control"]</pre>
      </div>
      <div class="bit">
        <p class="k">3. 四类响应各写各的 Cache-Control</p>
        <p>坑是一条中间件给所有响应写上同一条缓存头，而且用的是静态文件那条一年缓存。</p>
        <pre class="tree">Cache-Control: public, max-age=31536000, immutable</pre>
        <p>首页 <code>index.html</code> 被浏览器存一年。第二天上了新页面，用户打开商店还是昨天那一页，里面要的脚本还是 <code>app.aaa.js</code>。对话接口 <code>/api/chat</code> 也被存住，下次打开直接拿出上次生成完的整段字。压缩还会把小块攒住，字要等整段结束才出现。</p>
        <p>四类响应各写各的，不要写在总中间件里。</p>
        <ul class="with-tree">
          <li>
            带哈希的脚本、样式。文件名变了内容一定变，可以存一年。放在 <code>/_next/static/immutable/</code> 或 <code>/_vercel/immutable/</code>，Vercel 自己写这条。
            <pre class="tree">Cache-Control: public, max-age=31536000, immutable</pre>
          </li>
          <li>
            <code>index.html</code> 不存。浏览器下次打开要再向服务器要，拿到的才是现在这一页。
            <pre class="tree">Cache-Control: public, max-age=0, must-revalidate</pre>
          </li>
          <li>
            所有人相同的 SSR 页面，CDN 可以存一天，浏览器不能存。函数写 <code>s-maxage=86400</code>。Vercel 发给浏览器前拿掉这一段，浏览器实际收到 <code>public, max-age=0, must-revalidate</code>。
            <pre class="tree">Cache-Control: max-age=0, s-maxage=86400</pre>
          </li>
          <li>
            对话这种边到边出的接口不存，也不让中间层压缩。压缩会把小块攒住。
            <pre class="tree">Cache-Control: no-cache, no-store, no-transform</pre>
          </li>
        </ul>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>Node.js CLI 工具链与本地开发</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 5</span><p>CLI 在本地扫描构建产物并上传到服务端时，如何做文件哈希计算与增量 diff（只传变更文件）？面对成百上千个小文件，如何用并发池限制同时上传的请求数，避免打爆本地文件描述符（EMFILE）或网络 socket？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 按文件字节算 SHA1</p>
        <p>坑是按路径或修改时间判断变没变。文件改了名、或者内容没变只是又拷了一份，会被当成新文件再传一遍。每次把全部产物都传上去，没变的 <code>app.aaa.js</code> 也占上传时间。</p>
        <p>CLI 读出文件字节，用 SHA1 算摘要。字节一样，摘要就一样，只留一份内容，路径记在这个摘要下面。</p>
        <pre class="tree">createHash("sha1").update(fileBytes).digest("hex")
a1b2c3 → static/app.aaa.js</pre>
      </div>
      <div class="bit">
        <p class="k">2. 先问平台缺哪些，只传缺的</p>
        <p>本地先把「摘要 → 路径」交给平台创建部署。平台已经有的摘要不用再传。响应里 <code>missing_files</code> 只列出缺少的摘要。这次只有新的 <code>app.bbb.js</code>，<code>app.aaa.js</code> 不传。</p>
        <pre class="tree">{ "code": "missing_files", "missing": ["b2c3d4"] }</pre>
        <p>CLI 只把这些摘要对应的字节发到 <code>/v2/files</code>。请求头 <code>x-now-digest</code> 就是这个 SHA1，<code>x-now-size</code> 是字节数。缺的传完，再继续创建部署。传到一半失败，这次部署不会就绪。</p>
        <pre class="tree">POST /v2/files
x-now-digest: b2c3d4
x-now-size: 1024
Content-Type: application/octet-stream</pre>
      </div>
      <div class="bit">
        <p class="k">3. 同时最多传 50 个</p>
        <p>缺的仍可能有几百个小文件。一次把它们全部打开，每个文件占一个文件描述符，再加一条 socket。描述符用尽就是 <code>EMFILE</code>，连接也会被打满。</p>
        <p>CLI 用一个容量 50 的信号量。上传前先取一个名额，传完再还。同时进行的上传不超过 50，所以最多大约 50 条 socket，不是一条 socket 传完全部。连接使用 <code>keepAlive</code>，某一条传完后可以接着发下一个文件，少做一次新建连接。这个上限原先是 700，改成 50 以后连接少了，上传时间没有变长。服务端错误会重试，请求本身有问题（4xx）不重试。</p>
        <p>文件传成功以后，平台按摘要记下这份字节。下次部署的 <code>missing_files</code> 里没有它，就不用再传。这是摘要去重，和这 50 个名额是两件事。这次没传到、平台还没记下的，下次仍要传。</p>
        <pre class="tree">const semaphore = new Sema(50)
await semaphore.acquire()
try {
  await postFile(sha, bytes)
} finally {
  semaphore.release()
}</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 6</span><p>网络抖动导致部分文件上传失败时，CLI 如何设计指数退避重试与断点续传/幂等上传？全部文件上传完成后，如何调用发布接口实现“全量就绪后再切换生效版本”，避免半成品上线？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 断了就整份重传，按摘要认同一份</p>
        <p>坑是连接在 <code>app.bbb.js</code> 传到一半时断了，如果从中间那个字节接着写，平台会拼出半截文件。下次部署再传一次，又会变成两份不一样的内容。</p>
        <p>CLI 重试时把已上传字节数归零，重新打开这份文件，从头再发一整份。请求头仍是同一个 <code>x-now-digest</code>。平台按这个摘要存字节，多传一次还是这一份，不会变成另一个文件。大文件每次重试都重新从磁盘读，不从上一次断开的位置继续。</p>
        <pre class="tree">uploadProgress.bytesUploaded = 0
POST /v2/files
x-now-digest: b2c3d4
x-now-size: 1024</pre>
      </div>
      <div class="bit">
        <p class="k">2. 网络抖动按倍数多等一会再试</p>
        <p>马上重试，抖动还在，几百个文件会一起失败。CLI 对这一份最多再试 5 次。每次等待按 6 倍变长，最短 10 毫秒。5xx 和网络中断会重试。4xx 是请求本身有问题，不再试，并停下其余还在传的文件。</p>
        <pre class="tree">retry(uploadOne, { retries: 5, factor: 6, minTimeout: 10 })</pre>
      </div>
      <div class="bit">
        <p class="k">3. 全部传完才切换线上版本</p>
        <p>缺文件也去切生产域名，用户会打开一个脚本不全的商店。有一份最终失败，这次不会进入发布。生产域名仍指向上一份已经成功的部署。</p>
        <p>缺少的文件全部返回 200 之后，CLI 才发出 <code>all-files-uploaded</code>，然后第二次调用创建部署。事件到 <code>alias-assigned</code>，这个版本才生效，域名才切过来。</p>
        <pre class="tree">全部 200
all-files-uploaded
再次 deploy
alias-assigned</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 7</span><p>CLI 启动本地开发服务时，如何读取适配器生成的路由表与构建产物，在本地 Node 进程中模拟静态资源兜底、动态函数调用以及 Preview/Production 环境变量隔离？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 不读上一次构建的 config.json</p>
        <p>磁盘上的 <code>.vercel/output/config.json</code> 是 <code>vercel build</code> 写下来的。昨天构建过，这份文件还在。<code>vercel dev</code> 不删它，也不打开它。</p>
        <p>坑是拿这份旧文件来分发。今天改了 <code>vercel.json</code> 里的跳转，本地仍按昨天的表走。<code>/api/login</code> 被当成文件来找，找不到就是 404。<code>/old</code> 在线上会 301，本地仍去找这个文件。</p>
        <p><code>vercel dev</code> 读当前的 <code>vercel.json</code>，在内存里收成 <code>routes</code>。保存这个文件后，监视器把内存里的旧表作废，再读一遍。下一次请求用新表。<code>vercel dev</code> 自己听在 3000。浏览器只连这个端口，不连后面的进程。它按这张表看这次 URL 该谁处理。</p>
        <pre class="tree">浏览器打开 http://localhost:3000/old
vercel dev 返回 301 和 Location，浏览器再请求新地址
浏览器打开 http://localhost:3000/app.aaa.js
磁盘上有这个文件，vercel dev 直接把字节返回
浏览器打开 http://localhost:3000/api/login
vercel dev 转给本机的函数进程
浏览器打开 http://localhost:3000/about
前面三项都不是，vercel dev 再转给 next dev 的内部端口</pre>
        <p>这个内部端口上的进程是项目的开发命令，由 <code>vercel dev</code> 另开。Next.js 就是 <code>next dev</code>。Astro 项目也是这样：Astro 的服务端渲染听在另一个端口，浏览器仍然只连 3000，<code>vercel dev</code> 把 <code>/about</code> 转过去，再把页面字节送回。<code>api/</code> 里的函数不在这个 Astro 进程里，而是另一个本机函数进程。</p>
      </div>
      <div class="bit">
        <p class="k">2. 函数在本机另一个进程里执行</p>
        <p>浏览器还是只连 3000，收到的是函数算完的结果，例如 <code>{"ok":true}</code>。登录代码不在 3000 这个进程里跑。</p>
        <p><code>vercel dev</code> 为 <code>api/login</code> 另开一个进程，听在 <code>127.0.0.1</code> 的临时端口，入口由 <code>VERCEL_DEV_ENTRYPOINT</code> 指定。3000 匹配到 <code>/api/login</code> 后，把请求转给这个进程。它执行登录，再把 JSON 交回 3000，3000 送回浏览器。</p>
        <pre class="tree">浏览器 → 127.0.0.1:3000/api/login
3000 转给 127.0.0.1:临时端口
函数进程执行 login，返回 {"ok":true}
3000 把这个 JSON 送回浏览器</pre>
        <p>如果没有这个进程，只把 <code>api/login.js</code> 当成磁盘上的文件发出去，浏览器收到的就是源码文本，登录不会执行。</p>
      </div>
      <div class="bit">
        <p class="k">3. 本地进程只用 Development</p>
        <p>项目里配的是同一个名字，在 Vercel 上给 Development、Preview、Production 各存一份值。函数代码只读 <code>process.env.DATABASE_URL</code>，不自己挑选。哪次运行用哪一份，由这次怎么启动决定：<code>vercel dev</code> 用 Development，预览部署用 Preview，生产部署用 Production。</p>
        <p>坑是你在本机点登录，函数却连上了 Production 那条连接串。调试时写入的测试账号，进了线上真实的库。</p>
        <pre class="tree">Production 的 DATABASE_URL → 线上商店库
本机登录写入测试账号
线上库里出现这个测试账号</pre>
        <p><code>vercel dev</code> 不用这两套。项目里有 <code>.env</code>，函数就用这份。没有，才用云端拉下来的 Development。<code>vercel dev --local</code> 不连平台，只用本机已有的环境。进程里写上 <code>VERCEL_ENV=development</code>。数据库连接串只放进函数进程，不放进浏览器。</p>
        <pre class="tree">本机登录
函数读 Development 的 DATABASE_URL
写入本地调试库</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 8</span><p>在 macOS / Linux / Windows 下处理路径分隔符（path.posix vs path.win32）、子进程执行（child_process.spawn / execFile 的信号透传与退出码处理）、本地凭证存储（Token/登录态）以及终端进度/错误输出，有哪些实践要点？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 本机路径和交给平台的路径分开</p>
        <p>商店项目在 Windows 上。磁盘上的脚本是 <code>C:\shop\static\app.aaa.js</code>。CLI 要打开这个文件，用的是这条本机路径。</p>
        <p>交给平台的是另一条字符串：<code>static/app.aaa.js</code>。平台按这个名字存文件。浏览器打开 <code>https://shop.com/static/app.aaa.js</code>，路由也按这个名字找。</p>
        <p>坑是上传名也用了 <code>path.join</code>。它跟着当前系统，Windows 上会写成反斜杠，上传名变成 <code>static\app.aaa.js</code>。文件传上去了，名字里带着反斜杠。浏览器要的是斜杠那条，对不上，脚本 404。</p>
        <pre class="tree">磁盘：C:\shop\static\app.aaa.js
误传的名字：static\app.aaa.js
浏览器要：/static/app.aaa.js
线上 404</pre>
        <p class="k">解决方案</p>
        <p>读磁盘继续用 <code>path.join</code>。交给平台的文件名和路由用 <code>path.posix.join</code>，在 Windows 上也是斜杠。Next 的路由就是这样拼的。<code>path.win32.join</code> 拼出来的是 Windows 磁盘路径，用来打开本机文件。</p>
        <pre class="tree">path.join(cwd, "static", "app.aaa.js")
→ C:\shop\static\app.aaa.js
path.posix.join("static", "app.aaa.js")
→ static/app.aaa.js</pre>
        <p>环境变量 <code>PATH</code> 是第三条。它让子进程找到 <code>node_modules/.bin</code> 里的命令。macOS 和 Linux 用冒号隔开目录，Windows 用分号，对应 <code>path.delimiter</code>。写死冒号时，Windows 把整段当成一个目录，子进程找不到 <code>next</code>。</p>
        <pre class="tree">macOS：/usr/bin:/shop/node_modules/.bin
Windows：C:\nodejs;C:\shop\node_modules\.bin
nodeBinPaths.join(path.delimiter)</pre>
      </div>
      <div class="bit">
        <p class="k">2. 子进程退出码要传回来，停的时候整棵杀掉</p>
        <p>这里的开发命令是 <code>vercel dev</code> 另外拉起的子进程，Next 项目就是 <code>next dev</code>。它听在内部端口上，3000 把 <code>/about</code> 转给它。</p>
        <p>坑是这个子进程已经退出：编译失败、进程崩溃，或者自己结束了。浏览器打开 <code>http://localhost:3000</code> 还能连上，因为 <code>vercel dev</code> 还在。页面已经没有进程可以代理。反过来，按 Ctrl+C 只杀掉 CLI 时，<code>next dev</code> 还占着端口。Windows 上直接执行没有扩展名的 npm 脚本，会报 <code>ENOENT</code>。</p>
        <p class="k">解决方案</p>
        <p>项目里的开发命令是一串文本，例如 <code>next dev</code>。<code>cmd.exe</code> 是 Windows 的命令解释器，<code>/C</code> 表示执行后面这串文本，执行完解释器自己退出。<code>sh</code> 是 macOS 和 Linux 的 shell，<code>-c</code> 同样表示执行后面这串文本。Windows 上 npm 在 <code>node_modules/.bin</code> 里放的是 <code>next.cmd</code>，这是一段命令脚本，里面再去启动真正的 Next 程序。<code>cmd.exe /C</code> 能按终端里输入 <code>next dev</code> 的方式找到这个脚本。</p>
        <p><code>vercel dev</code> 给这个子进程一个内部端口，比如 3001，自己仍听 3000。键盘输入直接进 <code>next dev</code>。它打印出来的字先回到 CLI，行里的 3001 换成 3000，再写到终端。错误输出原样写到终端的标准错误。</p>
        <pre class="tree">next dev 打印：Local: http://localhost:3001
终端看到：Local: http://localhost:3000
浏览器打开 3000</pre>
        <p><code>vercel dev</code> 先听上 3000，再启动 <code>next dev</code> 的 3001。它等 3001 能连上，才打印就绪和访问地址。<code>next dev</code> 在 3001 还没听上时就结束，退出码或信号写进错误，启动失败，已经打开的 3000 会关掉。终端里是这个退出码，不会显示已经就绪。你停下 CLI 时，对这个 pid 做 <code>treeKill</code>。<code>next dev</code> 再拉起来的编译进程一起停，端口不会留下。</p>
        <pre class="tree">spawn("cmd.exe", ["/C", command])
spawn("sh", ["-c", command])
stdio: ["inherit", "pipe", "pipe"]
exit 时用 code 或 signal
treeKill(devProcess.pid)</pre>
      </div>
      <div class="bit">
        <p class="k">3. 登录态写在本机配置目录，不写进项目</p>
        <p>你在商店项目里执行 <code>vercel login</code>。CLI 向平台拿到访问令牌、刷新令牌和过期时间。下次执行 <code>vercel deploy</code> 时还要用这三样，所以要存下来。</p>
        <p>坑是把它们写进商店目录，例如项目里的 <code>auth.json</code> 或 <code>.env</code>。仓库一推，拿到代码的人就有了你的令牌，可以部署这个商店、读取线上环境变量。CI 那台机器上没有你的登录文件，只读本机配置会报没登录。如果把 CI 的令牌写进本机 <code>auth.json</code>，你自己的登录会被换成 CI 的身份。</p>
        <pre class="tree">token 写进商店仓库
git push
别人用这个令牌部署 shop.com</pre>
        <p class="k">解决方案</p>
        <p>CLI 把 <code>auth.json</code> 写在当前系统用户的配置目录 <code>com.vercel.cli</code> 里。macOS 是 <code>~/Library/Application Support/com.vercel.cli/auth.json</code>，Linux 是 <code>~/.local/share/com.vercel.cli/auth.json</code>，Windows 文档写的是 <code>%APPDATA%\Roaming\xdg.data\com.vercel.cli\auth.json</code>。旧目录 <code>~/.now</code> 仍能读。写入权限是 <code>0o600</code>，只有这个用户能读。文件里是 <code>token</code>、<code>refreshToken</code>、<code>expiresAt</code>。之后的部署从这里读令牌。项目里的 <code>.vercel</code> 只记这个目录连的是哪个 Vercel 项目，不放令牌。</p>
        <p>CI 使用命令行 <code>--token</code> 或环境变量 <code>VERCEL_TOKEN</code>。CLI 先看这两个，有就用这份，并且 <code>skipWrite</code>，不写入 <code>auth.json</code>。读登录文件失败时，错误里只写配置路径和原因，不写令牌。</p>
        <pre class="tree">本机 vercel login → 用户目录里的 auth.json
vercel deploy 读这份令牌
CI：VERCEL_TOKEN，skipWrite</pre>
      </div>
      <div class="bit">
        <p class="k">4. 进度走标准输出，错误走标准错误</p>
        <p>坑是构建失败的堆栈和上传进度写在同一条流里。管道把终端输出存成日志时，分不清哪一行是进度、哪一行是失败原因。</p>
        <p class="k">解决方案</p>
        <p>开发命令的正常输出写到标准输出，并且先把内部端口换成代理端口。标准错误原样转到 CLI 的标准错误。<code>output.error</code> 和 <code>prettyError</code> 走错误输出。命令找不到时写明是哪条命令没装好，而不是报成项目里缺了一个文件。</p>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>构建流水线、框架适配器与产物转换</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 9</span><p>针对 Next.js、Nuxt、Astro 等不同框架的构建输出，Node 适配器如何解析各自的路由清单、静态目录与服务端入口，统一转换成平台标准的“静态资源 + 函数 + 路由表”？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 平台只读 .vercel/output</p>
        <p>商店一次构建会留下框架自己的目录。Next 是 <code>.next</code>，Nuxt 是 <code>.output</code>，Astro 是 <code>dist</code>。页面、脚本、服务端入口各放各的。</p>
        <p>坑是把这三个目录原样上传。平台按 <code>.vercel/output/static/about.html</code> 找关于页。Next 实际把文件放在 <code>.next/server/app/about.html</code>，对不上，<code>/about</code> 404。Astro 的 <code>dist/server/entry.mjs</code> 被当成静态文件发回浏览器，页面和 <code>/api/login</code> 都不会执行。</p>
        <pre class="tree">平台去找：.vercel/output/static/about.html
Next 实际在：.next/server/app/about.html
/about 404</pre>
        <p class="k">解决方案</p>
        <p>构建结束后只上传 <code>.vercel/output</code>。里面固定三格：<code>static</code> 放已经生成的页面和脚本，<code>functions</code> 里每个服务端入口是一个 <code>.func</code> 目录，<code>config.json</code> 的 <code>routes</code> 写这个网址拿文件还是调函数。运行时只查这三格，不再认识 <code>.next</code>、<code>.output</code>、<code>dist</code>。</p>
        <pre class="tree">.vercel/output/
  static/about.html
  functions/api.func/
  config.json</pre>
      </div>
      <div class="bit">
        <p class="k">2. 按清单分，不按扩展名分</p>
        <p>坑是看见 <code>.html</code> 就放进 <code>static</code>，看见 <code>.js</code> 就包成函数。<code>/about</code> 在构建时已经生成好了，却每次访问都冷启动一次。真正的服务端入口 <code>/api/login</code> 被放进 <code>static</code>，浏览器下载到的是函数源码，登录不会执行。</p>
        <pre class="tree">/about 已是 html，却包成函数
/api/login 是服务端入口，却被当文件下载</pre>
        <p class="k">解决方案</p>
        <p>Next 先看 <code>.next/output/config.json</code>。新版本的 Next 自己已经写成 Build Output，适配器就用这份，再把 <code>public/</code> 里构建之后才出现的文件补进 <code>static</code>。没有这份时，读 <code>prerender-manifest.json</code> 和 <code>routes-manifest.json</code>。<code>staticRoutes</code> 里的 <code>/</code> 和 <code>/about</code> 进 <code>static</code>。带哈希的脚本进 <code>static/_next/static</code>。不在 <code>staticRoutes</code> 里的 <code>/api/login</code> 进函数。<code>routes-manifest.json</code> 里的跳转、重写、响应头写进 <code>config.json</code>。路由表里有 <code>handle: filesystem</code>，磁盘上有文件就直接返回。</p>
        <p>Nuxt 由 Nitro 的 <code>vercel</code> 预设自己写成这三格。公开文件进 <code>static</code>。服务端入口进 <code>functions/__server.func</code>。<code>config.json</code> 把还要现算的路径指到这个函数。</p>
        <p>Astro 在 <code>astro:build:done</code> 看每个页面。已经预渲染的页面和 <code>client/</code> 里的脚本复制到 <code>static</code>。还要服务端渲染的路由写进 <code>config.json</code>，指向函数。</p>
        <pre class="tree">prerender 的 /about → static/about.html
/api/login → functions 里的 .func
config.json 先 filesystem，再函数</pre>
      </div>
      <div class="bit">
        <p class="k">3. 服务端入口写成平台认识的 handler</p>
        <p>坑是路由表直接指向框架自己的函数。Next 是 <code>getRequestHandler</code>，Nitro 是 <code>localCall</code>，Astro 是 <code>App.render</code>。平台不知道该调用哪一个，入参也不是同一套。</p>
        <pre class="tree">config.json 指向 getRequestHandler
平台没有这个入口
/api/login 不会执行</pre>
        <p class="k">解决方案</p>
        <p>每个 <code>.func</code> 里放 <code>.vc-config.json</code>。平台只读这里的 <code>handler</code>，再由这个文件去调用框架。</p>
        <p>Next 的 <code>handler</code> 是 <code>___next_launcher.cjs</code>。Nitro 的 <code>handler</code> 是 <code>index.mjs</code>，<code>launcherType</code> 是 <code>Nodejs</code>。Astro 把 <code>server/entry.mjs</code> 打进 <code>functions/_render.func</code>，<code>.vc-config.json</code> 里的 <code>handler</code> 用斜杠，<code>launcherType</code> 也是 <code>Nodejs</code>。Middleware 单独一个函数，<code>runtime</code> 是 <code>edge</code>，<code>entrypoint</code> 是 <code>middleware.mjs</code>。</p>
        <pre class="tree">Next：handler = ___next_launcher.cjs
Nitro：functions/__server.func/index.mjs
Astro：functions/_render.func
Middleware：runtime = edge</pre>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 10</span><p>当框架或用户代码依赖 Node 内置模块（如 fs、path、Buffer、AsyncLocalStorage）或 Node HTTP 对象时，适配器/运行时封装层如何做兼容转换，以及遇到不兼容 API 时如何在构建期或运行期给出明确报错？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. Node 函数用 Node 自己的模块</p>
        <p>商店的登录接口跑在 Node 进程里。浏览器 POST 一份 JSON。平台先收到 HTTP，适配器把它装成 Node 的 <code>IncomingMessage</code> 和 <code>ServerResponse</code>，再调用登录函数。这层包装就是封装。</p>
        <p><code>Buffer</code> 是 Node 里放字节的对象。字符串是文字，文件、网络正文、图片是字节。读文件、收 HTTP 正文，拿到的就是 <code>Buffer</code>。<code>toString()</code> 把字节变回文字，<code>toString("base64")</code> 把同一段字节变成 base64。</p>
        <pre class="tree">Buffer.from("hi")
→ 字节 68 69
.toString() → "hi"
登录正文的字节.toString() → {"email":"a@shop.com","password":"secret"}</pre>
        <p><code>AsyncLocalStorage</code> 在 <code>node:async_hooks</code> 里。Node 一个进程同时处理很多请求，一个普通变量只有一份。它给每一次 <code>run()</code> 单独存一份数据，<code>await</code> 之后用 <code>getStore()</code> 还能读到这一次放进去的值。日志、查库不用每个函数都再传一遍邮箱。</p>
        <p>坑是用户没有放进 <code>AsyncLocalStorage</code>，而是放进一个所有请求共用的变量。登录 A 先写上 <code>a@shop.com</code>，然后去查库。查库还没回来，登录 B 把这个变量改成 <code>b@shop.com</code>。A 的查库回来，读到的是 B，响应里写进了 B 的登录结果。</p>
        <pre class="tree">登录 A 写入 a@shop.com，开始查库
登录 B 把同一个变量改成 b@shop.com
A 的查库回来，读到 b@shop.com
A 的响应写成了 B 的账号</pre>
        <p class="k">解决方案</p>
        <p>用户放进 <code>AsyncLocalStorage</code>。A 的查库回来，读到的仍是 <code>a@shop.com</code>。<code>fs</code>、<code>path</code>、<code>Buffer</code> 用 Node 自己的实现，适配器不再写一套。<code>IncomingMessage</code> 上的正文按流交给函数，再把 <code>res</code> 的状态码、头和正文交回平台。</p>
      </div>
      <div class="bit">
        <p class="k">2. 框架要 Web Request 时再做一对转换</p>
        <p>Astro 的入口是 <code>App.render(request)</code>，要的是 Web <code>Request</code>。Node 进程里拿在手里的是 <code>IncomingMessage</code>。</p>
        <p>坑是把 <code>IncomingMessage</code> 直接传给 <code>render</code>。它读不到 <code>request.url</code>，或者用函数进程自己的 <code>127.0.0.1</code> 去拼链接。邮件里的重置链接就变成了内网地址。</p>
        <pre class="tree">App.render(IncomingMessage)
request.url 读不到
重置链接变成 http://127.0.0.1</pre>
        <p class="k">解决方案</p>
        <p>适配器把 <code>IncomingMessage</code> 转成 <code>Request</code>。完整 URL 用平台写下的 host，商店就是 <code>https://shop.com</code>。正文仍是同一条流，不先读完。返回的 <code>Response</code> 再写回 <code>ServerResponse</code>：状态码、头、正文。Edge 上的 Middleware 进来的本来就是 <code>Request</code>，直接交给框架，再把 <code>Response</code> 交回。这边不造 <code>IncomingMessage</code>。</p>
      </div>
      <div class="bit">
        <p class="k">3. Edge 只放清单里有的，缺的在构建期指出文件</p>
        <p>Edge 的清单里有 <code>async_hooks</code> 的 <code>AsyncLocalStorage</code>，有 <code>buffer</code> 的 <code>Buffer</code>，还有 <code>events</code>、<code>assert</code>、<code>util</code>，以及 Web 的 <code>Request</code> 和 <code>Response</code>。没有 <code>fs</code>、<code>path</code>、<code>net</code>、<code>child_process</code>，也没有 <code>IncomingMessage</code>。</p>
        <p>坑是 Middleware 里 <code>import fs from "fs"</code>，想在请求时读商品文件。构建如果放行，线上没有文件系统。<code>/about</code> 在有人打开时才 500，日志里看不出是 <code>fs</code>。</p>
        <pre class="tree">middleware.js 引用 fs
部署已经成功
打开 /about 才 500</pre>
        <p class="k">解决方案</p>
        <p>构建扫描 Edge 代码。引用了 <code>fs</code> 或 <code>path</code> 就构建失败，指出是哪个文件、哪个模块，这次不发布。<code>next dev</code> 在终端和页面上标出这个文件。静态分析没看见、请求时才加载到的，运行期抛出不支持该 Node API 的错误，错误里带模块名。需要读文件或用 <code>path</code> 的代码放到 Node 函数里再发布。从 Next.js 16.3 起，页面和路由上的 <code>runtime = "edge"</code> 不再使用，这些路由跑在 Node 上。Edge 还用于请求进来后的 Middleware。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 11</span><p>在 Node 编排层执行依赖安装（npm/pnpm/yarn Lockfile 识别）、构建脚本、产物校验与打包时，如何利用构建缓存加速、捕获子进程 stderr/stdout 异常，并在构建超时或失败时安全清理临时目录？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <p>Node 编排层是平台用 Node 写的构建调度程序。它自己不编译商店页面，只按顺序拉起 <code>pnpm install</code> 和 <code>next build</code> 这些子进程，并处理缓存、日志、超时和失败后的目录。</p>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 用锁文件决定安装命令</p>
        <p><code>package.json</code> 里写的是依赖名字和版本范围，例如 <code>react: ^18.2.0</code>。锁文件记下这次真正装上的精确版本，包括间接依赖。npm 写出 <code>package-lock.json</code>，pnpm 写出 <code>pnpm-lock.yaml</code>，Yarn 写出 <code>yarn.lock</code>。</p>
        <p>商店项目里有三份文件。本机用 pnpm，图片接口依赖 <code>sharp</code>，已经按 <code>pnpm-lock.yaml</code> 测过。</p>
        <pre class="tree">package.json
  react: ^18.2.0
  sharp: ^0.33.0
pnpm-lock.yaml
  react 18.2.0
  sharp 0.33.5
yarn.lock
  react 18.3.1
  没有 sharp</pre>
        <p>坑是 Vercel 看见 <code>yarn.lock</code> 就执行 <code>yarn install</code>，不会打开 <code>pnpm-lock.yaml</code>。构建环境里 <code>CI</code> 为真，Yarn 发现 <code>package.json</code> 要 <code>sharp</code>、自己的锁文件里没有，就拒绝改写 <code>yarn.lock</code>，安装以非 0 退出。部署失败。<code>sharp 0.33.5</code> 只写在 pnpm 那份锁文件里，这次没有被装上。一份锁文件都没有时，构建机执行 <code>npm install</code>，当天在 <code>^18.2.0</code> 里重新挑一个版本，和本机已经装好的又不同。</p>
        <p class="k">解决方案</p>
        <p>删掉旧的 <code>yarn.lock</code>，仓库里只留 <code>pnpm-lock.yaml</code>。Vercel 就执行 <code>pnpm install</code>，装上 <code>sharp 0.33.5</code> 和 <code>react 18.2.0</code>，和本机测过的同一套。只留 <code>yarn.lock</code> 就 <code>yarn install</code>，只留 <code>package-lock.json</code> 就 <code>npm install</code>。一次构建只能执行一条安装命令，所以多份锁文件同时存在时要有一个固定胜出者：yarn 先于 pnpm，pnpm 先于 npm。这是检测代码里的顺序，不是某份锁文件更准确。没有锁文件才用 npm，因为构建机上的 Node 自带 npm。</p>
        <p>Corepack 是 Node 自带的一个工具，用来按指定版本启动 pnpm 或 Yarn，不用在机器上另装一份。<code>package.json</code> 里写 <code>"packageManager": "pnpm@9.15.0"</code>，构建机启用 Corepack 后就用 pnpm 9.15.0 执行安装，不再单靠锁文件去猜 pnpm 9 还是 10。没启用 Corepack 时，pnpm 的大版本看 <code>pnpm-lock.yaml</code> 里的 <code>lockfileVersion</code>，npm 的版本跟着这次构建的 Node。</p>
      </div>
      <div class="bit">
        <p class="k">2. 安装前恢复缓存，成功后才写回</p>
        <p>坑是失败的那次构建把装了一半的 <code>node_modules</code> 写进缓存，下次恢复到这份坏缓存，安装一直失败。或者把 <code>.vercel/output</code> 也缓存了，下次还没构建就把上次的商店产物当成已经打好的包。</p>
        <pre class="tree">构建失败，坏的 node_modules 进入缓存
下次构建先恢复这份缓存
安装继续失败</pre>
        <p class="k">解决方案</p>
        <p>每次构建在安装命令之前恢复上一份成功构建的缓存。缓存键包含团队、项目、框架、根目录、Node 版本、包管理器、Git 分支。新分支第一次没有自己的缓存时，用最近一次生产构建的缓存，然后再为这个分支单独保存。锁文件没变时，依赖安装可以在几秒内结束。</p>
        <p>成功后保存 <code>node_modules</code>、<code>.yarn/cache</code>、框架缓存（Next 是 <code>.next/cache</code>）和 <code>.vercel/cache</code>。pnpm 在 <code>.vercel/cache/pnpm</code> 里只保留 <code>lockfile-verified.jsonl</code>。<code>.vercel/output</code> 不进缓存。失败或超时不改已有缓存。缓存最大 5 GB，保留一个月。构建步骤最长 45 分钟，Hobby、Pro、Enterprise 一样。到点就中断，这次部署失败。</p>
      </div>
      <div class="bit">
        <p class="k">3. 子进程的两路输出都留下，失败就不发布</p>
        <p>坑是 <code>next build</code> 把缺模块写在标准错误里，日志只收了标准输出。看板上只有命令退出了，看不到缺的是哪个包。或者命令被超时打断后，装了一半的目录还留着，下一次构建接着用。退出码是 0、却没有写出 <code>config.json</code> 时，空产物也会被当成一次成功部署。</p>
        <pre class="tree">stderr：Cannot find module 'sharp'
日志里只有 Command exited with 1
看不出缺的是 sharp</pre>
        <p class="k">解决方案</p>
        <p>安装和构建都是子进程。标准输出和标准错误都进这次构建日志。退出码不是 0，或者进程是被信号结束的，就记成 <code>BUILD_UTILS_SPAWN_</code> 加上这个码或信号，部署失败。本机 <code>vercel build</code> 开始前先删掉上一次的 <code>.vercel/output</code>。失败时把错误写进 <code>builds.json</code>，进程以 1 退出，这份产物不上传。云端这次构建用的是临时机器，失败或 45 分钟超时后整台丢掉。上一份成功构建的缓存还在，下次从那份恢复。</p>
      </div>
    </div>
  </div>
</div>
  </div>

  <div class="topic">
    <h4>服务稳定性、配置管理与工程治理</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 12</span><p>Preview 与 Production 环境的环境变量如何在构建期和运行期做隔离与注入？敏感 Key 在日志打印、错误堆栈或调试接口中如何做脱敏，防止泄露？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 同一个名字，预览和生产各存一份</p>
        <p><code>DATABASE_URL</code> 在项目设置里存两份。Preview 指向预览库，Production 指向线上商店库。功能分支上的登录如果连到线上库，测试账号会写进真实订单库。</p>
        <pre class="tree">功能分支拿到 Production 的 DATABASE_URL
登录写入测试账号
线上库里出现这个测试账号</pre>
        <p class="k">解决方案</p>
        <p>推到非生产分支，或执行 <code>vercel</code>，这次部署只注入 Preview 那一份。推到生产分支，或执行 <code>vercel --prod</code>，只注入 Production 那一份。构建开始前放进构建进程，函数实例启动时再放进 <code>process.env</code>。系统变量 <code>VERCEL_ENV</code> 分别是 <code>preview</code> 和 <code>production</code>。某一条分支可以单独覆盖 Preview 的值。已经跑着的部署保留它当时拿到的值，改控制台要重新部署才生效。把预览部署直接提升成生产，不会换成 Production 那一份。</p>
      </div>
      <div class="bit">
        <p class="k">2. 进浏览器的在构建期写死，库密码留在函数里</p>
        <p>坑是把库密码写成 <code>NEXT_PUBLIC_DATABASE_URL</code>。构建时这串密码被写进发给浏览器的 JS，预览站和生产站的用户都能在源码里看到线上库。</p>
        <pre class="tree">const url = "postgres://prod-shop:..."
浏览器下载到这个文件</pre>
        <p class="k">解决方案</p>
        <p><code>NEXT_PUBLIC_API_URL</code> 只放可以公开的接口地址。预览构建写进 <code>https://preview-api.shop.com</code>，生产构建写进 <code>https://api.shop.com</code>。写完之后源码里的变量名没有了。<code>DATABASE_URL</code> 不加这个前缀，不进 JS。查库的函数在服务端读 <code>process.env.DATABASE_URL</code>。调试接口不返回整个 <code>process.env</code>。</p>
      </div>
      <div class="bit">
        <p class="k">3. 密钥标成 Secret，日志里不打原值</p>
        <p>坑是登录失败时执行 <code>console.log(process.env.DATABASE_URL)</code>，或者把连接串拼进 <code>Error</code> 的消息。构建日志、函数日志和错误堆栈里出现完整密码。再做一个 <code>/api/debug</code> 把 <code>process.env</code> 返回给浏览器，打开这个地址的人就拿到线上库。</p>
        <pre class="tree">构建日志：postgres://prod-shop:secret@...
/api/debug 返回整份 process.env</pre>
        <p class="k">解决方案</p>
        <p><code>DATABASE_URL</code> 存成 Secret。保存后控制台不能再读出原文。构建日志里，长度达到 32 的 Secret 原值会换成 <code>[REDACTED]</code>。<code>VERCEL_AUTOMATION_BYPASS_SECRET</code> 和 <code>VERCEL_OIDC_TOKEN</code> 无论长短都会被换掉。业务日志只写变量名和失败原因，不写连接串。堆栈和调试接口同样不带这串值。团队可以要求 Production 的 Secret 必须和 Preview 用不同的值。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 13</span><p>在 Node.js 应用中，uncaughtException、unhandledRejection 以及异步请求中的异常如何捕获与上报？收到 SIGTERM / SIGINT 时，如何停止接收新请求、等待进行中的请求或流收尾后再退出？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 一次请求的异常只结束这一次</p>
        <p>登录 A 和登录 B 在同一个 Node 进程里。A 查库失败，异常没有人接住。</p>
        <p>坑是进程立刻 <code>process.exit(1)</code>。A 自己本来就该失败，B 的响应也被掐断。看板上只看到进程退出码是 1，看不出是哪一次登录。</p>
        <pre class="tree">登录 A 查库抛错
进程 exit 1
登录 B 的响应被掐断</pre>
        <p class="k">解决方案</p>
        <p>登录函数里 <code>await</code> 到的错误用 <code>try/catch</code> 接住，给 A 返回 500，日志写路径和原因，不写 <code>DATABASE_URL</code>。B 继续查自己的库。Promise 没有 <code>catch</code> 会变成 <code>unhandledRejection</code>。同步代码冒出进程的是 <code>uncaughtException</code>。Fluid 遇到这两种时先把错误写进这次部署的函数日志，等已经在处理的请求结束，再退出进程。新请求交给别的实例。</p>
      </div>
      <div class="bit">
        <p class="k">2. SIGTERM 用来收尾，SIGINT 是本机停下</p>
        <p>一位顾客点了登录，函数已经把查询发给数据库，正停在等结果。数据库没有故障，结果可能马上就回来。这个进程上没有新的顾客再进来，平台要关掉它，免得空机器继续占着。</p>
        <p><code>SIGTERM</code> 是操作系统发给这个进程的信号，名字的意思是请它自己退出。进程可以用代码接住这个信号，先做完收尾。不退出的话，过了时限会被直接杀掉。</p>
        <p>坑是平台先发 <code>SIGTERM</code>，从这一刻起给普通函数 500 毫秒。这 500 毫秒和这次登录一共要花多久无关。登录用了 1000 毫秒，只要平台没有要关掉进程，就不会发这个信号。代码却马上 <code>process.exit</code>，或者完全不处理。查库进行到一半被掐死，浏览器拿到断开的响应。数据库那边的连接还挂着，要等它自己超时才释放。</p>
        <pre class="tree">顾客登录，正在查库
平台发送 SIGTERM
进程立刻被掐死
浏览器响应断开，数据库连接不关</pre>
        <p class="k">解决方案</p>
        <p>收到 <code>SIGTERM</code> 时，平台已经不再把新请求送进来。这 500 毫秒用来把已经开始的响应或流写完并结束，关掉数据库连接，刷出日志，不开始新的查库。容器镜像有 30 秒。</p>
        <p>本机是你在终端按 Ctrl+C，操作系统先发 <code>SIGINT</code>。Node 可以用 <code>process.on("SIGINT")</code> 接住，先关掉数据库连接再退出。没有接住时，进程会直接停。坑是只停掉 <code>vercel dev</code>，它拉起的 <code>next dev</code> 还占着端口，下次再启动就报端口被占用。CLI 对这个进程做 <code>treeKill</code>，子进程一起停。</p>
      </div>
    </div>
  </div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 14</span><p>在网关/函数调用/构建任务链路中，如何透传 Request ID / Trace ID，输出结构化 JSON 日志，并将构建失败、路由不匹配、函数报错等关键事件转化为可检索的监控指标与告警？</p></div>
  <div class="card card-a"><span class="tag">答案</span>
    <div class="bits">
      <div class="bit">
        <p class="k">1. 一次点击一个 Trace ID</p>
        <p>顾客 a@shop.com 点了一次登录。这一下经过三处，三处都写日志：网关收到 <code>POST /api/login</code>，登录函数查库，登录函数再问库存服务这个购物车还在不在。</p>
        <p>坑是只拿登录这次 HTTP 的 <code>requestId</code> 去搜。登录函数自己的「查库失败」能对上。库存服务是登录函数又发出的另一次 HTTP，编号不同，那一行「购物车服务超时」搜不出来。</p>
        <pre class="tree">这一下点击  traceId = T1
  网关、登录函数   requestId = R1
  再问库存服务     requestId = R2
只搜 R1：看得到查库失败，看不到购物车服务超时</pre>
        <p class="k">解决方案</p>
        <p>Trace ID 标记页面上这一下动作，以及它走过的整段路，所以网关、登录、问库存都是 T1。Request ID 是这段路上某一次 HTTP 自己的编号，登录是 R1，接着问库存是 R2。日志字段 <code>path</code> 写的是 URL，例如 <code>/api/login</code>，和这条路各记各的。</p>
        <p>问库存这一步看起来两个编号绑在一起：发出去的动作是 S2，库存服务收到的那一次 HTTP 是 R2。查数据库这一步把它们分开。浏览器只发了一次 <code>POST /api/login</code>，Request ID 仍是 R1。这一次请求里面先查库，花了 800ms，这一步是 S1，没有新的 HTTP，也就没有新的 Request ID。接着才把问库存的请求发出去，那一步是 S2。</p>
        <pre class="tree">traceId = T1  点了一次登录
  requestId = R1  只有这一次 POST /api/login
    spanId = S1  查数据库，800ms，没有新请求
    spanId = S2  把问库存的请求发出去
  requestId = R2  库存服务收到的另一次 HTTP
    spanId = S3  查购物车，超时</pre>
        <p>T1、R1、S1 是讲解用的短编号。平台日志里的 traceId 像 <code>1b02cd14bb8642fd092bc23f54c7ffcd</code>，requestId 像 <code>643af4e3-975a-4cc7-9e7a-1eda11539d90</code>，spanId 像 <code>f24e8631bd11faa7</code>。</p>
        <p>平台写运行日志时已经填上 <code>requestId</code>、<code>traceId</code>、<code>spanId</code>。登录函数再请求库存时带上 T1，库存服务照 T1 写日志，查购物车这一步用 S3。请求头 <code>x-vercel-id</code> 记的是经过的地区，例如 <code>sfo1::abc</code>，也用来避免请求绕回去。构建没有这次点击，同一次构建用 <code>buildId</code> 和 <code>deploymentId</code> 归在一起。</p>
      </div>
      <div class="bit">
        <p class="k">2. 一行 JSON，不打连接串</p>
        <p>坑是日志写成一整句人话，或者把 <code>DATABASE_URL</code> 打进去。管道按字段检索时拆不开路径、状态码和原因，连接串出现在日志里。</p>
        <pre class="tree">login failed for a@shop.com postgres://prod-shop:secret@...</pre>
        <p class="k">解决方案</p>
        <p>函数用 <code>console.error</code> 打一行 JSON。运行日志按这次调用收在一起，Log Drain 再给每条补上 <code>requestId</code>、<code>path</code>、<code>statusCode</code>、<code>source</code>、<code>level</code>。连接串不进这行。单行最长 256 KB，一次请求最多 256 行。</p>
        <pre class="tree">{"level":"error","path":"/api/login","traceId":"T1","requestId":"R1","vercelId":"sfo1::abc","msg":"login failed"}</pre>
      </div>
      <div class="bit">
        <p class="k">3. 三类失败分开检索</p>
        <p>坑是构建失败、页面 404、登录 500 都只显示成 error。告警响了，不知道该去看构建机、路由，还是登录函数。</p>
        <pre class="tree">告警：error
看不出是 yarn install 失败
还是 /old 404
还是 /api/login 500</pre>
        <p class="k">解决方案</p>
        <p>构建失败的 <code>source</code> 是 <code>build</code>，带 <code>buildId</code>，标准错误在 <code>message</code> 里。这次部署不发布。路由没有文件也没有函数时，请求的 <code>statusCode</code> 是 404，<code>path</code> 是 <code>/old</code>，登录函数没有执行。登录函数自己抛错时，<code>path</code> 是 <code>/api/login</code>，<code>statusCode</code> 是 500。进程直接崩掉、没有响应时，<code>statusCode</code> 是 -1。告警按这三类分开：<code>source:build</code> 且 <code>level:error</code>，<code>status:404</code>，<code>path:/api/login</code> 且 <code>status:500</code>。</p>
      </div>
    </div>
  </div>
</div>
  </div>
</section>

<section class="track track-pd" id="track-pd">
  <h3>产品规划的问题</h3>

  <div class="topic">
    <h4>机会识别与立项逻辑</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 1</span><p>当时腾讯云已经有成熟的 CDN 和边缘函数，底层能力并不缺。你是通过什么调研手段（比如工单分析、存量用户架构拆解、竞品漏斗对比）发现“缺少开发者应用托管层”这个结构性机会，并把零散的客户诉求收敛成统一产品形态的？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 2</span><p>既然海外已有非常成熟的标杆，国内也有同类玩家，你在做竞品调研时，哪些体验是必须原汁原味对齐的“及格线”，哪些必须结合国内生态（备案、合规、现有 CDN 存量流量、账号计费打通）做本土化重构？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 3</span><p>新立项往往意味着要协调 CDN、边缘函数、控制台、安全等多个团队的资源。你当时是用什么业务指标或增量价值（比如带动边缘函数调用量、拉新开发者、降低客户接入门槛、提升大客户留存）说服各方投入资源的？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>

  <div class="topic">
    <h4>范围收敛与演进节奏</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 4</span><p>从零规划全栈托管平台，很容易陷入“既要支持所有框架、又要做数据库/KV、还要做精细化容器调度”的贪大求全陷阱。你们第一期为什么选择“先打通静态托管，再补全栈函数与路由分发”的渐进路径？当时主动砍掉或延后了哪些看似重要实则拖慢节奏的功能？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 5</span><p>你在介绍里提到“一期尚未做到类似 Vercel Fluid Compute 的精细化调度”。作为一个懂技术的产品负责人，你如何评估“现在不做会损失多少用户”与“现在做会拖慢多久上线”之间的 ROI？什么信号出现时，会触发你启动下一阶段的架构升级？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 6</span><p>老用户习惯在控制台手动配置存储桶、域名和回源规则，而现代前端开发者习惯“绑定 Git 一键发布”。在产品设计上，你是如何兼顾这两类人群的心智，避免让老用户觉得配置黑盒不可控，又不让新用户觉得上手太重？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>

  <div class="topic">
    <h4>开发者生态与增长闭环</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 7</span><p>底层技术再强，开发者感知不到也没用。你们围绕不可变部署、Preview URL、本地 CLI、场景模板（官网/博客/电商/SaaS/AI 对话）做了一系列设计，这些触点在用户生命周期（注册 -&gt; 首次部署 -&gt; 团队协作 -&gt; 绑定自定义域名转生产）中分别承担什么转化任务？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 8</span><p>现在大量应用是 AI 生成代码或内置 AI 对话/Agent 能力，开发者的部署习惯从“人写完推 Git”变成了“AI 生成后直接通过 CLI/API 部署验证”。你在规划模板（如对话模板）和 CLI 能力时，是如何预判并承接这类新场景的？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 9</span><p>除了总的构建次数和接入项目数，你在运营和复盘时最关注哪些核心指标？（例如：首次部署成功率、从创建项目到首次访问的耗时、Preview 到绑定自定义域名的转化率、因平台配置/兼容性导致的工单率。）当你发现某个环节转化掉得厉害时，怎么推动产品或技术改造？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>

  <div class="topic">
    <h4>跨团队协作与组织影响力</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 10</span><p>比如前端体验上要求“秒级原子切换、流式无缓冲透传、自定义域名证书自动签发”，但底层 CDN 或边缘函数团队的现有接口不支持、排期又排不上。你当时是怎么在“推动底层改接口”和“在应用层做适配兜底”之间做决策的？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">产品 11</span><p>复盘整个项目的调研、规划到落地过程，哪个决策现在看是最正确的？哪个环节如果重来一次你会调整顺序或做法？如果给你更多资源规划下一阶段，你认为平台最大的护城河和增长空间在哪里？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>
</section>
