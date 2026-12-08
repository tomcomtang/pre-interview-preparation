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
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 2</span><p>使用 Node Stream 或 Web ReadableStream 做流式输出时，如果下游消费慢或上游生成快，如何处理背压（Backpressure）与内存水位？在中间层做转发时，哪些 Node API 或中间件会无意中把流缓冲成整块？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 3</span><p>当 Node 服务或框架运行在反代/边缘网关后方时，为什么会出现重定向 Location 变成 http://localhost:3000/... 或协议变成 http？Node 应用层和适配器应如何依赖并校验 Host、X-Forwarded-Host、X-Forwarded-Proto 等头信息，同时防范 Host Header 注入风险？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 4</span><p>多值响应头（如多个 Set-Cookie）、大小写不敏感的 Header 合并、以及针对静态资源、HTML、SSR 和 SSE 接口设置不同的 Cache-Control 响应头，在 Node 应用层有哪些常见坑点？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>

  <div class="topic">
    <h4>Node.js CLI 工具链与本地开发</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 5</span><p>CLI 在本地扫描构建产物并上传到服务端时，如何做文件哈希计算与增量 diff（只传变更文件）？面对成百上千个小文件，如何用并发池限制同时上传的请求数，避免打爆本地文件描述符（EMFILE）或网络 socket？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 6</span><p>网络抖动导致部分文件上传失败时，CLI 如何设计指数退避重试与断点续传/幂等上传？全部文件上传完成后，如何调用发布接口实现“全量就绪后再切换生效版本”，避免半成品上线？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 7</span><p>CLI 启动本地开发服务时，如何读取适配器生成的路由表与构建产物，在本地 Node 进程中模拟静态资源兜底、动态函数调用以及 Preview/Production 环境变量隔离？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 8</span><p>在 macOS / Linux / Windows 下处理路径分隔符（path.posix vs path.win32）、子进程执行（child_process.spawn / execFile 的信号透传与退出码处理）、本地凭证存储（Token/登录态）以及终端进度/错误输出，有哪些实践要点？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>

  <div class="topic">
    <h4>构建流水线、框架适配器与产物转换</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 9</span><p>针对 Next.js、Nuxt、Astro 等不同框架的构建输出，Node 适配器如何解析各自的路由清单、静态目录与服务端入口，统一转换成平台标准的“静态资源 + 函数 + 路由表”？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 10</span><p>当框架或用户代码依赖 Node 内置模块（如 fs、path、Buffer、AsyncLocalStorage）或 Node HTTP 对象时，适配器/运行时封装层如何做兼容转换，以及遇到不兼容 API 时如何在构建期或运行期给出明确报错？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 11</span><p>在 Node 编排层执行依赖安装（npm/pnpm/yarn Lockfile 识别）、构建脚本、产物校验与打包时，如何利用构建缓存加速、捕获子进程 stderr/stdout 异常，并在构建超时或失败时安全清理临时目录？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
  </div>

  <div class="topic">
    <h4>服务稳定性、配置管理与工程治理</h4>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 12</span><p>Preview 与 Production 环境的环境变量如何在构建期和运行期做隔离与注入？敏感 Key 在日志打印、错误堆栈或调试接口中如何做脱敏，防止泄露？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 13</span><p>在 Node.js 应用中，uncaughtException、unhandledRejection 以及异步请求中的异常如何捕获与上报？收到 SIGTERM / SIGINT 时，如何停止接收新请求、等待进行中的请求或流收尾后再退出？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
</div>
    <div class="qa">
  <div class="card card-q"><span class="tag">后端 14</span><p>在网关/函数调用/构建任务链路中，如何透传 Request ID / Trace ID，输出结构化 JSON 日志，并将构建失败、路由不匹配、函数报错等关键事件转化为可检索的监控指标与告警？</p></div>
  <div class="card card-a"><span class="tag">答案</span><p class="empty">待写</p></div>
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
