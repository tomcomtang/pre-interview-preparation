---
title: "Vercel CLI：面试总结"
date: "2026-12-14"
---

<style>
  article section > h2 {
    margin: 2rem 0 0.85rem;
    padding-bottom: 0.4rem;
    border-bottom: 1px solid #e5e7eb;
    font-size: 1.28rem;
    line-height: 1.35;
  }

  article section > h3 {
    margin: 1.6rem 0 0.7rem;
    font-size: 1.05rem;
    line-height: 1.4;
  }

  article section > h4 {
    margin: 1.45rem 0 0.65rem;
    font-size: 1.02rem;
    line-height: 1.4;
  }

  article section > h5 {
    margin: 1.15rem 0 0.55rem;
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: #6b7280;
  }

  article section code {
    font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    font-size: 0.86em;
    background: #f3f4f6;
    padding: 0.08em 0.34em;
    border-radius: 5px;
    overflow-wrap: anywhere;
  }

  .lead,
  .step,
  .hl {
    box-sizing: border-box;
  }

  .lead {
    margin: 0 0 12px;
    padding: 12px 14px;
    border: 1px solid #dbe4f0;
    border-radius: 12px;
    background: #f8fafc;
    line-height: 1.7;
    color: #1f2937;
  }

  .steps,
  .highlights {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .step,
  .hl {
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    background: #fff;
  }

  .step {
    display: grid;
    grid-template-columns: 32px 1fr;
    gap: 0 12px;
    padding: 12px 14px;
    border-left-width: 4px;
  }

  .step.plain {
    display: block;
  }

  .pair {
    width: 100%;
    margin-top: 8px;
    border-collapse: collapse;
    font-size: 15px;
  }

  .pair th,
  .pair td {
    padding: 8px 10px;
    border-bottom: 1px solid #e5e7eb;
    text-align: left;
    vertical-align: top;
    line-height: 1.6;
    color: #1f2937;
  }

  .pair th {
    color: #6b7280;
    font-size: 12px;
    font-weight: 700;
  }

  .pair tr:last-child td { border-bottom: 0; }

  .step.local { border-left-color: #64748b; }
  .step.net { border-left-color: #2563eb; }
  .step.poll { border-left-color: #d97706; }

  .step .n {
    width: 28px;
    height: 28px;
    border-radius: 999px;
    display: grid;
    place-items: center;
    font-size: 13px;
    font-weight: 700;
    color: #fff;
    background: #334155;
  }

  .step.net .n { background: #1d4ed8; }
  .step.poll .n { background: #b45309; }

  .step .body,
  .hl .body {
    min-width: 0;
  }

  .step h5,
  .hl h5 {
    margin: 0;
    font-size: 15px;
    line-height: 1.45;
    letter-spacing: 0;
    text-transform: none;
    color: #111827;
  }

  .phase {
    display: inline-block;
    margin-left: 8px;
    padding: 1px 7px;
    border-radius: 999px;
    font-size: 11px;
    font-weight: 700;
    vertical-align: 1px;
    color: #475569;
    background: #f1f5f9;
  }

  .step.net .phase { color: #1e40af; background: #dbeafe; }
  .step.poll .phase { color: #9a3412; background: #ffedd5; }

  .step p,
  .hl p,
  .lead {
    font-size: 15px;
  }

  .step p,
  .hl p {
    margin: 6px 0 0;
    line-height: 1.7;
    color: #1f2937;
  }

  .hl {
    padding: 12px 14px;
    background: #f7faf7;
    border-color: #d7eadb;
  }

  .hl h5 { color: #14532d; }

  .sample {
    margin: 0 0 12px;
    padding: 12px 14px;
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    background: #fff;
  }

  .sample p,
  .step li,
  .hl li,
  .step .follow {
    font-size: 15px;
    line-height: 1.7;
    color: #1f2937;
  }

  .sample p { margin: 12px 0 8px; }
  .sample p:first-child { margin-top: 0; }

  .tree {
    margin: 0;
    padding: 10px 12px;
    overflow-x: auto;
    border-radius: 10px;
    background: #f3f6f4;
    color: #111827;
    font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    font-size: 13px;
    line-height: 1.55;
    white-space: pre;
  }

  .step ul,
  .hl ul {
    margin: 8px 0 0;
    padding-left: 1.15rem;
  }

  .step li,
  .hl li { margin: 0.28rem 0; }
  .step .k {
    margin: 12px 0 0;
    font-size: 15px;
    font-weight: 700;
    line-height: 1.45;
    color: #111827;
  }

  .step ol,
  .hl ol {
    margin: 8px 0 0;
    padding-left: 1.15rem;
  }

  .step ol li,
  .hl ol li { margin: 0.35rem 0; }
  .step .follow,
  .hl .follow { margin: 8px 0 0; }
  .step .tree { margin-top: 8px; }

  @media (min-width: 720px) {
    .step p,
    .hl p,
    .lead,
    .sample p,
    .step li,
    .hl li,
    .step .follow { font-size: 16px; }
    .tree { font-size: 14px; }
  }

  article section > h2,
  article section > h3,
  article section > h4,
  article section > h5,
  article section > h6 {
    scroll-margin-top: var(--jump-offset, 192px);
  }

  .jump {
    position: sticky;
    top: 0;
    z-index: 20;
    margin: 0 0 18px;
    padding: 8px 10px 4px;
    background: rgba(255, 255, 255, 0.94);
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    box-shadow: 0 8px 18px rgba(15, 23, 42, 0.06);
    backdrop-filter: blur(8px);
  }

  .jump-row {
    display: flex;
    align-items: center;
    gap: 6px;
    overflow-x: auto;
    padding: 2px 0 6px;
  }

  .jump-row.wrap {
    flex-wrap: wrap;
    overflow: visible;
  }

  .jump-label {
    position: sticky;
    left: 0;
    flex: 0 0 auto;
    padding-right: 4px;
    background: rgba(255, 255, 255, 0.94);
    font-size: 12px;
    font-weight: 700;
    color: #6b7280;
  }

  .jump-chip {
    flex: 0 0 auto;
    padding: 3px 9px;
    border: 1px solid #e5e7eb;
    border-radius: 999px;
    background: #f8fafc;
    color: #1f2937;
    font-size: 13px;
    line-height: 1.45;
    text-decoration: none;
  }

  .jump-chip.is-on {
    background: #1d4ed8;
    border-color: #1d4ed8;
    color: #fff;
  }

  .jump-chip.module {
    background: #f0fdf4;
    border-color: #86efac;
    color: #166534;
    font-weight: 700;
  }

  .jump-chip.module.is-on {
    background: #15803d;
    border-color: #15803d;
    color: #fff;
  }
</style>

## 1. 部署与开发

### 账号

#### login

##### 流程

<ol class="steps">
<li class="step plain"><div class="body"><h5>第 1 步：发起登录</h5><p>你在终端执行 <code>vercel login</code>。CLI 进入登录流程，目标是拿到能代表你 Vercel 账号的凭证。</p></div></li>
<li class="step plain"><div class="body"><h5>第 2 步：向 Vercel 申请「这一次登录」</h5><p>CLI 向 Vercel 发 HTTP 请求，申请完成本次登录所需的材料。</p><p class="follow">Vercel 返回：</p><ul><li>给机器用的码 —— CLI 后面用来询问「批了没」</li><li>给人用的短码 + 网页链接 —— 你去浏览器完成登录和批准</li><li>过期时间、建议多久问一次 —— 这组材料有时效</li></ul><p class="follow">此时登录尚未完成，只是终端和网页侧的「配对」已经建好。</p></div></li>
<li class="step plain"><div class="body"><h5>第 3 步：浏览器里证明身份并批准</h5><p>你打开终端打印的链接（本机常会自动打开浏览器）。</p><p class="follow">在网页上：</p><ol><li>若尚未登录 Vercel → 先登录账号</li><li>确认并批准这次 CLI 登录</li></ol><p class="follow">短码通常已包含在完整链接里，用来把「浏览器这次操作」和「终端那次请求」对上号；页面也可能让你再确认一下。</p><p class="follow">密码、SSO 等都在网页完成；终端只负责等待。</p></div></li>
<li class="step plain"><div class="body"><h5>第 4 步：CLI 轮询结果</h5><p>CLI 拿着「给机器用的码」，按间隔向 Vercel 询问：用户批准了吗？</p><ul><li>还没批 → 继续等、再问</li><li>问太勤 / 网络超时 → 放慢再问</li><li>拒绝或过期 → 登录失败</li><li>已批准 → 进入发令牌</li></ul><p class="follow">网页不会主动推给终端，所以是 CLI 主动轮询。</p></div></li>
<li class="step plain"><div class="body"><h5>第 5 步：拿到正式令牌</h5><p>批准成功后，Vercel 把凭证发给 CLI：</p><ul><li>访问令牌 —— 短命，之后调 API 时带上，证明是你</li><li>刷新令牌 —— 更长命，访问令牌过期后用来换新的，一般不用再开浏览器</li><li>访问令牌过期时间 —— 告诉 CLI 何时该刷新</li></ul><p class="follow">身份已确认，凭证已拿到，但还只在内存里。</p></div></li>
<li class="step plain"><div class="body"><h5>第 6 步：存本机并定默认范围</h5><p>CLI 把令牌持久化到本机全局配置，并处理当前团队：</p><ul><li>以前选过的团队若还能进 → 继续用</li><li>进不去 → 改用账号默认团队（或个人账号）</li><li>以前没选过 → 按账号默认团队设置</li></ul><p class="follow">然后提示登录成功。<code>vercel login</code> 到此结束。</p></div></li>
</ol>

<div class="hl"><h5>一条线概括</h5><pre class="tree">发起登录
  → CLI 向 Vercel 申请本次登录配对
  → 你打开链接，在浏览器登录并批准
  → CLI 轮询「批了没」
  → 拿到访问令牌 + 刷新令牌
  → 存到本机，设好当前团队
  → 登录完成</pre><p class="follow">之后日常命令带访问令牌调 API；过期则用刷新令牌静默续期，一般不必再跑一遍 <code>login</code>。</p></div>

#### link

##### 流程

<p class="lead">主动敲 <code>vercel link</code> 时的逻辑流程。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>第 1 步：确定要绑定哪个本地目录</h5><p>一般是当前目录（也可用 <code>--cwd</code>）。</p><p class="follow">这一步只是定「本地这一侧」是谁。</p></div></li>
<li class="step plain"><div class="body"><h5>第 2 步：准备重新建立绑定</h5><p><code>vercel link</code> 会按「重新 link」来做：清掉目录里旧的项目绑定信息（<code>.vercel</code> 里那份项目指向），再走一遍选择流程。</p><p class="follow">（所以它不是「已经 link 过就什么都不干」，而是让你重新确认绑谁。）</p></div></li>
<li class="step plain"><div class="body"><h5>第 3 步：选团队 / 账号范围（Org）</h5><p>问你：这个项目挂在哪个 team（或个人账号）下？</p><ul><li>交互模式：让你选</li><li><code>--yes</code> / 非交互：尽量用已有 scope、唯一可选 team，或命令行上的 <code>--scope</code> / <code>--team</code></li><li>若环境变量已经钉死了 <code>VERCEL_ORG_ID</code> + <code>VERCEL_PROJECT_ID</code>：直接认这一对，不改本地文件也能当作已对齐</li></ul></div></li>
<li class="step plain"><div class="body"><h5>第 4 步：选「已有项目」还是「新建项目」</h5><p>在选定的 team 下：</p><p class="k">A. 绑到已有项目</p><ul><li>可按名字 / 列表选</li><li>若本地是 Git 仓库，还会按仓库信息推荐可能已关联过的项目</li><li>选定后 → 进入第 5 步写本地绑定</li></ul><p class="k">B. 新建项目</p><p class="follow">要先帮你把「这个项目长什么样」定清楚，再在云端创建，大致包括：</p><ol><li>Root Directory（尤其 monorepo / 根目录检测不到框架时）</li><li>框架与构建设置（检测 Next 等，或 Other；也可参考本地 <code>vercel.json</code>）</li><li>可能问是否用 Services 这类布局</li><li>云端 Create Project</li><li>再进入第 5 步写本地绑定</li><li>若检测到 Git remote，可能问：要不要把仓库连上，实现 push 自动部署（默认偏谨慎，不一定自动连）</li></ol></div></li>
<li class="step plain"><div class="body"><h5>第 5 步：把绑定写到本地</h5><p>在目录下写入（核心是）<code>.vercel/project.json</code> 一类信息，记下：</p><ul><li>云端 project id</li><li>所属 org / team id</li></ul><p class="follow">之后 CLI 读这份文件就知道「本地目录 ↔ 云端项目」。</p><p class="follow">一般不要把 <code>.vercel</code> 提交进 Git（里面是本机/账号相关绑定）。</p></div></li>
<li class="step plain"><div class="body"><h5>第 6 步：link 收尾还会做的两件小事</h5><p>主动 <code>vercel link</code> 成功后通常还会：</p><ol><li>若涉及实验性 Services 迁移，可能再提示一下</li><li>刷新本地 <code>.env.local</code> 里的 <code>VERCEL_OIDC_TOKEN</code>（方便本地调需要 OIDC 的能力）；失败只警告，不影响「已经 link 成功」</li></ol><p class="follow">注意：普通 <code>vercel link</code> 不会完整帮你拉全套 development 环境变量；要环境变量通常另跑 <code>vercel pull</code> / <code>vercel env pull</code>。</p></div></li>
</ol>

<div class="hl"><h5>一条线概括</h5><pre class="tree">选本地目录
  → 清掉旧绑定（重新 link）
  → 选 team / 账号
  → 选已有项目，或：定 root/框架 → 云端新建项目（可选连 Git）
  → 写入 .vercel（本地记住 project + org）
  → （可选）刷 OIDC token
  → 绑定完成</pre></div>

<div class="hl"><h5>和别的命令的关系（面试一句话）</h5><table class="pair"><thead><tr><th>概念</th><th>含义</th></tr></thead><tbody><tr><td><code>login</code></td><td>你是谁（账号令牌）</td></tr><tr><td><code>link</code></td><td>这个目录对应哪个云端项目</td></tr><tr><td><code>pull</code> / <code>env</code></td><td>把该项目的配置/环境变量拉下来</td></tr><tr><td><code>dev</code> / <code>deploy</code></td><td>在已 link（或临时 ensure link）的前提下本地跑或上云</td></tr></tbody></table><p class="follow">很多命令内部会调同一套「确保已 link」逻辑：没有绑定就引导你走类似流程；你显式敲 <code>vercel link</code>，就是主动、完整地做这一次绑定。</p></div>

#### pull

##### 在干什么

<p class="lead">从已绑定的云端项目，把两样东西拉到本地 <code>.vercel</code> 目录：</p>
<ol>
<li>指定环境的环境变量</li>
<li>项目设置（框架、<code>build</code> / <code>dev</code> / <code>install</code> 命令、<code>rootDirectory</code> 等）</li>
</ol>
<p class="follow">目的：让本地的 <code>dev</code> / <code>build</code> 等尽量对齐云端「这个项目在某个环境下的配置」。</p>

##### 流程

<ol class="steps">
<li class="step plain"><div class="body"><h5>第 1 步：确定拉取范围</h5><ul><li>目录：当前目录，或你指定的项目路径</li><li>环境：默认 <code>development</code>；可用 <code>--environment</code> 指定 <code>preview</code> / <code>production</code> 等</li><li>分支（可选）：<code>--git-branch=xxx</code> 时，会带上该 Preview 分支上的变量覆盖</li><li><code>--yes</code>：少提问，适合脚本</li></ul></div></li>
<li class="step plain"><div class="body"><h5>第 2 步：确保本地已 link</h5><p>若还没绑到云端项目，会先走类似 <code>link</code> 的流程（选 team / 项目等）。</p><p class="follow">已经 link 过则直接用现有绑定。</p><p class="follow">有 <code>--project</code> 时按指定项目解析；找不到就失败，不会随便新建。</p><p class="follow">定好之后：知道「拉谁的配置」——哪个 org、哪个 project。</p></div></li>
<li class="step plain"><div class="body"><h5>第 3 步：拉取环境变量</h5><p>向云端请求该项目在目标环境下的环境变量（可含分支覆盖）。</p><p class="follow">写入本地：<code>.vercel/.env.{environment}.local</code></p><p class="follow">例如默认是 <code>.vercel/.env.development.local</code></p><p class="follow">注意：这是 <code>.vercel</code> 目录里的 env 文件，不是项目根目录的 <code>.env.local</code>。根目录 <code>.env.local</code> 一般由 <code>vercel env pull</code> 负责。</p><p class="follow">拉取时还会处理：</p><ul><li>文件已存在 → 可能确认是否覆盖（<code>--yes</code> 可跳过）</li><li>敏感变量：云端可能不把明文给你 → 占位符，或尽量保留你本地已有的真实值</li><li>云端没有、本地多出来的键 → 可保留</li><li>顺带可能带上 / 更新与平台相关的 token（如 OIDC）</li></ul></div></li>
<li class="step plain"><div class="body"><h5>第 4 步：下载并写入项目设置</h5><p>把云端项目的设置写进 <code>.vercel/project.json</code>。</p><p class="follow">里面大致包括：<code>framework</code>、<code>build</code> / <code>dev</code> / <code>install</code> 命令、<code>outputDirectory</code>、<code>rootDirectory</code>、Node 版本等。</p><p class="follow">这些是本地 <code>vercel build</code> / <code>vercel dev</code> 对齐云端构建行为时要用的「项目侧配置快照」。</p></div></li>
<li class="step plain"><div class="body"><h5>第 5 步：结束</h5><p>终端提示环境变量和 project settings 已下载。</p><p class="follow"><code>vercel pull</code> 到此完成。</p></div></li>
</ol>

<div class="hl"><h5>一条线概括</h5><pre class="tree">定目录 + 环境（默认 development）
  → 确保已 link 到云端项目
  → 拉该环境的环境变量 → 写入 .vercel/.env.&lt;environment&gt;.local
  → 拉项目设置 → 写入 .vercel/project.json
  → 完成</pre></div>

<div class="hl"><h5>和相近命令的区别（一句话）</h5><table class="pair"><thead><tr><th>命令</th><th>侧重点</th></tr></thead><tbody><tr><td><code>vercel link</code></td><td>建立「本地目录 ↔ 云端项目」关系</td></tr><tr><td><code>vercel pull</code></td><td>把该项目的 env + 项目设置拉进 <code>.vercel/</code></td></tr><tr><td><code>vercel env pull</code></td><td>主要把环境变量拉到根目录 <code>.env.local</code>（给框架本地读），不强调整包 project settings</td></tr></tbody></table><p class="follow">常见顺序：<code>login</code> → <code>link</code> → <code>pull</code> → <code>dev</code>。</p></div>

### 部署

#### deploy

##### 流程

<p class="lead">一次普通的 <code>vercel deploy</code> 不在本机构建。CLI 写好部署说明书，把源码按指纹交给 Vercel，由平台构建，再轮询到有明确结果。</p>

<ol class="steps">
<li class="step local"><span class="n">1</span><div class="body"><h5>进入部署命令 <span class="phase">本机</span></h5><p><code>vc.js</code> 加载 <code>index.ts</code>。只敲 <code>vercel</code> 时也当作 deploy。没有登录凭证就先登录。<code>vercel --version</code> 和 <code>vercel --help</code> 在入口就打印完退出。真正执行部署时，才加载部署这一个模块。</p></div></li>
<li class="step local"><span class="n">2</span><div class="body"><h5>确认部署到哪个项目 <span class="phase">本机</span></h5><p>读 <code>vercel.json</code>，用 <code>.vercel/project.json</code> 里的团队和项目 id。没链接过就先走链接。已经链接过时，id 和名字够用来开始扫描，完整项目信息另发请求，和后面的上传同时进行。</p></div></li>
<li class="step local"><span class="n">3</span><div class="body"><h5>在本地写好说明书 <span class="phase">本机</span></h5><p>收齐项目 id、生产还是预览、环境变量、区域、构建命令、Node 版本。命令行覆盖配置文件。<code>--env DEBUG</code> 这种只写了键的，从当前 shell 补值。旧字段 <code>scope</code>、<code>github</code>、<code>public</code> 会去掉。Git 的 commit、分支、工作区是否有未提交改动，在旁边计算，发请求时再放进 JSON。这时还没有文件列表，也不发请求。交出去的是两样东西：这份说明书，以及连接信息（登录 token、团队 id、本地目录路径）。</p></div></li>
<li class="step local"><span class="n">4</span><div class="body"><h5>本机扫描并计算指纹 <span class="phase">本机</span></h5><p>跳过 <code>node_modules</code>、<code>.git</code>、<code>.next</code>、<code>.env.local</code> 等。每个留下的文件算 SHA1，结果固定是 40 个十六进制字符。内容相同的文件共用一个指纹。超过约 2 GB 的文件按块读取、边读边算，不整份放进内存。这一步没有网络请求。</p></div></li>
<li class="step net"><span class="n">5</span><div class="body"><h5>第一次 POST /v13/deployments <span class="phase">平台</span></h5><p>带上说明书和指纹清单（路径、sha、大小），不带文件内容。平台按指纹查找：缺哪些就返回 <code>missing_files</code>，这次不创建部署。如果全部都有，这次就直接创建成功并返回部署 ID，后面的上传和第二次请求都跳过。</p></div></li>
<li class="step net"><span class="n">6</span><div class="body"><h5>POST /v2/files 上传缺失内容 <span class="phase">平台</span></h5><p>每个缺失文件单独上传。请求里只有登录 token、团队 id、指纹和字节，没有项目 id。文件先进入这个团队的文件库。同时上传最多 50 个。</p></div></li>
<li class="step net"><span class="n">7</span><div class="body"><h5>第二次 POST /v13/deployments <span class="phase">平台</span></h5><p>说明书和指纹清单与第一次相同。指纹都能对上，这次才创建部署，返回部署 ID（例如 <code>dpl_789</code>）和预览地址。状态通常还是排队或构建中。构建在平台上跑。</p></div></li>
<li class="step poll"><span class="n">8</span><div class="body"><h5>用部署 ID 轮询 <span class="phase">轮询</span></h5><p>反复 <code>GET /v13/deployments/dpl_789</code>。成功要同时满足构建完成（<code>READY</code>）和域名已经分配。构建出错、被取消或 Checks 没通过就停止，退出码是 1。询问间隔从大约 1 秒逐步放到 30 秒。<code>--no-wait</code> 拿到 ID 后不再轮询。</p></div></li>
</ol>

##### 技术亮点

<ul class="highlights">
<li class="hl"><h5>按内容指纹增量上传</h5><p>文件先算 SHA1，第一次请求只提交路径、指纹和大小。平台返回自己还没有的指纹，CLI 再只上传这些内容。没改过的文件指纹不变，字节不会再传。这和 Git 一样，是内容寻址：存储的键是内容，不是路径。</p></li>
<li class="hl"><h5>先入库，再绑定项目</h5><p><code>/v2/files</code> 不带项目 id，文件按「团队 + 指纹」存放，同一团队里相同内容只存一份。项目关系由第二次 <code>/v13/deployments</code> 建立：请求里同时有项目 id 和「路径 → 指纹」。第一次如果缺文件就拒绝创建，避免出现指向不存在内容的部署记录。</p></li>
<li class="hl"><h5>大文件流式处理，上传有并发上限</h5><p>超过约 2 GB 的文件边从磁盘读边 <code>digest.update()</code>，内存里只有当前这块和计算器状态。算指纹同时大约 100 个，上传同时最多 50 个。500 或断网会重试，因为指纹相同，重传的还是同一批字节。400 这一类会停掉并取消其他正在进行的上传。</p></li>
<li class="hl"><h5>能并行的准备工作不挡住上传</h5><p>Git 信息在参数检查时就算。已链接项目先用本地的项目 id 开始扫描，完整项目详情和上传同时请求。部署命令用到时才加载，<code>--version</code> 和 <code>--help</code> 更早返回。目的是按下回车之后尽快开始扫文件。</p></li>
<li class="hl"><h5>轮询会退让，也能被日志提前叫醒</h5><p>间隔从 1 秒放到 30 秒，避免长构建每秒打一次 API。构建日志里如果先出现「域名已分配」，轮询立刻停止。成功条件是构建完成并且域名已经切过来，因为这两件事不是同一时刻。</p></li>
</ul>

#### build

##### 流程

<p class="lead"><code>vercel build</code> 在本机把项目建成 <code>.vercel/output</code>。它不上传、不创建部署。之后的 <code>vercel deploy --prebuilt</code> 只上传这个目录，平台不再构建。</p>

<ol class="steps">
<li class="step local"><span class="n">1</span><div class="body"><h5>进入命令 <span class="phase">入口</span></h5><p>总入口加载 <code>vercel build</code>。用环境变量 <code>__VERCEL_BUILD_RUNNING</code> 防止构建脚本里再次调用 <code>vercel build</code>，避免套娃。</p></div></li>
<li class="step local"><span class="n">2</span><div class="body"><h5>决定按哪个环境构建 <span class="phase">环境</span></h5><p>默认是 preview。<code>--prod</code> 或 <code>--environment production</code> 才按生产环境构建。这个选择决定读哪一份环境变量，并写进产物，供之后的 <code>deploy --prebuilt</code> 核对。<code>--output</code> 可改产物目录，默认是 <code>.vercel/output</code>。<code>--deployment dpl_xxx</code> 表示环境变量从某一次已有部署上取。</p></div></li>
<li class="step net"><span class="n">3</span><div class="body"><h5>准备和线上一致的项目设置 <span class="phase">对齐</span></h5><p>读取 <code>.vercel/project.json</code> 里的框架、安装命令、构建命令和项目子目录。本地没有时，交互环境下会询问是否执行 <code>vercel pull</code>，把线上设置和对应环境的变量下载到 <code>.vercel/</code>。非交互环境没有 <code>--yes</code> 就直接失败。然后删除上一次的 <code>.vercel/output</code>，避免旧产物被下次部署带上。monorepo 里会把工作目录抬到仓库根，把真正要构建的应用记在 <code>rootDirectory</code>，这样依赖安装和云端看到的目录结构一致。</p></div></li>
<li class="step net"><span class="n">4</span><div class="body"><h5>把环境变量放进本次构建进程 <span class="phase">对齐</span></h5><p>读取 <code>.vercel/.env.preview.local</code> 或 <code>.vercel/.env.production.local</code>，写入 <code>process.env</code>，让 <code>next build</code> 这类命令能读到。使用 <code>--deployment</code> 时改为向接口拉取那次部署的构建变量。同时设置 <code>VERCEL=1</code> 和 <code>NOW_BUILDER=1</code>，让框架走 Vercel 的构建逻辑。构建结束后从进程里删掉这些临时变量，磁盘上的 env 文件保留。</p></div></li>
<li class="step net"><span class="n">5</span><div class="body"><h5>让配置能够编译 <span class="phase">对齐</span></h5><p>项目使用 <code>vercel.ts</code> 这类需要编译的配置时，先安装依赖，再编译成 JSON。然后读取 <code>package.json</code> 和配置并校验。<code>builds</code> 和 <code>functions</code> 不能同时出现。本地配置里的构建命令、框架会覆盖项目设置里的同名字段。</p></div></li>
<li class="step poll"><span class="n">6</span><div class="body"><h5>识别框架并选择 Builder <span class="phase">构建</span></h5><p>查看依赖和目录结构，判断是 Next.js、静态站点还是 Node 服务，再加载对应的 Builder（如 <code>@vercel/next</code>、<code>@vercel/static-build</code>、<code>@vercel/node</code>）。认不出就用 <code>@vercel/static</code>，把文件原样输出。手写了 <code>builds</code> 时则按配置执行，项目设置里的构建命令这次不再生效。</p></div></li>
<li class="step poll"><span class="n">7</span><div class="body"><h5>执行 Builder，写出 .vercel/output <span class="phase">构建</span></h5><p>每个入口调用 Builder 的 <code>build()</code>。静态文件写入 <code>static/</code>，函数写入 <code>functions/&lt;路径&gt;.func/</code>。多个入口可以并发，并发时放在子进程里跑，避免共用同一个 <code>process.env</code>。全部完成后合成 <code>config.json</code>，version 固定为 3。另写 <code>builds.json</code>，记录目标环境、CLI 版本和检测到的框架，供上传时核对。</p></div></li>
<li class="step poll"><span class="n">8</span><div class="body"><h5>结束 <span class="phase">构建</span></h5><p>成功则打印产物目录，退出码为 0。失败则退出码为 1，并把错误写入 <code>builds.json</code>。随后的 <code>deploy --prebuilt</code> 读到这个错误会拒绝上传。</p></div></li>
</ol>

##### 技术亮点

<ul class="highlights">
<li class="hl"><h5>本机构建和云端构建共用一套产物格式</h5><p>不同框架的结果都写成 <code>.vercel/output</code>：<code>config.json</code> 的版本固定为 3，静态文件和函数分开放。<code>vercel deploy --prebuilt</code> 只上传这个目录。构建目标环境记在 <code>builds.json</code> 里，和上传时的环境不一致就拒绝。失败时也会留下带错误信息的 <code>builds.json</code>，避免半成品被当成成功产物部署。构建和发布因此可以拆开：CI 先构建、再测试，通过之后才部署。</p></li>
<li class="hl"><h5>零配置选择 Builder</h5><p>项目不必声明用哪个编译器。CLI 根据 <code>package.json</code> 和目录判断框架，再加载对应的 Builder。每个 Builder 都实现同一个 <code>build()</code>，返回静态文件和函数。上层流程不关心具体框架，框架差异封装在各自的适配器里。</p></li>
<li class="hl"><h5>并发构建放进独立进程</h5><p>可以隔离的 Builder 在子进程中执行，日志按行加前缀，单个崩溃不影响主进程。并发构建如果只能留在当前进程，会直接失败，因为它们共用一个 <code>process.env</code>，后一个会改掉前一个的变量。即使某个构建抛错，已经启动的子进程也会被关掉。</p></li>
<li class="hl"><h5>monorepo 区分仓库根和项目目录</h5><p>依赖安装发生在仓库根，要部署的应用可能在 <code>apps/web</code>。CLI 把工作目录设为仓库根，把应用目录记为 <code>rootDirectory</code>。配置编译前的那次安装会记在对应的 <code>package.json</code> 上，仓库里其他子项目不会被误标成已经安装过。</p></li>
<li class="hl"><h5>本地设置与线上对齐，并说清做不到的部分</h5><p>缺少项目设置时先 pull，使框架、构建命令和环境变量与 Vercel 上保存的一致，并用 <code>VERCEL=1</code> 让框架走 Vercel 的构建分支。部署 URL 这类只有云端构建机才会注入的系统变量，本地默认没有，需要 <code>--deployment</code> 向某一次已有部署去取。</p></li>
</ul>

#### bisect

##### 流程

<p class="lead"><code>vercel bisect</code> 在两次已知部署之间做二分查找，找出第一次变坏的那次。它不构建、不上传，只查看已经成功的部署。</p>

<div class="sample">
<p>以结账页为例。时间从老到新：</p>
<pre class="tree">shop-good  3月1日  正常
A          3月2日
B          3月3日
C          3月5日
D          3月6日
E          3月7日
F          3月8日
shop-bad   3月9日  报错</pre>
<p>命令是：</p>
<pre class="tree">vercel bisect \
  --bad https://shop-bad.vercel.app/checkout \
  --good https://shop-good.vercel.app/checkout</pre>
</div>

<ol class="steps">
<li class="step local"><span class="n">1</span><div class="body"><h5>解析参数 <span class="phase">入口</span></h5><p>读取 <code>--bad</code>、<code>--good</code>、<code>--path</code>、<code>--run</code>、<code>--open</code>。没写 good 或 bad 时，在终端里询问。解析失败退出码为 2。</p></div></li>
<li class="step local"><span class="n">2</span><div class="body"><h5>拆开域名和路径 <span class="phase">入口</span></h5><p>主机名用来查询是哪一次部署，路径用来每次实际打开的页面。上面的例子里，域名是 <code>shop-bad.vercel.app</code>，路径是 <code>/checkout</code>。同时写了地址里的路径和 <code>--path</code> 时，以 <code>--path</code> 为准。两边都没有路径时，再询问子路径。每次测试的地址都是 <code>https://&lt;该次部署的域名&gt;&lt;路径&gt;</code>。</p></div></li>
<li class="step net"><span class="n">3</span><div class="body"><h5>查出这两次部署并校验 <span class="phase">校验</span></h5><p>按顺序查询，因为查询过程中可能要登录。必须属于同一个项目、同一种环境（不能一个生产、一个预览），地址不能相同，而且 good 必须比 bad 更早。任何一条不满足就退出。</p></div></li>
<li class="step net"><span class="n">4</span><div class="body"><h5>拉出中间的成功部署 <span class="phase">名单</span></h5><p>请求该项目中、环境与 bad 相同、状态为 <code>READY</code>、创建时间不晚于 bad 的部署。接口按从新到旧分页返回。翻到 good 就停止，并且不把 good 放进待测名单。失败和仍在构建的部署不参与。例子里得到：</p><pre class="tree">[shop-bad, F, E, D, C, B, A]</pre><p class="follow">已知有问题的 shop-bad 先拿掉，并暂时记为「第一次变坏的部署」。剩下 <code>[F, E, D, C, B, A]</code>。</p></div></li>
<li class="step poll"><span class="n">5</span><div class="body"><h5>每次测试正中间的一次 <span class="phase">测试</span></h5><p>6 个部署时，中间是 C。终端打印测试 URL、时间和 commit。然后判断好坏：</p><ul><li>手动：按 g 表示好，b 表示坏，s 表示跳过。<code>--open</code> 会用浏览器打开。</li><li>自动：<code>--run ./test.sh</code> 执行脚本，并传入完整 URL。退出码 0 算好，125 算跳过，其他算坏。脚本文件不存在则整个命令结束。</li></ul></div></li>
<li class="step poll"><span class="n">6</span><div class="body"><h5>按结果缩小一半 <span class="phase">缩小</span></h5><ul><li>C 是好的：问题出在更新的一半，剩下 <code>[F, E, D]</code>。</li><li>C 是坏的：第一次变坏就是 C，或还在更老的一半，剩下 <code>[B, A]</code>，并把「第一次变坏」改记为 C。</li><li>跳过：只删掉 C，两边都保留。</li></ul><p class="follow">下一轮继续取新名单的正中间。若 C 是好的、接着 E 也是好的，最后测到 F 是坏的，更老的一半已经空了，「第一次变坏」就是 F。</p></div></li>
<li class="step poll"><span class="n">7</span><div class="body"><h5>打印结果 <span class="phase">结果</span></h5><p>名单空了之后，输出第一次变坏的部署 URL、时间、commit（有的话）和 Inspect 链接，退出码为 0。例子里的结论是：3 月 7 日的 E 还正常，3 月 8 日的 F 第一次变坏。</p></div></li>
</ol>

##### 技术亮点

<ul class="highlights">
<li class="hl"><h5>找的是第一次变坏的部署，不是任意一次坏部署</h5><p>名单按从新到旧排列。某一次还是好的，只保留比它更新的一半。某一次已经坏了，就记住它，只保留比它更老的一半。循环结束时留下的那次，本身是坏的，而更老、仍在区间里的部署都已经判为好的。</p></li>
<li class="hl"><h5>测试次数随部署数量按对数增长</h5><p>中间有 6 次部署时大约测 2 到 3 次，而不是 6 次。拉取历史时翻到 good 那一页就停止，不会把项目从创建至今的部署全部取下来。</p></li>
<li class="hl"><h5>自动判断沿用 Git bisect 的退出码</h5><p><code>--run</code> 的脚本收到要测的 URL。退出码 0 算好，125 算跳过，其他算坏。跳过只删除这一次，不缩小左右任何一边，一次打不开的页面不会把搜索带偏。</p></li>
<li class="hl"><h5>只比较同一种环境下已经成功的部署</h5><p>名单只收 <code>READY</code>，生产和预览不能混在一条时间线上。域名用来定位部署，路径才是每次真正打开的页面。结果里如果有 GitHub、GitLab 或 Bitbucket 的 commit，会一并打印，从而从「哪一次部署坏了」接到「哪一次提交改坏的」。</p></li>
</ul>

### 本地开发

#### dev

##### 概览

<p class="lead"><code>vercel dev</code> 在本机搭起一套贴近线上的 Vercel 运行环境：以本地主端口为统一入口，按项目配置把流量分给框架开发服务器（如 <code>next dev</code>）、Serverless 函数或静态资源，并在请求路径上执行与线上一致的 middleware 与路由规则。与此同时，它还会拉起本机版的 Queues、Runtime Cache、Schedules，并维护 OIDC 等开发环境凭证，让异步任务、缓存读写和定时触发也能在不部署的情况下被真实调用。文件变更会被持续监听并反映到匹配与构建结果上，从而把「改代码 → 本地验证 → 行为接近生产」收成一条可调试的开发闭环。</p>

##### 流程

###### 1. CLI 入口与参数校验

<p class="lead">目标：确认这次调用合法，把参数整理好，再交给真正的 dev 逻辑。</p>
<p class="follow">主文件：<code>packages/cli/src/commands/dev/index.ts</code>（前面由 <code>index.ts</code> 的 <code>case 'dev'</code> 动态加载进来）。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>进到 dev 模块</h5><p>总入口认出子命令是 dev，加载本模块的 <code>main(client)</code>。若带了 <code>--local</code> / <code>-L</code>，顶层会允许不登录也跑。</p></div></li>
<li class="step plain"><div class="body"><h5>遥测 + 防递归</h5><p>建好 <code>DevTelemetryClient</code> 和错误上报。然后用环境变量挡套娃：</p><pre class="tree">if (process.env.__VERCEL_DEV_RUNNING) {
  // 报错：递归调用
  return 1;
}
process.env.__VERCEL_DEV_RUNNING = '1';</pre><p class="follow">第一次进来设标记；若 <code>npm run dev</code> 里又调了 <code>vercel dev</code>，第二次会撞上标记直接退出。</p></div></li>
<li class="step plain"><div class="body"><h5>解析参数</h5><p>按 <code>command.ts</code> 里定义的选项解析：<code>--listen</code>、<code>--local</code>、三个资源端口、<code>--tunnel</code>、<code>--yes</code>、<code>--project</code>、可选目录等。解析失败 exit 2。旧别名 <code>develop</code> 只警告。</p><p class="follow"><code>--help</code> 则打印帮助并 return 0，不往下走。</p></div></li>
<li class="step plain"><div class="body"><h5>废弃选项兼容</h5><pre class="tree">// --confirm → --yes
// --port    → --listen</pre><p class="follow">警告用户用新名字，后面逻辑只认新 flag。</p></div></li>
<li class="step plain"><div class="body"><h5>--tunnel 校验</h5><ul><li>账号必须是有权限的内部 cohort，否则 fatal</li><li>若写了 <code>--tunnel=名字</code>，名字必须是合法 DNS 标签（只认带 <code>=</code> 的写法；空格形式会当成目录）</li></ul></div></li>
<li class="step plain"><div class="body"><h5>读配置 + 第二道防递归</h5><p>目录 = 参数或 cwd。<code>readConfig(dir)</code> 读项目配置，失败则退出。</p><p class="follow">若没有配置或没有显式 <code>builds</code>，再读 <code>package.json</code> 的 <code>scripts.dev</code>：若匹配「又调用了 now/vercel dev」，同样当递归拒绝。有显式 <code>builds</code> 时跳过这道检查。</p><p class="follow">位置参数最多一个目录，多了报错。</p></div></li>
<li class="step plain"><div class="body"><h5>交给下一步</h5><p>把整理后的 flags、目录参数、已读 <code>vercelConfig</code>、<code>telemetry</code> 传给 <code>dev()</code>。外面 catch：开发命令退出、服务启动失败、DNS 找不到等分类处理。</p><p class="follow">关键交接：</p><pre class="tree">return await dev(client, {
  ...parsedArgs.flags,
  '--tunnel': tunnelLabel ?? parsedArgs.flags['--tunnel'],
}, args, telemetry, vercelConfig);</pre></div></li>
</ol>

###### 2. 解析项目上下文

<p class="lead">这一步发生在 <code>dev.ts</code> 里。此时还没有真正起主站、也没有起队列/缓存/定时器。</p>
<p class="follow">CLI 在做的事可以概括成一句话：先搞清楚「在哪个目录、连哪个项目、环境变量从哪来、单应用还是多服务、要不要开隧道/加锁」，把上下文备齐，下一步才能创建 <code>DevServer</code>。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>2.1 定目录、定端口</h5><p>用户可能写了 <code>vercel dev ./apps/web</code>，也可能啥目录都不写。</p><p class="k">目录</p><ul><li>有参数就用参数，没有就用当前目录 <code>.</code></li><li>先变成绝对路径，再做一次「项目根」归一（避免你站在子目录里时路径别扭）</li></ul><p class="k">主站监听</p><ul><li><code>--listen</code> 默认相当于 3000</li><li>后面主 HTTP 服务会绑在这个地址上（这一步只是先解析好，还没 listen）</li></ul><p class="k">三个资源端口（可选）</p><ul><li><code>--queue-port</code>：本地队列</li><li><code>--runtime-cache-port</code>：本地运行时缓存</li><li><code>--schedules-port</code>：本地定时任务</li><li>必须是合法整数；彼此不能相同，否则直接报错（避免三个服务抢同一个口）</li></ul><p class="follow">可以想成：先把「门牌号」和「三个后勤仓库的门牌号」填好，仓库还没开门。</p></div></li>
<li class="step plain"><div class="body"><h5>2.2 项目有没有 Link 到 Vercel</h5><p>调用「查本地是否已绑定云端项目」。结果决定环境变量和设置从哪来。</p><p class="k">情况 A：没绑定 + 用了 --local</p><p class="follow">态度是：你明确说了要纯本地。</p><ul><li>打印警告：不会从 Vercel 拉环境变量</li><li>项目设置主要靠本地配置</li><li>不中断，继续往下走</li></ul><p class="follow">适合：随手开个目录试试、或不想登录/绑定。</p><p class="k">情况 B：没绑定 + 指定了 --project，但找不到</p><p class="follow">你点名了项目，但对不上，就打印找不到项目的错误，然后退出。</p><p class="k">情况 C：没绑定 + 普通模式（没 --local）</p><p class="follow">尽量让你先绑定：走交互式 <code>setupAndLink</code>（可用 <code>--yes</code> 少问几句）。</p><ul><li>绑定成功，变成「已 link」，继续</li><li>用户取消问答，安静退出（不算崩溃）</li></ul><p class="k">情况 D：link 过程出错</p><p class="follow">例如无头环境（CI/自动化）需要确认却没加 <code>--yes</code>，就提示你加 <code>--yes</code>，按错误码退出。</p><p class="k">情况 E：已经绑定过（最常见）</p><p class="follow">进入下一小节，拉云端信息和环境变量。</p></div></li>
<li class="step plain"><div class="body"><h5>2.3 已 Link：校准目录 + 拉环境变量</h5><p>绑定成功后，要解决 monorepo / 子目录带来的路径问题，并拉取开发环境变量。</p><p class="k">把「仓库根」和「项目根」弄对</p><p class="follow">云端项目可能有 <code>rootDirectory</code>（例如仓库根下的 <code>apps/web</code>）。</p><ul><li>先找到 repo 根（repo link 信息，或向上找 <code>.git</code>）</li><li>再拼上 <code>rootDirectory</code></li><li>这样无论你从仓库根还是子目录敲命令，最终 <code>cwd</code> 都落到真正的应用目录</li><li>避免把 <code>rootDirectory</code> 叠两次，走到奇怪路径</li></ul><p class="follow">同时记下：<code>projectSettings</code>、<code>projectId</code>、<code>orgId</code>，必要时设当前 team。</p><p class="k">拉 Development 环境变量</p><p class="follow">从 Vercel 把该项目 Development 环境的 env 拉下来，放进 <code>envValues</code>。</p><p class="follow">里面可能有：</p><ul><li>你业务自己的密钥</li><li>后面平台能力会用到的，例如 OIDC token、<code>CRON_SECRET</code> 等</li></ul><p class="follow">对比：<code>--local</code> 且未 link 时，这里基本是空的，后面主要靠本地 <code>.env</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>2.4 检测 Services / Framework</h5><p>这里是两件不同的探测，不要混成「是不是 Next」。</p><p class="k">A. Services 探测：是不是多服务？</p><p class="follow">问的是：配置/结构里有没有多个可编排的服务（web / worker 等），而不是只有一个普通应用。</p><p class="follow">会做的事：</p><ul><li>用真正项目目录上的配置去做服务检测</li><li>若还是旧的 experimental services 写法，可能提示迁移，迁完再测一次</li><li>若配置了 daemon：警告 <code>vercel dev</code> 不会跑它们，请用 Docker。只提醒，不挡路</li><li>若确实有 services：终端列出服务；记下环境变量注入策略；若有 buildpack 服务，立刻失败（本地还没有对应跑法；故意在加锁、起进程前失败，避免半拉子状态）</li></ul><p class="follow">影响：有 services，后面走多服务编排、多进程，还要加「同项目不能双开」的锁。没有，就当普通单应用继续。</p><p class="k">B. Framework 探测：（偶尔）猜是不是 Next 等</p><p class="follow">问的是：文件系统看起来像不像 Next、Nuxt 这类框架。猜出来是为了后面知道该起什么样的 Development Command（例如 <code>next dev</code>）。</p><p class="follow">不是每次都猜。只有信息很少时才猜，大致要同时满足：</p><ul><li>还没 link</li><li>用了 <code>--local</code></li><li>没有 services</li><li>配置里也没写死 framework / builds / services</li></ul><p class="follow">已 link 的项目通常不用猜：框架信息来自云端 <code>projectSettings</code>。猜到了就写一个很薄的 <code>projectSettings = { framework: '...' }</code>；没猜到不强行编。</p><p class="k">对照，避免搞混</p><table class="pair"><thead><tr><th></th><th>Services</th><th>Framework</th></tr></thead><tbody><tr><td>人话</td><td>多服务还是单应用？</td><td>像不像 Next 这类框架？</td></tr><tr><td>常见</td><td>配置里写了 services 就会认真处理</td><td>只在未 link + local + 信息很少时</td></tr><tr><td>结果</td><td>编排方式、加锁、禁 buildpack</td><td>补上 framework 方便起 dev 命令</td></tr></tbody></table><p class="follow">一个很常见的组合：Next 单应用 = Framework 是 Next，但 Services 探测结果是「没有多服务」。</p></div></li>
<li class="step plain"><div class="body"><h5>2.5 可选：准备 --tunnel（先资格检查）</h5><p>若用户开了 tunnel，这一步先审查资格（隧道真正拉起，往往要等后面 DevServer start 成功之后）。</p><p class="follow">必须满足大致：</p><ul><li>已经 link（没绑定没法当「某个项目的预览隧道」）</li><li>还不能是多服务项目（目前不支持）</li><li>预览部署开了 Deployment Protection。原因：隧道 URL 暴露的是你这台机器上的 dev；预览没保护，任何人拿到链接都能打进你电脑。读不到保护设置，也会拒绝，宁可不开</li></ul><p class="follow">通过后，记下 tunnel 元数据：组织、项目、可选名字、要用的端口（<code>--listen 0</code> 时会先占一个空闲口）。</p><p class="follow">设计意图：tunnel 模式下，后面往往关掉 CLI 自己的路由器，公网流量直接打到框架的 Development Command 端口；路由规则由表在隧道代理那边处理。</p></div></li>
<li class="step plain"><div class="body"><h5>2.6 多服务时加一把「开发锁」</h5><p>若 2.4 发现有 services：</p><ul><li>对当前项目目录 + 端口做 <code>acquireDevLock</code></li><li>同一项目不能同时开两套 multi-service <code>vercel dev</code></li><li>锁被占用：打印已有进程的端口、PID、启动多久了，教你怎么停，然后退出</li></ul><p class="follow">普通单应用一般<strong>不加</strong>这把锁。</p></div></li>
</ol>

<div class="hl"><h5>第二步结束时，手里有什么？</h5><p>可以想象成一张「开工单」：</p><table class="pair"><thead><tr><th>字段</th><th>含义</th></tr></thead><tbody><tr><td><code>cwd</code> / <code>repoRoot</code></td><td>真正该跑的目录、仓库根</td></tr><tr><td>listen + 三个资源端口</td><td>主站和队列/缓存/定时器准备用的口</td></tr><tr><td>link 结果</td><td>绑没绑定；绑定了则有 project/org/settings</td></tr><tr><td><code>envValues</code></td><td>从云端拉下的 Development env（local 未 link 则几乎为空）</td></tr><tr><td>services（可选）</td><td>多服务列表</td></tr><tr><td>tunnel（可选）</td><td>隧道资格与元数据</td></tr><tr><td>lock（可选）</td><td>多服务时已占住的开发锁</td></tr></tbody></table><p class="follow">还没有：<code>DevServer</code> 对象、四个端口上的真实 listen、OIDC 后台刷新、文件扫描、<code>buildMatches</code>、处理浏览器请求。那些是第 3 步及之后的事。</p></div>

<div class="hl"><h5>整步用一条故事串起来</h5><p>你敲 <code>vercel dev</code>：</p><ol><li>先弄清目录和端口号（2.1）</li><li>看你有没有 link；没有就 local 硬跑、或引导绑定、或报错（2.2）</li><li>绑定了就校准 monorepo 路径，并拉开发环境变量（2.3）</li><li>看是多服务还是单应用；极少数纯本地空白配置再猜框架（2.4）</li><li>若要隧道，先查权限和安全开关（2.5）</li><li>多服务则加锁防双开（2.6）</li><li>上下文齐了，下一步才能 <code>new DevServer(...)</code></li></ol></div>

###### 3. 创建 DevServer（实现细节）

<p class="lead">第二步把「目录、项目、env、services、tunnel 资格、锁」备齐之后，在 <code>dev.ts</code> 里执行 <code>new DevServer(cwd, { projectSettings, envValues, ... })</code>。这一步仍然还没 listen。构造函数只是把「本地迷你平台」的骨架搭好：对象建好、回调绑好、四个 HTTP server <code>createServer</code> 好，但端口都还没绑。</p>
<p class="follow">主文件：<code>packages/cli/src/util/dev/server.ts</code> 的 constructor。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>3.1 先存下「是谁、在哪跑」</h5><p>把第二步传来的上下文挂到实例上，例如：</p><ul><li><code>cwd</code> / <code>repoRoot</code></li><li><code>projectSettings</code>、<code>projectId</code>、<code>orgId</code></li><li><code>envValues</code>（云端拉下来的 Development env）</li><li><code>services</code>、是否隐式注入 env</li><li>三个资源端口（queue / runtime-cache / schedules，可能还是 undefined）</li><li><code>routing</code>（默认 true；tunnel 模式会传 false）</li><li>tunnel 时还会带 <code>devCommandPort</code>、<code>onConfig</code> 等</li></ul><p class="follow">并初始化空的环境分区：<code>envConfigs = { buildEnv, runEnv, allEnv }</code>（真正往里填是更后面读 <code>.env</code>、合并平台变量时）。</p><p class="follow">人话：先把「开工单」夹在文件夹上，还没开工。</p></div></li>
<li class="step plain"><div class="body"><h5>3.2 建 ScheduleBroker（定时器调度器，先建不 start）</h5><p>构造时就 <code>new ScheduleBroker({...})</code>，关键点是：</p><ul><li><code>dispatch</code> 绑成实例方法 <code>dispatchSchedule</code></li><li>以后定时器到期，会回调这里：要么往队列 enqueue，要么 HTTP 打本机某个 path（带 <code>CRON_SECRET</code>）</li></ul><p class="follow">注意：这里只是创建调度器对象，真正 <code>scheduleBroker.start()</code> 要等后面资源 listen、前端就绪之后（我们清单里的第 12 步附近）。现在等于「闹钟买好了，还没上发条」。</p></div></li>
<li class="step plain"><div class="body"><h5>3.3 生成本次进程的随机 resourceProxyToken</h5><pre class="tree">this.resourceProxyToken = randomBytes(32).toString('base64url');</pre><p class="follow">用途：主站上的资源别名路径 <code>/_svc/_queues|/_cache|/_schedules/&lt;这个 token&gt;/...</code>。</p><p class="follow">每次 <code>vercel dev</code> 都不同，避免别人猜路径撞进本机队列/缓存 API。（真正挂路由是请求期；token 在构造时就定死。）</p></div></li>
<li class="step plain"><div class="body"><h5>3.4 创建 http-proxy</h5><pre class="tree">this.proxy = httpProxy.createProxyServer({
  changeOrigin: true,
  ws: true,
  xfwd: true,
});</pre><p class="follow">后面几乎所有「转到别的进程」都靠它：</p><ul><li>HTTP：<code>proxy.web</code>（包在 <code>proxyPass</code> 里）→ next、函数临时端口、外域、service</li><li>WebSocket：<code>proxy.ws</code> → HMR 等</li></ul><p class="follow">并挂了监听：响应里把 <code>server</code> 头改成 <code>Vercel</code>；若请求前存过 response transforms，在代理回来时套上。出错则 destroy / 502。</p><p class="follow">人话：CLI 给自己配好一台「万能反向代理」，后面到处用。</p></div></li>
<li class="step plain"><div class="body"><h5>3.5 一口气 createServer 四个 HTTP 服务（尚未 listen）</h5><table class="pair"><thead><tr><th>Server</th><th>Handler</th><th>以后干什么</th></tr></thead><tbody><tr><td><code>this.server</code></td><td><code>devServerHandler</code></td><td>主站：浏览器入口，进 <code>serveProjectAsNowV2</code></td></tr><tr><td><code>queueServer</code></td><td>鉴权后 <code>handleQueuesRoute</code></td><td>本地 Queues API</td></tr><tr><td><code>runtimeCacheServer</code></td><td>鉴权后 <code>handleRuntimeCacheRoute</code></td><td>本地 Runtime Cache API</td></tr><tr><td><code>schedulesServer</code></td><td>鉴权后 <code>handleSchedulesRoute</code></td><td>本地 Schedules API</td></tr></tbody></table><p class="k">细节</p><ul><li>主站 <code>timeout = 0</code>，避免长请求被默认超时掐断</li><li>三个资源 server 都先走 <code>handleResourceServerRequest</code>：校验 Bearer <code>vc-dev-token</code>、Host 必须是本机，再进具体 handler</li><li>schedules 响应里还可能带上 local session header，防止多个 <code>vercel dev</code> session 打架</li></ul><p class="follow">此时四个都是「server 对象已创建」，端口绑定在第 5、6 步。</p></div></li>
<li class="step plain"><div class="body"><h5>3.6 其它空结构 / 本地状态</h5><p>一并初始化，例如：</p><ul><li><code>buildMatches</code>、<code>inProgressBuilds</code> 空 Map（文件扫描后才填）</li><li><code>files</code> 空对象</li><li><code>devCacheDir</code> → <code>.vercel/cache</code></li><li><code>podId</code> 随机短串（拼 request id 用）</li><li>bulk redirects 相关字段</li><li>文件 watcher 聚合用的队列/超时</li><li><code>shutdownCallbacks</code>（以后杀临时函数进程用）</li><li><code>stopping = false</code> 等</li></ul><p class="follow">还没有：<code>queueBroker</code>、<code>runtimeCache</code> store 的正式 listen origin（那是 listen 资源端口时再赋）。</p></div></li>
<li class="step plain"><div class="body"><h5>3.7 构造结束时，DevServer「长什么样」</h5><p>可以想成厂房已建、设备已就位，电还没通：</p><pre class="tree">DevServer 实例
├─ 上下文：cwd、env、project、services、routing…
├─ ScheduleBroker（未 start）
├─ resourceProxyToken（已随机好）
├─ httpProxy（已配置）
├─ server → 主站 handler（未 listen）
├─ queueServer → 队列 API（未 listen）
├─ runtimeCacheServer（未 listen）
├─ schedulesServer（未 listen）
└─ 空的 buildMatches / files / …</pre><p class="k">和前后步的边界</p><table class="pair"><thead><tr><th></th><th>第二步</th><th>第三步</th><th>第四步起</th></tr></thead><tbody><tr><td>做什么</td><td>查清项目是谁</td><td>new 出 DevServer 骨架</td><td>OIDC、信号、start() listen…</td></tr><tr><td>有没有端口在听</td><td>无</td><td>无</td><td>开始有</td></tr><tr><td>能不能处理请求</td><td>不能</td><td>还不能（server 未 listen）</td><td>主站 listen 后可以</td></tr></tbody></table></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第三步 = <code>new DevServer</code>：把主站、队列、缓存、定时器四个 HTTP 服务、代理、定时调度器、随机资源 token 和空状态表在内存里组装好；真正绑端口、扫文件、接请求都是后面的事。</p></div>

###### 4. 挂上进程级配套（实现细节）

<p class="lead">第三步只是 <code>new DevServer</code>，骨架在内存里。第四步仍在 <code>dev.ts</code>，在调用 <code>devServer.start()</code> 之前，给整个进程装上三样东西：OIDC 后台刷新、信号与优雅关机、必要时清掉 <code>.vercel/output</code>。装好之后，才进入第五步的 <code>await devServer.start(...)</code>。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>4.1 OIDC 后台刷新</h5><p class="k">要解决什么问题？</p><p class="follow">已 link 时，第二步可能从云端拉到 <code>VERCEL_OIDC_TOKEN</code>（JWT）。它会过期。本地函数/SDK 若依赖这个身份调 Vercel API，过期就会挂。所以要在 <code>vercel dev</code> 活着期间自动续。</p><p class="k">怎么挂上的？</p><p class="follow">用 <code>AbortController</code> + <code>setTimeout</code> 丢到事件循环里跑（不阻塞后面的 start）：</p><pre class="tree">const controller = new AbortController();
setTimeout(async () => {
  if (link.status !== 'linked') return; // 没绑定就不刷
  for await (const token of refreshOidcToken(...)) {
    await devServer.updateEnvValues({ VERCEL_OIDC_TOKEN: token });
  }
});</pre><p class="k">要点</p><ul><li>只有已 link 才进入刷新循环；<code>--local</code> 未绑定通常没有这套云端 OIDC 可刷</li><li><code>refreshOidcToken</code> 是异步生成器：读 JWT 过期时间，到期前再 pull 环境变量，yield 新 token</li><li>若一开始就没有 <code>VERCEL_OIDC_TOKEN</code>，或 JWT 无效，生成器自己结束，不算致命错误</li><li>每次拿到新 token，写进 DevServer 的环境（<code>updateEnvValues</code>），让后续起的函数/进程能用到新值</li><li>关机时 <code>controller.abort()</code>，循环因 AbortError 停掉</li></ul><p class="follow">人话：旁边有个「证件续期小助手」，主流程该起服务还起服务，证件快过期了就静默换成新的。</p></div></li>
<li class="step plain"><div class="body"><h5>4.2 信号监听与优雅关机</h5><p class="k">shutdown 做什么？</p><p class="follow">统一收摊顺序大致是：</p><ol><li>清掉 OIDC 那个 <code>setTimeout</code>，abort 刷新循环</li><li>若第二步拿过多服务 lock，<code>releaseDevLock</code></li><li>若后面开了 tunnel，先 close / release 别名（注释强调：要在 <code>devServer.stop()</code> 之前，否则 stop 可能卡住事件循环，release 发不出去）</li><li><code>await devServer.stop()</code>：停 schedule/queue/cache、杀子进程、关四个 server 等</li></ol><p class="k">cleanup 做什么？</p><p class="follow">包一层「只执行一次」的退出：</p><ul><li>防重入：<code>cleanupInProgress</code>，避免连按 Ctrl+C 跑两遍 stop</li><li>调 shutdown</li><li>按信号映射退出码：SIGINT→130，SIGTERM→143，SIGHUP→129</li><li><code>process.exit(...)</code></li></ul><p class="k">监听了哪些信号？</p><table class="pair"><thead><tr><th>信号</th><th>典型场景</th></tr></thead><tbody><tr><td><code>SIGINT</code></td><td>Ctrl+C</td></tr><tr><td><code>SIGTERM</code></td><td>kill、进程管理器停服务</td></tr><tr><td><code>SIGHUP</code></td><td>终端断开</td></tr></tbody></table><p class="follow">特意监听 <code>SIGHUP</code>，是因为 Node 默认可能直接杀进程，绕过异步清理；这里强制走同一套 shutdown，避免队列/子进程/lock 残留。</p><p class="follow">人话：装好「急停按钮」。不管是你按 Ctrl+C 还是终端被关，都尽量按顺序把本地平台拆干净再退出。</p></div></li>
<li class="step plain"><div class="body"><h5>4.3 没有 Development Command 时删 .vercel/output</h5><pre class="tree">if (!devServer.devCommand) {
  // 若存在 .vercel/output → 删掉
}</pre><p class="follow">原因（源码注释）：若项目没有框架的 Development Command，却留着以前的 v3 Build Output 目录，后面 <code>@vercel/static-build</code> 可能误以为「已有构建产物目录」，行为会错。所以在 start 前主动清掉，避免脏状态。</p><p class="follow">有 <code>next dev</code> 这类 <code>devCommand</code> 时一般不走这步删除。</p></div></li>
<li class="step plain"><div class="body"><h5>4.4 和第五步的衔接</h5><p>配套挂完后紧接着：</p><pre class="tree">await devServer.start(...listen);</pre><p class="follow">若 start 失败：同样要 <code>clearTimeout</code> + abort OIDC，并释放 lock，再把错误抛出去。避免「服务没起来，后台刷新还在空转 / 锁还占着」。</p><p class="follow">（start 成功之后的 listen、资源端口等，属于第 5、6 步。）</p></div></li>
</ol>

<div class="hl"><h5>第四步结束时状态</h5><table class="pair"><thead><tr><th>已有</th><th>仍没有</th></tr></thead><tbody><tr><td>DevServer 实例（第三步）</td><td>主站 / 资源端口 listen</td></tr><tr><td>OIDC 刷新任务已调度（linked 时）</td><td>文件扫描、<code>buildMatches</code></td></tr><tr><td>Ctrl+C 等能优雅停</td><td>真正处理 HTTP 请求</td></tr><tr><td>可能已清 <code>.vercel/output</code></td><td><code>scheduleBroker.start</code>（更晚）</td></tr></tbody></table></div>

<div class="hl"><h5>一句话</h5><p>第四步不负责「服务对外营业」，只负责给进程装上 OIDC 续期、信号急停清理，以及避免错误识别旧构建产物；装完才调用 <code>devServer.start()</code> 进入真正启动。</p></div>

###### 5. 主站 listen（实现细节）

<p class="lead">第四步把 OIDC、信号、清 <code>.vercel/output</code> 挂好后，<code>dev.ts</code> 调用 <code>await devServer.start(...listen)</code>。<code>start</code> 若还没有 <code>startPromise</code>，就执行 <code>_start</code>；失败会先 <code>stop()</code> 再抛错。第五步只覆盖 <code>_start</code> 开头到写下 <code>this._address</code>。再往后创建 <code>RuntimeCacheStore</code>、绑队列/缓存/定时器端口，属于第六步。</p>
<p class="follow"><code>listen</code> 来自第二步的 <code>parseListen('--listen' || '3000')</code>，可能是 <code>[3000]</code>，或 <code>[端口, 主机]</code>，或 unix socket 等。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>5.1 start()：启动承诺与失败回滚</h5><pre class="tree">if (!this.startPromise) {
  this.startPromise = this._start(...listenSpec).catch(async err => {
    await this.stop();
    throw err;
  });
}
return this.startPromise;</pre><p class="k">要点</p><ul><li>整场启动只跑一遍；HTTP / WebSocket 里也会 <code>await this.startPromise</code>，等于等同一张「开工单」</li><li><code>_start</code> 中途失败，先 <code>stop()</code> 清掉已 listen 的东西，再把错误抛回 <code>dev.ts</code></li><li><code>dev.ts</code> 侧失败时还会 abort OIDC、放 lock</li></ul></div></li>
<li class="step plain"><div class="body"><h5>5.2 停机检查与目录校验</h5><pre class="tree">if (this.stopping) return;</pre><p class="follow">已在关机就不再 bind。</p><p class="follow">然后：</p><ol><li><code>cwd</code> 必须存在，否则 <code>DEV_CWD_NOT_FOUND</code></li><li>必须是目录，否则 <code>DEV_CWD_NOT_DIRECTORY</code></li></ol><p class="follow">不通过则不 listen，避免半开状态。</p></div></li>
<li class="step plain"><div class="body"><h5>5.3 加载 ignore 过滤</h5><pre class="tree">const { ig } = await getVercelIgnore(this.cwd);
this.filter = ig.createFilter();</pre><p class="follow">装上 <code>.vercelignore</code> 一类规则。后面扫文件、watcher 会用；本步先备好。</p></div></li>
<li class="step plain"><div class="body"><h5>5.4 分叉：要不要绑 CLI 主站端口</h5><p>由构造时的 <code>routing</code> 决定（默认 true；tunnel 时常为 false）。</p><p class="k">A. routing === true（普通 vercel dev）</p><p class="follow"><code>address</code> 初始为 null，进入 listen 循环，对第三步的 <code>this.server</code>（<code>devServerHandler</code>）执行 bind。浏览器打的是 CLI 主站，再转到 next / 函数等。</p><p class="k">B. routing === false（典型 tunnel）</p><p class="follow">直接：</p><pre class="tree">address = `http://localhost:${this.devCommandPort}`;</pre><p class="follow">跳过主站 listen。注释含义：没有 CLI 路由器挡在前面时，入口是 Development Command 自己的端口，避免和框架 dev 抢口。</p></div></li>
<li class="step plain"><div class="body"><h5>5.5 有 router 时：listen 循环</h5><pre class="tree">while (typeof address !== 'string') {
  if (this.stopping) return;
  try {
    address = (await (this.listenerStartup = listen(this.server, ...listenSpec))).toString();
  } catch (err) {
    // EADDRINUSE 等
  }
}</pre><p class="k">细节</p><ol><li>每次尝试前再看 <code>stopping</code>（重试中途 Ctrl+C 可停）</li><li><code>async-listen</code> 的 <code>listen(this.server, ...listenSpec)</code> 真正绑端口；Promise 记在 <code>listenerStartup</code>，供 <code>_stop</code> 排空</li><li><code>EADDRINUSE</code>：<code>listenSpec[0]</code> 是数字，提示占用，端口 <code>++</code> 再试（3000→3001…）；非数字（socket/pipe）报错并 <code>process.exit(1)</code></li><li>其它系统错误则 throw，交给 <code>start()</code> 的 catch</li></ol><p class="follow">成功后操作系统层面主站已在 accept 连接。</p></div></li>
<li class="step plain"><div class="body"><h5>5.6 记下 _address</h5><pre class="tree">this._address = new URL(replaceLocalhost(address));</pre><p class="follow"><code>replaceLocalhost</code> 把 <code>0.0.0.0</code> / <code>[::]</code> 换成 localhost，方便日志、拼 URL、和 middleware 比 origin。</p><p class="follow">后面会用到：Available at、Schedules 打 path、资源 proxy 的 origin、判断 rewrite 是否仍本机等。<code>address</code> getter 在 <code>_address</code> 未设置时会抛错，防止过早读取。</p></div></li>
<li class="step plain"><div class="body"><h5>5.7 「已 listen」≠「整店就绪」</h5><p>第五步结束后主站 socket 已开，但 <code>startPromise</code> 要等整个 <code>_start</code>（含资源端口、扫文件、前端等）跑完才 resolve。普通请求进 handler 会先 <code>await this.startPromise</code>，启动未完成时会等。</p><table class="pair"><thead><tr><th>Server</th><th>第五步是否 listen</th></tr></thead><tbody><tr><td>主站 <code>this.server</code></td><td>是（仅 routing 开启时）</td></tr><tr><td>queue / runtimeCache / schedules</td><td>否，第六步</td></tr></tbody></table></div></li>
</ol>

<div class="hl"><h5>第五步结束时状态</h5><table class="pair"><thead><tr><th>已有</th><th>仍没有</th></tr></thead><tbody><tr><td>cwd 合法、ignore filter</td><td>Runtime Cache / Queues / Schedules listen</td></tr><tr><td>主站已 bind（普通模式）、<code>_address</code></td><td>QueueBroker、对外 cache API</td></tr><tr><td><code>listenerStartup</code> 可排空</td><td>扫文件、<code>buildMatches</code>、<code>scheduleBroker.start()</code></td></tr><tr><td><code>startPromise</code> 仍 pending</td><td>打印 Available at / Local resources</td></tr></tbody></table></div>

<div class="hl"><h5>一句话</h5><p>第五步 = 校验目录与 ignore，在普通模式下把 CLI 主站绑到 <code>--listen</code>（占用则数字端口 +1 重试），用 <code>_address</code> 记住规范化门牌；资源端口和业务进程不在这一步。</p></div>

###### 6. 启动本地平台资源（实现细节）

<p class="lead">第五步主站已开门并记下门牌（<code>_address</code>）之后，<code>_start</code> 紧接着做这一步：把线上才有的 Runtime Cache、Queues、Schedules 在本机各开一个小服务，并建好内存里的队列经纪人 / 缓存仓库。</p>
<p class="follow">范围：从 <code>new RuntimeCacheStore()</code> 到 Schedules session 发布完、三个 <code>*Origin</code> 都有了。还不起 next dev、不扫文件（那是更后面）。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>6.0 先搞清：这一步在解决什么问题</h5><p>线上部署时，你的函数可以：</p><ul><li>读写 Runtime Cache</li><li>往 Queues 塞消息 / 被推送消费</li><li>被 Schedules（定时）触发</li></ul><p class="follow">本地没有真云，就要自己仿。做法是：</p><ol><li>再开三个本机 HTTP 端口（默认约 4783 / 4782 / 4784）</li><li>内存里实现缓存和队列逻辑</li><li>把地址写进环境变量，让 SDK/函数以为在连「平台」</li></ol><p class="follow">主站 <code>:3000</code> 是给人浏览的；这三个口主要给 SDK / 运行时 / 容器打内部 API 用。</p></div></li>
<li class="step plain"><div class="body"><h5>6.1 顺序为什么固定？</h5><p>源码故意按这个顺序 listen：</p><ol><li>创建 <code>RuntimeCacheStore</code>（内存仓库）</li><li>Runtime Cache 端口（默认 4783）</li><li>Queues 端口（默认 4782）+ <code>new QueueBroker</code></li><li>Schedules 端口（默认 4784）+ 发布 local session</li></ol><p class="k">原因大意</p><ul><li>缓存仓库要尽早存在，后面任何服务一启动就能打到同一份缓存（跨 service 不会各用各的、永远 MISS）</li><li>端口互相 reserved：找空闲口时避开用户钉死的口、避开 Development Command 可能占用的口，避免和 next 抢</li></ul><p class="follow">用户可用 <code>--runtime-cache-port</code> / <code>--queue-port</code> / <code>--schedules-port</code> 钉死端口；默认口被占则会往上找，并警告外部若写死旧端口会连错。</p></div></li>
<li class="step plain"><div class="body"><h5>6.2 Runtime Cache（运行时缓存）</h5><p class="k">是什么？</p><p class="follow">不是浏览器缓存，也不是你自己的 Redis。是 Vercel Runtime Cache / Suspense Cache 的本地版：进程内 key-value，带 TTL、tags、过期清理。</p><p class="k">做什么？</p><pre class="tree">this.runtimeCache = new RuntimeCacheStore();
// 再 listen runtimeCacheServer → 记下 runtimeCacheOrigin</pre><ul><li>Store：get / set / delete / 按 tag 失效；定时 tick 清过期</li><li>HTTP：第三步建好的 <code>runtimeCacheServer</code>，经鉴权后进 <code>handleRuntimeCacheRoute</code><ul><li>路径前缀大致是 <code>/v1/suspense-cache/...</code></li><li>GET 读、写、DELETE、<code>revalidate?tags=...</code> 等</li></ul></li></ul><p class="k">SDK 怎么接到？</p><p class="follow">之后会注入类似：</p><pre class="tree">RUNTIME_CACHE_ENDPOINT=http://127.0.0.1:4783/v1/suspense-cache/...
RUNTIME_CACHE_HEADERS={"authorization":"Bearer vc-dev-token"}</pre><p class="follow">若你环境里已经自己设了 <code>RUNTIME_CACHE_ENDPOINT</code>，CLI 往往不强行覆盖。</p></div></li>
<li class="step plain"><div class="body"><h5>6.3 Queues（队列）</h5><p class="k">是什么？</p><p class="follow">本机内存版 Vercel Queues：存消息、消费者组、投递状态、可见性超时、幂等、重试。</p><p class="k">做什么？</p><pre class="tree">// listen queueServer → queueOrigin
this.queueBroker = new QueueBroker([], name => {
  // 按服务名解析该打到哪个 service 的 origin
});</pre><ul><li><code>QueueBroker</code>：队列「大脑」（内存里），不是端口本身</li><li>端口上的 HTTP：鉴权后 <code>handleQueuesRoute</code>，路径大致在 <code>/api/v3/topic/...</code></li></ul><p class="k">常见能力</p><table class="pair"><thead><tr><th>动作</th><th>含义</th></tr></thead><tbody><tr><td>POST 某个 topic</td><td>enqueue（塞消息），可带 delay / 保留时间 / 幂等键</td></tr><tr><td>POST …/consumer/…</td><td>pull：工人来拉消息</td></tr><tr><td>DELETE …/lease/…</td><td>ack：确认处理完</td></tr><tr><td>PATCH …/visibility</td><td>延长「别人暂时看不到这条」的时间</td></tr></tbody></table><p class="follow">Push：有订阅（如函数上的 <code>queue/v2beta</code>）时，enqueue 后 broker 会主动 HTTP 调到函数/service（带一套 <code>ce-*</code> 消息头）。Pull：工人自己来拉。没有「前端用 messageId 轮询业务结果」的平台 API——那是你自己存状态。</p><p class="follow">注入大致：</p><pre class="tree">VERCEL_QUEUE_BASE_URL=http://127.0.0.1:4782
VERCEL_QUEUE_TOKEN=vc-dev-token
VERCEL_REGION=dev1</pre></div></li>
<li class="step plain"><div class="body"><h5>6.4 Schedules（定时器）</h5><p class="k">是什么？</p><p class="follow">本地 Cron / Schedules：到点触发任务。</p><p class="follow">注意：这一步只是端口 listen + 发布 session；真正 <code>scheduleBroker.start()</code>（开始按表调度）要等更后面前端/匹配都就绪之后。第三步建的 <code>ScheduleBroker</code> 对象一直在，这里是把「对外 API + 会话」备好。</p><p class="k">做什么？</p><ul><li>listen <code>schedulesServer</code> → <code>schedulesOrigin</code></li><li><code>createLocalSchedulesSession</code>：写下/发布本地 session，避免多个 <code>vercel dev</code> 抢同一套日程状态；请求里可能带 session header，对不上会 409</li></ul><p class="follow">到期怎么投递（逻辑在 <code>dispatchSchedule</code>，调度 start 之后才会频繁跑到）：</p><ol><li><code>type = queue</code>：<code>queueBroker.enqueue(...)</code> → 再走队列 push/pull</li><li><code>type = path</code>：像真人一样 fetch 主站某个路径，并可带 <code>Authorization: Bearer ${CRON_SECRET}</code></li></ol><p class="follow">注入大致：</p><pre class="tree">VERCEL_SCHEDULE_BASE_URL=...
VERCEL_SCHEDULE_TOKEN=vc-dev-token</pre></div></li>
<li class="step plain"><div class="body"><h5>6.5 两套地址：direct 和主站「后门」路径</h5><p>资源除了独立端口，还有主站上的别名（第三步生成的随机 <code>resourceProxyToken</code>）：</p><pre class="tree">direct：http://127.0.0.1:4782 （本机直连）
proxy ：http://localhost:3000/_svc/_queues/&lt;随机token&gt;/...
        http://localhost:3000/_svc/_cache/&lt;随机token&gt;/...
        http://localhost:3000/_svc/_schedules/&lt;随机token&gt;/...</pre><p class="k">用途</p><ul><li>本机 SDK → 常用 direct</li><li>容器/只能访问 <code>:3000</code> 的进程 → 用 proxy 别名</li></ul><p class="follow">打这些路径要带 <code>Bearer vc-dev-token</code>；独立端口还要求 Host 是本机。请求进主站时若命中这些前缀，会早早交给队列/缓存逻辑，不会再当普通页面路由（那是第十三步的事，这里先知道有这条路）。</p><p class="follow"><code>resourceEndpoints</code> 就是把 direct/proxy 整理成一份给 orchestrator / meta 用的清单。</p></div></li>
<li class="step plain"><div class="body"><h5>6.6 鉴权门禁（三个资源口共用思路）</h5><p>独立端口请求先走 <code>handleResourceServerRequest</code>：</p><ol><li>没有正确 <code>Authorization: Bearer vc-dev-token</code> → 401</li><li>Host 不是 localhost/127.0.0.1 → 403</li><li>通过才进 <code>handleQueuesRoute</code> / <code>handleRuntimeCacheRoute</code> / <code>handleSchedulesRoute</code></li></ol><p class="follow">Token 是固定开发用字符串 <code>vc-dev-token</code>，不是 OIDC；和第四步的项目身份令牌是两回事。</p></div></li>
<li class="step plain"><div class="body"><h5>6.7 和前后步的边界</h5><table class="pair"><thead><tr><th></th><th>第五步</th><th>第六步</th><th>更后面</th></tr></thead><tbody><tr><td>主站 <code>:3000</code></td><td>已 listen</td><td>已有</td><td>—</td></tr><tr><td>Cache/Queue/Schedules 端口</td><td>无</td><td>已 listen</td><td>—</td></tr><tr><td>QueueBroker / RuntimeCacheStore</td><td>无 / 未对外</td><td>已有</td><td>注册订阅、真正调度</td></tr><tr><td><code>scheduleBroker.start()</code></td><td>无</td><td>尚未</td><td>约第 12 步</td></tr><tr><td>next / 扫文件</td><td>无</td><td>尚未</td><td>第 8、9 步</td></tr><tr><td>env 正式 merge 进 <code>runEnv</code></td><td>部分稍后</td><td>端口已就绪</td><td>配置刷新时 <code>Object.assign(runEnv, getDevQueueEnv…)</code></td></tr></tbody></table></div></li>
</ol>

<div class="hl"><h5>第六步结束时状态</h5><p><strong>已有</strong></p><ul><li>全项目一份 <code>RuntimeCacheStore</code> + cache 端口 origin</li><li><code>QueueBroker</code> + queue 端口 origin</li><li>Schedules 端口 origin + local session</li><li>随机 token 的主站 proxy 路径可拼出来</li><li>三个资源 HTTP API 可鉴权访问</li></ul><p><strong>还没有</strong></p><ul><li>前端 next dev / 多服务 orchestrator 拉起</li><li>文件扫描与 <code>buildMatches</code></li><li>定时器开始按表响（<code>scheduleBroker.start()</code>）</li><li>终端打印 Local resources（要等更后收尾）</li></ul></div>

<div class="hl"><h5>一句话</h5><p>第六步 = 在主站之外再开三套本机「平台后勤」服务（缓存、队列、定时 API），用内存实现云上能力，并准备好 direct 端口和带随机 token 的主站后门地址，供 SDK 和容器当「假平台」来连。</p></div>

###### 7. 合并 / 注入运行环境（实现细节）

<p class="lead">第六步把缓存、队列、定时器的本机地址开好了，但函数和 next 还不知道往哪连。第七步做的事：把「本地文件里的环境变量 + 云端拉下来的变量 + 平台仿造变量 + 三个资源地址」合成几套 env，存进 DevServer，供后面起的进程使用。</p>
<p class="follow">在 <code>_start</code> 里，资源 listen 结束后会调用 <code>getVercelConfig()</code>；环境合并就发生在这次配置加载过程中（同一次调用里还会做一些配置整理、函数发现等，那些和「起 next / 扫文件」更近的部分放到第 8、9 步再展开）。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>7.0 先搞懂三个词：runEnv / buildEnv / allEnv</h5><p>可以想成三本不同用途的「环境变量小册子」：</p><table class="pair"><thead><tr><th>名字</th><th>给人话</th><th>大概给谁用</th></tr></thead><tbody><tr><td><code>runEnv</code></td><td>运行时用的变量</td><td>本地函数、队列/缓存 SDK、部分系统变量</td></tr><tr><td><code>buildEnv</code></td><td>构建时用的变量</td><td>更偏 build 场景</td></tr><tr><td><code>allEnv</code></td><td>上面的合集视角</td><td>常暴露给 Development Command（如 next dev）</td></tr></tbody></table><p class="follow">第三步创建 DevServer 时这三本还是空的；第七步才真正填满，最后：</p><pre class="tree">this.envConfigs = { buildEnv, runEnv, allEnv };</pre></div></li>
<li class="step plain"><div class="body"><h5>7.1 从哪收集「用户自己的变量」</h5><p>大致顺序：</p><ol><li>读本地 <code>.env</code> → 进 <code>runEnv</code> 一侧</li><li>读本地 <code>.env.build</code>（以及配置里的 <code>build.env</code>）→ 进 <code>buildEnv</code></li><li><code>allEnv</code> 先等于二者合并</li></ol><p class="follow">若本地几乎没有 <code>.env</code>，则改用第二步 link 时拉下来的 <code>envValues</code>（云端 Development 环境），并可能补上 <code>VERCEL_URL</code>（用当前主站 host）。</p><p class="k">人话</p><p class="follow">优先用你磁盘上的 <code>.env</code>；没有就用云端那包 Development 变量（里面可能已有 <code>VERCEL_OIDC_TOKEN</code> 等）。</p></div></li>
<li class="step plain"><div class="body"><h5>7.2 写入「假装在 Vercel 上」的平台变量</h5><p>合完用户变量后，CLI 再写入一批模拟线上的值，例如：</p><table class="pair"><thead><tr><th>变量</th><th>作用（大意）</th></tr></thead><tbody><tr><td><code>NODE_ENV</code></td><td>默认 development（你已设过则不抢）</td></tr><tr><td><code>NOW_REGION</code> / 可选 <code>VERCEL_REGION</code></td><td>写成 <code>dev1</code>，假装一个开发区域</td></tr><tr><td><code>VERCEL_ENV=development</code></td><td>告诉代码：现在是 development</td></tr><tr><td><code>VERCEL=1</code></td><td>标记跑在 Vercel 体系里</td></tr><tr><td><code>VERCEL_PROJECT_ID</code> / <code>VERCEL_ORG_ID</code></td><td>已 link 时补上（你或 shell 已设则不覆盖）</td></tr><tr><td><code>VERCEL_CLI_VERSION</code></td><td>当前 CLI 版本</td></tr></tbody></table><p class="follow">注意：有的变量只进 <code>runEnv</code>、故意不进 <code>allEnv</code>（例如某些 region），避免塞给前端 dev 命令后产生怪行为。注释里写过这类区分。</p></div></li>
<li class="step plain"><div class="body"><h5>7.3 把第六步的三个资源「塞进信封」</h5><p>端口有了还不够，必须写进 env，SDK 才会去连：</p><pre class="tree">Object.assign(runEnv, this.getDevQueueEnv()); // 队列
Object.assign(runEnv, getDevSchedulesEnv(...)); // 定时
Object.assign(allEnv, getDevSchedulesEnv(...));
Object.assign(runEnv, this.getDevRuntimeCacheEnv(...)); // 缓存</pre><p class="k">注入内容大意</p><p class="follow">队列</p><ul><li><code>VERCEL_QUEUE_BASE_URL</code> → 本机队列地址</li><li><code>VERCEL_QUEUE_TOKEN</code> → <code>vc-dev-token</code>（资源口鉴权用，不是 OIDC）</li><li>可能还有 <code>VERCEL_HAS_WORKER_SERVICES</code>、<code>VERCEL_REGION</code></li></ul><p class="follow">定时</p><ul><li><code>VERCEL_SCHEDULE_BASE_URL</code></li><li><code>VERCEL_SCHEDULE_TOKEN</code></li><li>版本类字段</li></ul><p class="follow">缓存</p><ul><li><code>RUNTIME_CACHE_ENDPOINT</code> → 指向本机那份 Runtime Cache</li><li><code>RUNTIME_CACHE_HEADERS</code> → 带 Bearer</li></ul><p class="follow">若你已经自己设了 <code>RUNTIME_CACHE_ENDPOINT</code>，CLI 通常不覆盖，尊重你的配置。</p><p class="follow">之后函数 <code>startDevServer</code>、部分容器路径，还会通过 <code>getBuilderDevEnv</code> 等再拿这些值（容器场景可能把地址换成主站 proxy / <code>host.docker.internal</code>，那是细节分支）。</p></div></li>
<li class="step plain"><div class="body"><h5>7.4 和 OIDC 的关系</h5><ul><li>第二步 pull 的 <code>envValues</code> 里可能已经有 <code>VERCEL_OIDC_TOKEN</code> → 会进入上面的云端/本地合并</li><li>第四步后台刷新成功后，会 <code>updateEnvValues</code> 更新 DevServer 里的值（必要时还会影响已启动的 dev command）</li></ul><p class="follow">第七步不是「去申请 OIDC」，而是：把当前已有的 token（若有）和别的变量一起编进运行环境小册子。</p></div></li>
<li class="step plain"><div class="body"><h5>7.5 同一次 getVercelConfig 里还会顺带做的事（点到为止）</h5><p>环境填完后，同一次配置刷新里通常还会：</p><ul><li>整理 builds/routes（例如有 dev command 时过滤掉框架 runtime 的 build）</li><li>函数发现：哪些函数订了队列、有哪些静态 schedules</li><li>校验/登记队列订阅、静态定时定义</li><li>刷新 bulk redirects 表</li><li>把结果写到 <code>functionRegistry</code> 等</li></ul><p class="follow">这些是为第 8 步起进程、第 9 步匹配、第 12 步 <code>scheduleBroker.start()</code> 打基础。第七步你先抓住主线：三本 env 册子填好，并且队列/缓存/定时地址已经写进去。</p><p class="follow">若发现「多服务 + 函数上的 queue trigger」本地还不支持，这里也可能直接抛错拦住。</p></div></li>
<li class="step plain"><div class="body"><h5>7.6 谁会用到这些 env？</h5><table class="pair"><thead><tr><th>消费者</th><th>大概用哪本</th></tr></thead><tbody><tr><td><code>@vercel/node</code> 等本地函数</td><td>主要 <code>runEnv</code>（经 builder meta）</td></tr><tr><td>队列 / 缓存 / 定时 SDK</td><td><code>runEnv</code> 里注入的 BASE_URL / ENDPOINT</td></tr><tr><td>next dev 等 Development Command</td><td>更多见 <code>allEnv</code></td></tr><tr><td>多服务 orchestrator</td><td>构造时传入的 <code>envConfigs.allEnv</code> 等</td></tr></tbody></table><p class="follow">没有第七步，第六步开的端口等于「仓库开了门，但没人知道地址」。</p></div></li>
</ol>

<div class="hl"><h5>第七步结束时状态</h5><p><strong>已有</strong></p><ul><li><code>envConfigs = { buildEnv, runEnv, allEnv }</code> 填好</li><li>平台仿造变量（<code>VERCEL_ENV</code>、<code>dev1</code> 等）</li><li>队列 / 缓存 / 定时的连接信息已注入</li><li>（同次配置加载中）函数/队列/定时相关元数据开始就绪</li></ul><p><strong>还没有</strong></p><ul><li>next / orchestrator 进程一定已拉起（第八步）</li><li>完整文件扫描与 <code>buildMatches</code>（第九步）</li><li>定时器开始响铃（<code>scheduleBroker.start()</code> 更晚）</li></ul></div>

<div class="hl"><h5>一句话</h5><p>第七步 = 把本地/云端环境变量和「假平台」变量（含队列、缓存、定时器地址）合并成 runEnv/buildEnv/allEnv，让后面启动的函数和框架进程知道自己在 development，以及该连本机哪几个资源端口。</p></div>

###### 8. 启动业务进程（实现细节）

<p class="lead">第七步把环境变量册子填好之后，要拉起真正跑你业务代码的进程。常见是框架的 Development Command（例如 next dev）；若是多服务项目，则交给编排器一次起多个服务。</p>
<p class="follow">范围：<code>_start</code> 里在 <code>getVercelConfig()</code> 之后，按项目类型决定何时、如何 <code>runDevCommand</code> / <code>orchestrator.startAll()</code>。扫文件、建 <code>buildMatches</code> 会和它交错进行（有意并行），细节归第九步；这里只把「业务进程怎么启动」说清。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>8.0 先搞懂几个词</h5><table class="pair"><thead><tr><th>词</th><th>人话</th></tr></thead><tbody><tr><td>Development Command / <code>devCommand</code></td><td>项目配置里「本地开发该跑的命令」，如 next dev</td></tr><tr><td><code>runDevCommand()</code></td><td>CLI 真正去 spawn 这条命令、等它就绪、记下地址的函数</td></tr><tr><td><code>devProcessOrigin</code></td><td>框架开发服务器的地址，如 <code>http://127.0.0.1:某端口</code>；后面主站会把页面请求转发到这里</td></tr><tr><td>Services Orchestrator</td><td>多服务时的「总调度」：按配置起多个 service 进程</td></tr><tr><td>Subscriber / sidecars</td><td>依赖队列旁路、启动时就要能收消息的一类项目；要等队列/旁路就绪再起主命令</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>8.1 三条启动分支</h5><p>资源与配置就绪后，逻辑大致是：</p><p class="k">分支 A：多服务 → Orchestrator</p><p class="follow">若 <code>shouldUseServicesOrchestrator()</code>：</p><ol><li><code>new ServicesOrchestrator({ services, env: allEnv, resourceEndpoints, ... })</code></li><li>把带队列的 service 登记到 <code>queueBroker</code></li><li><code>devCommandPromise = orchestrator.startAll()</code>（起所有服务）</li><li><code>devProcessOrigin = undefined</code>（不再走「单一 next 地址」模型；按路径/路由交给各 service）</li><li>这里就会打印各服务的 Available at（和单项目最后才打印略有不同）</li></ol><p class="k">分支 B：普通单项目、且不是 subscriber → 尽早起 devCommand</p><pre class="tree">} else if (!this.hasSubscribers()) {
  startDevCommand(); // 内部就是 runDevCommand()
}</pre><p class="follow">注释含义：不要等扫文件、<code>buildMatches</code>、watcher 都做完再起 next，而是并行，缩短「能打开页面」的时间。</p><p class="k">分支 C：subscriber → 延后起</p><p class="follow">先去做扫文件、<code>updateBuildMatches</code>、<code>setupBuilderDevSidecars</code>（旁路就绪、队列能接 boot 时 enqueue 的活），然后：</p><pre class="tree">if (!orchestrator && !devCommandPromise) {
  startDevCommand();
}</pre><p class="follow">人话：这种项目一启动就会往队列塞活，必须先保证「收件处」开门，再开店门。</p></div></li>
<li class="step plain"><div class="body"><h5>8.2 runDevCommand 内部在干什么（单项目主路径）</h5><p>多服务走 orchestrator，这里说普通 <code>runDevCommand</code>：</p><ol><li>已经在多服务模式 / 正在 stopping → 直接 return</li><li>从 <code>projectSettings</code> 取出 <code>devCommand</code> 字符串；没有命令 → 不当失败，只是没有框架前端进程</li><li>若命令没变且进程已在跑 → 可跳过（除非强制重启，例如 env 变了）</li><li>若已有旧进程 → 先杀掉，必要时等钉死端口释放</li><li>给框架分配端口：<code>devCommandPort</code>（tunnel 等会钉死）或 <code>getPort()</code> 找空闲口</li><li>组装子进程环境：<code>allEnv</code> + 队列/定时注入 + <code>PORT</code> + <code>BROWSER=none</code>（避免框架自己弹浏览器，那个端口没有 CLI 的路由能力）等</li><li>spawn 开发命令，等待它就绪，把地址写到 <code>devProcessOrigin</code></li></ol><p class="follow">之后请求匹配不到专用 API/静态时，主站常会 <code>proxyPass</code> 到这个 <code>devProcessOrigin</code>（页面、HMR 的 upgrade 也常走它）。</p></div></li>
<li class="step plain"><div class="body"><h5>8.3 和第七步 env 的关系</h5><p>起业务进程时用的就是第七步编好的册子：</p><ul><li><code>allEnv</code> → 塞给 Development Command</li><li>再合并队列 / 定时等，保证框架进程里的 SDK 也能打到本机资源口</li><li><code>BROWSER=none</code>、<code>FORCE_COLOR</code> 等是 CLI 额外加的开发体验相关变量</li></ul><p class="follow">OIDC 若在第四步刷新后变了，后面可能触发强制重启 dev command（配置刷新路径里有「env 变了且存在 http 函数」一类判断），让子进程拿到新 token。</p></div></li>
<li class="step plain"><div class="body"><h5>8.4 和主站、资源口的关系（别混）</h5><ul><li><code>:3000</code> CLI 主站（第五步已开）——浏览器先打这里</li><li><code>:4782/4783/…</code> 队列/缓存/定时（第六步）——SDK 打这里</li><li><code>devProcessOrigin</code> 框架自己的端口（第八步）——主站把页面转给它</li></ul><p class="follow">所以你浏览器仍打开 <code>localhost:3000</code>，不是直接打开 next 的那个临时端口；CLI 当前台，next 当后厨之一。</p></div></li>
<li class="step plain"><div class="body"><h5>8.5 和第九步的交错（心里有数即可）</h5><p>时间线上常是：</p><pre class="tree">（普通项目）先 startDevCommand() —— 第八步开始
同时/紧接着 getFiles + updateBuildMatches —— 第九步
subscriber 则：先第九步相关 + sidecars，再 startDevCommand
最后 await devCommandPromise —— 等业务进程就绪（约第 12 步收尾前）</pre><p class="follow">第八步「启动」不等于「已经 ready」；<code>devCommandPromise</code> 会在后面被 await。</p></div></li>
</ol>

<div class="hl"><h5>第八步结束时状态（指「已发出启动」）</h5><p><strong>已有</strong></p><ul><li>多服务：orchestrator 已在 <code>startAll</code></li><li>或单项目：已调用 / 已安排 <code>runDevCommand</code>（subscriber 可能稍晚）</li><li>目标：得到各 service 或 <code>devProcessOrigin</code></li></ul><p><strong>还没有（或尚未完成）</strong></p><ul><li>文件表与完整 <code>buildMatches</code>（第九步）</li><li>blocking builds、watcher、upgrade 注册</li><li><code>scheduleBroker.start()</code>、最终 Available at（单项目）</li></ul></div>

<div class="hl"><h5>一句话</h5><p>第八步按项目类型拉起业务进程：多服务用 Orchestrator 起一串；普通项目尽早并行跑 Development Command（如 next）；依赖队列旁路的 subscriber 则等收件处就绪再起——主站把页面流量转到这些进程的地址上。</p></div>

###### 9. 扫描文件并建立 buildMatches（实现细节）

<p class="lead">第八步已开始拉业务进程（或延后安排）。与此同时（或紧接着），CLI 要回答：项目里有哪些文件？哪些该当 API / middleware / 静态构建入口？</p>
<p class="follow">产出是一张 <code>buildMatches</code> 登记表。注意：这一步是「登记」，不是「每次请求都在这里执行函数」。函数真正被访问是第十三步。</p>
<p class="follow">紧跟着的 sidecars、blocking builds 在清单里算第十步；下面只点到边界。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>9.0 先搞懂几个词</h5><table class="pair"><thead><tr><th>词</th><th>人话</th></tr></thead><tbody><tr><td><code>this.files</code></td><td>当前项目文件清单（相对路径 → 文件引用）</td></tr><tr><td>Builder</td><td>某种「怎么构建/怎么本地服务」的插件，如 <code>@vercel/node</code>、<code>@vercel/static-build</code></td></tr><tr><td><code>buildMatches</code></td><td>Map：某个源路径/入口 → 该用哪个 builder、什么配置（是否 middleware 等）</td></tr><tr><td><code>getBuildMatches</code></td><td>根据 <code>vercel.json</code> / 零配置规则 + 文件列表，算出有哪些 match</td></tr><tr><td><code>shouldServe</code></td><td>builder 提供的「这个请求我能不能直接伺候」；没有的话往往要先 build 出产物</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>9.1 扫描文件 → this.files</h5><pre class="tree">const files = await getFiles(this.cwd, {});
this.files = {};
for (const fsPath of files) {
  const path = relative(this.cwd, fsPath);
  this.files[path] = new FileFsRef({ mode, fsPath });
  // api 下带扩展名的再挂一份无扩展名路径
  const extensionless = this.getExtensionlessFile(path);
  if (extensionless) {
    this.files[extensionless] = new FileFsRef({ mode, fsPath });
  }
}</pre><p class="k">细节</p><ol><li>列出 <code>cwd</code> 下文件（会受 ignore 等影响）</li><li>转成相对路径，做成 <code>FileFsRef</code>（指向磁盘真实文件）</li><li><code>api/</code> 下如 <code>api/hello.ts</code>，再额外登记 <code>api/hello</code>（去掉扩展名）。原因：线上函数 URL 常常不带 <code>.ts</code>；本地匹配要对齐这个习惯</li></ol><p class="k">人话</p><p class="follow">先做一份「仓库货架清单」，API 文件还挂两个标签（有后缀 / 无后缀）。</p></div></li>
<li class="step plain"><div class="body"><h5>9.2 updateBuildMatches(vercelConfig, true)</h5><p><code>true</code> 表示初次启动时的更新。</p><p class="k">（1）算出 matches</p><pre class="tree">const matches = await getBuildMatches(vercelConfig, this.cwd, this, fileList);</pre><p class="follow">结合配置（显式 builds 或零配置）和文件列表，得到一批「入口 + 用哪个 builder」。</p><p class="follow">配置加载阶段若已有 devCommand / 多服务，会先按 <code>shouldBuildInDev</code> 过滤 builds，大致规则：</p><table class="pair"><thead><tr><th>类型</th><th>本地是否仍由 CLI 建 match</th></tr></thead><tbody><tr><td>schedule 函数</td><td>要（框架 dev 不会替你伺候定时函数）</td></tr><tr><td><code>api/</code> 目录函数（非多服务编排时）</td><td>要</td></tr><tr><td>框架 runtime（Next 那套页面构建）</td><td>通常不要——页面交给第八步的 next dev</td></tr><tr><td>其它非框架 builder</td><td>要</td></tr></tbody></table><p class="follow">所以 Next 项目很常见：页面不进 CLI 的 <code>buildMatches</code>，<code>api/*.ts</code> 仍进。</p><p class="k">（2）删掉过时的 match</p><p class="follow">清单里没有了的入口 → <code>shutdownBuilder</code> + 从 Map 删除。初次启动时 Map 基本是空的，这步影响不大；热更新时很重要。</p><p class="k">（3）写入新 match</p><p class="follow">有变化就 <code>buildMatches.set(src, match)</code>。非初次且需要 blocking build 的，会挂到 <code>blockingBuildsPromise</code>（请求期可能 await）；初次的 blocking 在第十步集中 <code>executeBuild</code>。</p><p class="k">（4）排序</p><p class="follow">保证 <code>@vercel/static-build</code> 这类「可能通吃」的排在后面，避免过早抢走请求。</p><p class="k">（5）初次警告</p><p class="follow">对每个 match 调 builder 的 <code>getDevWarnings</code>（若有），把开发期提示打出来。</p></div></li>
<li class="step plain"><div class="body"><h5>9.3 buildMatches 里常见有什么？</h5><p>登记后，表里可能包括：</p><ul><li><code>api/hello.ts</code> → <code>@vercel/node</code>（普通函数）</li><li><code>middleware.ts</code> → 带 <code>config.middleware = true</code>（第十三步才按请求跑）</li><li>某些静态 / 其它 builder 入口</li><li>schedule 相关函数入口</li></ul><p class="follow">每一项大致知道：entrypoint、用哪个 builder 包、配置、以后怎么 <code>startDevServer</code> / build。</p><p class="follow">中间件、API 此时都还没监听业务端口——只是「册子上有名」。</p></div></li>
<li class="step plain"><div class="body"><h5>9.4 和第八步、第十三步的关系</h5><ul><li>第八步：起 next（管页面）</li><li>第九步：登记 api / middleware / 其它 builder（建表）</li><li>第十三步：请求来了 → 查表 → <code>startDevServer</code> / 代理 / 静态</li></ul><table class="pair"><thead><tr><th>问题</th><th>哪一步回答</th></tr></thead><tbody><tr><td>页面谁跑？</td><td>第八步 + 第十三步转发</td></tr><tr><td>有哪些函数？</td><td>第九步登记</td></tr><tr><td><code>/api/xxx</code> 这次怎么执行？</td><td>第十三步</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>9.5 第九步之后立刻发生什么（第十步预告）</h5><p>同一段 <code>_start</code> 里紧接着：</p><ol><li><code>setupBuilderDevSidecars()</code> — 某些 builder 需要的旁路进程；subscriber 场景下队列旁路就绪后才补起第八步延后的 devCommand</li><li>blocking builds — 没有 <code>shouldServe</code>、必须先 build 才知道产物/路由的 match，启动期先 <code>executeBuild</code></li><li>再往后才是 cache 目录、watcher、upgrade（第十一、十二步方向）</li></ol><p class="follow">这些不展开，避免和第 9 步糊在一起。</p></div></li>
</ol>

<div class="hl"><h5>第九步结束时状态</h5><p><strong>已有</strong></p><ul><li><code>this.files</code> 文件清单（含 api extensionless）</li><li><code>buildMatches</code> 初次登记完成（过滤后的 API / middleware / 其它）</li><li>知道谁该归 CLI builder、谁留给框架 dev</li></ul><p><strong>还没有</strong></p><ul><li>旁路与 blocking build 跑完（第十步）</li><li>文件监听热更新（第十一步）</li><li>请求进来时真正 <code>startDevServer</code> 执行函数（第十三步）</li></ul></div>

<div class="hl"><h5>一句话</h5><p>第九步 = 清点项目文件并生成 <code>buildMatches</code> 登记表（尤其把 <code>api/</code>、middleware、schedule 等留给 CLI）；有 next 时页面通常不进这张表。登记≠执行，执行在请求期第十三步。</p></div>

###### 10. Sidecars + Blocking builds（实现细节）

<p class="lead">第九步已经有了 files 和 <code>buildMatches</code> 登记表。第十步在启动期做两件「必须先就绪、否则后面请求/boot 会踩空」的事：</p>
<ol>
<li>Sidecars：某些旁路开发进程</li>
<li>Blocking builds：必须先 build 才能伺候请求的那些 match</li>
</ol>
<p class="follow">然后才继续 mkdir 缓存目录、挂 watcher（更偏第十一步）。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>10.0 先搞懂两个词</h5><table class="pair"><thead><tr><th>词</th><th>人话</th></tr></thead><tbody><tr><td>Sidecar（边车）</td><td>挂在主应用旁边的辅助进程（不是主 next，也常不是浏览器直接打开的那个）。有的队列消费、builder 旁路要靠它。</td></tr><tr><td><code>shouldServe</code></td><td>Builder 提供的函数：「这个请求路径我能不能直接处理？」</td></tr><tr><td>Blocking build</td><td>Builder 没有 <code>shouldServe</code> 时，启动期必须先跑一遍 <code>executeBuild</code>，把产物/路由准备好，否则请求时不知道怎么 serve。</td></tr></tbody></table><p class="follow">判定很直接：</p><pre class="tree">function needsBlockingBuild(match) {
  return typeof builder.shouldServe !== 'function';
}</pre><p class="follow">有 <code>shouldServe</code>（如很多 <code>@vercel/node</code>）→ 请求来了再 <code>startDevServer</code> 即可，启动期不必先完整 build。没有 → 启动期就要 blocking build。</p></div></li>
<li class="step plain"><div class="body"><h5>10.1 Sidecars：setupBuilderDevSidecars</h5><p class="k">何时跳过？</p><ul><li>已经是多服务 Orchestrator 模式 → return（服务由第八步那套管）</li><li><code>this.sidecars</code> 为空 → return</li></ul><p class="k">有 sidecar 时做什么？</p><ol><li>再往 <code>runEnv</code> 合并一遍队列 env（保证旁路能连本机队列）</li><li>把 sidecars 转成 orchestrator 能懂的 service 列表</li><li><code>new ServicesOrchestrator({ preferServiceBuilder: true, resourceEndpoints, ... })</code></li><li><code>queueBroker.registerServices(...)</code> —— 旁路若订了队列，broker 知道往哪推</li><li><code>await orchestrator.startAll()</code> —— 真正拉起旁路进程</li><li>失败则 <code>stopAll</code>、清空 sidecar 状态，再把错误抛出</li></ol><p class="follow">成功会打日志：<code>Started N development sidecar(s)</code>。</p><p class="k">和第八步「延后起 devCommand」的关系</p><p class="follow">第九步后、若是 subscriber（<code>hasSubscribers</code>）：</p><ul><li>第八步当时没立刻 <code>startDevCommand</code></li><li>等 sidecars（和队列）就绪后，才在这里后面补上 <code>startDevCommand()</code></li></ul><p class="follow">注释含义：应用 boot 时就可能往队列塞消息，必须先让收件的 sidecar/broker 能接活。</p></div></li>
<li class="step plain"><div class="body"><h5>10.2 Blocking builds：启动期先 build</h5><pre class="tree">const blockingBuilds = [...buildMatches.values()].filter(needsBlockingBuild);
if (blockingBuilds.length &gt; 0) {
  // Creating initial build(s)
  for (const match of blockingBuilds) {
    await executeBuild(vercelConfig, this, this.files, match, null, true);
  }
  // Build completed
}</pre><p class="k">细节</p><ol><li>只挑没有 <code>shouldServe</code> 的 match</li><li>逐个 <code>await executeBuild</code>（启动期要等它们完成）</li><li>最后一个参数 <code>true</code> 表示初始构建场景</li></ol><p class="follow">典型直觉：某些静态类 / 老式 builder 必须先产出文件或路由表，CLI 才能在请求时找到 asset。而 <code>@vercel/node</code> 这类有 <code>shouldServe</code> + <code>startDevServer</code> 的，不必卡在这一步。</p><p class="k">和请求期的关系</p><ul><li>启动期 blocking：保证「一开张就有货」</li><li>之后文件变更触发的 blocking：会挂到 <code>blockingBuildsPromise</code>；第十三步处理请求前若发现这个 Promise 还在，会先 await 再继续，避免打到半成品</li></ul></div></li>
<li class="step plain"><div class="body"><h5>10.3 本步在 _start 里的位置</h5><pre class="tree">updateBuildMatches（第九步）
→ setupBuilderDevSidecars（10.1）
→ 若延后了：补 startDevCommand（接上第八步）
→ blocking builds（10.2）
→ mkdir .vercel/cache
→ 挂 watcher / upgrade…（第十一、十二步方向）</pre></div></li>
</ol>

<div class="hl"><h5>第十步结束时状态</h5><p><strong>已有</strong></p><ul><li>sidecar 进程（若有）已拉起，并登记到队列 broker</li><li>需要先 build 的 match 已完成初始 <code>executeBuild</code></li><li>subscriber 场景下主 devCommand 此时才可能真正启动</li></ul><p><strong>还没有</strong></p><ul><li>文件变更监听（watcher）</li><li>WebSocket upgrade 注册</li><li><code>scheduleBroker.start()</code>、最终「全面就绪」打印</li></ul></div>

<div class="hl"><h5>一句话</h5><p>第十步 = 先把旁路 sidecar 拉起来（并让队列知道它们），再对「没有 shouldServe、必须先构建」的入口做完启动期 blocking build；这样后面请求和 boot 期入队才有承接方和可服务的产物。</p></div>

###### 11. 文件 Watcher + WebSocket upgrade 注册（实现细节）

<p class="lead">第十步 sidecars / blocking builds 做完后，先确保 <code>.vercel/cache</code> 目录存在，然后做两件「长期挂着」的事：</p>
<ol>
<li>盯磁盘文件变化（Watcher）</li>
<li>挂上 WebSocket 升级处理（upgrade）</li>
</ol>
<p class="follow">真正 await 前端就绪、<code>scheduleBroker.start()</code>、打印 Available at，属于第十二步。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>11.0 先搞懂几个词</h5><table class="pair"><thead><tr><th>词</th><th>人话</th></tr></thead><tbody><tr><td>Watcher</td><td>监视项目目录：有文件新增/修改/删除就通知 CLI</td></tr><tr><td><code>enqueueFsEvent</code></td><td>先把变更丢进小队列，500ms 内合并一批再处理，避免保存一次触发十次重建</td></tr><tr><td>upgrade</td><td>浏览器要建 WebSocket 时，HTTP 先发「升级」请求；Node 服务器触发的是 <code>upgrade</code> 事件，不是普通 <code>request</code></td></tr><tr><td><code>proxy.ws</code></td><td>用第三步的 http-proxy，把 WebSocket 转接到 next / service / 某个 builder 端口</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>11.1 确保开发缓存目录</h5><pre class="tree">await fs.mkdirp(this.devCacheDir); // 一般是 .vercel/cache</pre><p class="follow">让各 runtime / builder 本地缓存有地方写，不必自己先建目录。</p></div></li>
<li class="step plain"><div class="body"><h5>11.2 启动文件 Watcher</h5><pre class="tree">this.watcher = watch(this.cwd, {
  ignored: (fsPath) =&gt; this.isWatcherIgnored(fsPath), // 结合 ignore 规则等
  ignoreInitial: true, // 启动时那一遍「已有文件」不当成变更（清单第九步已扫过）
  usePolling: false,
  persistent: true,
});</pre><p class="follow">监听三类事件，都进同一个入口：</p><ul><li><code>add</code> → 新文件</li><li><code>change</code> → 改了</li><li><code>unlink</code> → 删了</li></ul><p class="follow">然后：</p><pre class="tree">await once(this.watcher, 'ready');</pre><p class="follow">等监视器自己说「我准备好了」，再往下挂 upgrade，避免监视还没稳就继续。</p><p class="k">变更进来之后（运行期逻辑，这里先建立印象）</p><p class="follow"><code>enqueueFsEvent</code> 会：</p><ol><li>若动到 bulk redirects 相关路径 → 标 dirty</li><li>事件推进聚合数组</li><li>500ms 定时器到了，再 <code>handleFilesystemEvents</code><ul><li>更新 files</li><li>再 <code>updateBuildMatches</code></li><li>该重建的重建</li></ul></li></ol><p class="follow">失败会打错误，但尽量继续服务（注释：下次改配置还会再解析）。</p><p class="k">人话</p><p class="follow">第九步是开机盘点；第十一步是派人站在仓库门口，以后进出货都汇报，并攒一波再记账。</p></div></li>
<li class="step plain"><div class="body"><h5>11.3 注册 WebSocket upgrade（只注册，等请求才跑）</h5><p>挂在主站 <code>this.server</code> 上：</p><pre class="tree">this.server.on('upgrade', async (req, socket, head) =&gt; {
  await this.startPromise; // 整场启动没完就先等
  // 再选后端，proxy.ws(...)
});</pre><p class="k">和普通 HTTP 的区别</p><ul><li>不会完整走 middleware + phase 那套 <code>serveProjectAsNowV2</code></li><li>目标是尽快把连接转到一个会 WebSocket 的后端</li></ul><p class="k">选后端的优先级（大意）</p><ol><li>多服务 / sidecar → 按路径或 routes 找到对应 service → <code>proxy.ws</code> 过去；找不到 → 掐掉连接（<code>socket.destroy</code>）</li><li>有框架开发服务器地址（<code>devProcessOrigin</code>，如 next）→ 直接 <code>proxy.ws</code> 过去。Next 热更新（HMR）典型走这条</li><li>否则扫 <code>buildMatches</code> → 谁能 <code>startDevServer</code> 给出 port → <code>proxy.ws</code> 到该 port（例如某些持久化的 Python 服务）</li><li>都没有 → destroy</li></ol><p class="k">人话</p><p class="follow">手机/浏览器要聊 WebSocket，CLI 当前台接线员，接到 next 或某个服务上，自己不当聊天室。</p></div></li>
<li class="step plain"><div class="body"><h5>11.4 和前后步的边界</h5><table class="pair"><thead><tr><th></th><th>本步做了什么</th><th>还没做什么</th></tr></thead><tbody><tr><td>Watcher</td><td>已启动并 ready</td><td>具体某次保存触发的重建细节可到「运行期文件变更」再挖</td></tr><tr><td>WebSocket</td><td>回调已挂上</td><td>等浏览器真发 upgrade 才转发</td></tr><tr><td>前端 / 定时器</td><td>—</td><td><code>await devCommandPromise</code>、<code>scheduleBroker.start()</code>、打印地址 → 第十二步</td></tr></tbody></table><p class="follow">注意：主站第五步就已经 listen，所以理论上 upgrade 可能较早到达；回调里会先 <code>await this.startPromise</code>，启动没收尾就先等。</p></div></li>
</ol>

<div class="hl"><h5>第十一步结束时状态</h5><p><strong>已有</strong></p><ul><li><code>.vercel/cache</code> 目录</li><li>文件监视器就绪；之后增删改会聚合处理</li><li>主站 upgrade 监听器已注册</li></ul><p><strong>还没有（紧接着第十二步）</strong></p><ul><li>确认业务进程 Promise 已结束</li><li><code>functionDispatchReady = true</code></li><li><code>scheduleBroker.start()</code>（定时器真正开始按表跑）</li><li>打印 Local resources / Available at</li></ul></div>

<div class="hl"><h5>一句话</h5><p>第十一步 = 开始盯文件变化（合并事件后更新匹配/重建），并挂上 WebSocket 升级转发（优先 service，其次 next，再次 builder 端口）；整店「宣布营业」和定时器上发条还在下一步。</p></div>

###### 12. 就绪收尾（实现细节）

<p class="lead">第十一步挂好 Watcher 和 upgrade 之后，<code>_start</code> 进入收尾：等业务进程真正就绪，打开函数派发开关，给定时器上发条，再打印资源地址。这一步做完，<code>startPromise</code> 才会成功结束——整场本地启动算正式完成。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>12.0 先搞懂几个词</h5><table class="pair"><thead><tr><th>词</th><th>人话</th></tr></thead><tbody><tr><td><code>devCommandPromise</code></td><td>第八步里启动业务进程时记下的那张「跑完没有」的 Promise（<code>runDevCommand</code> 或 <code>orchestrator.startAll</code>）</td></tr><tr><td><code>functionDispatchReady</code></td><td>布尔开关：为 true 后，才允许按「正式就绪」去派发函数类工作（之前可能还在启动）</td></tr><tr><td><code>scheduleBroker.start()</code></td><td>第三步就建好的定时调度器，现在才开始按计划触发</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>12.1 等待业务进程就绪</h5><pre class="tree">await devCommandPromise;
if (this.stopping) return;</pre><p class="k">含义</p><ul><li>普通项目：等 Development Command（如 next）起来并记下地址</li><li>多服务：等 Orchestrator 把各 service <code>startAll</code> 完</li><li>若没有业务命令，这个 Promise 可能一开始就是空/已完成，await 立刻过</li></ul><p class="follow">若等待期间你已 Ctrl+C（<code>stopping</code>），直接 return，不再 start 定时器、也不再打印营业信息。</p><p class="k">人话</p><p class="follow">后厨（框架/多服务）没喊「好了」之前，先别宣布全面营业、也别让闹钟开始响。</p></div></li>
<li class="step plain"><div class="body"><h5>12.2 打开函数派发就绪标志</h5><pre class="tree">this.functionDispatchReady = true;</pre><p class="follow">启动过程中某些队列/函数派发会看这个标志，避免「店还没收拾完就往厨房扔单」。设为 true 表示：匹配表、资源口、业务进程这条启动链已经走到可派发阶段。</p></div></li>
<li class="step plain"><div class="body"><h5>12.3 定时器真正开始跑：scheduleBroker.start()</h5><p>第六步只 listen 了 Schedules API 端口并发布 session；第三步只 <code>new</code> 了 <code>ScheduleBroker</code>。按 cron/计划去触发，是这一行才开始的：</p><pre class="tree">this.scheduleBroker.start();</pre><p class="follow">之后到期会走之前绑好的 <code>dispatchSchedule</code>：</p><ul><li>入队 → 本机 <code>QueueBroker</code></li><li>或 HTTP 打主站某个 path（可带 <code>CRON_SECRET</code>）</li></ul><p class="follow">所以：不是「一 listen 4784 就开始响闹钟」，而是全面就绪后才上发条。</p></div></li>
<li class="step plain"><div class="body"><h5>12.4 打印本地资源地址</h5><pre class="tree">Local resources:
  Vercel Queues → queueOrigin（如 http://127.0.0.1:4782）
  Vercel Schedules → schedulesOrigin
  Runtime Cache → runtimeCache 的 direct 地址</pre><p class="follow">告诉你 SDK/调试该打哪些本机口（第六步开的那三个）。</p></div></li>
<li class="step plain"><div class="body"><h5>12.5 打印 Available at（单项目）</h5><pre class="tree">if (!this.orchestrator?.hasServices()) {
  output.ready(`Available at ${link(addressFormatted)}`);
}</pre><ul><li>普通单项目：这里打印主站门牌（第五步的 <code>_address</code>，常被规范成 localhost）</li><li>多服务：第八步起 Orchestrator 时往往已经按服务打印过 Available at，这里就不再重复</li></ul><p class="k">人话</p><p class="follow">单店在门口挂「本店营业」；连锁店开张时各分店地址早就贴过了。</p></div></li>
<li class="step plain"><div class="body"><h5>12.6 这一步结束后意味着什么？</h5><p><code>_start</code> 函数到此 return → <code>startPromise</code> 成功结束。</p><p class="follow">之后：</p><ol><li>卡在 <code>await this.startPromise</code> 上的 HTTP / WebSocket 可以继续往下处理</li><li><code>dev.ts</code> 里的 <code>await devServer.start(...)</code> 返回</li><li>若开了 <code>--tunnel</code>，才会再去接公网隧道（那是可选支路，主清单里可先当「启动后的附加项」）</li><li>进程留在事件循环里：接请求（第十三步）、资源口 API（第十四步）、文件变更（第十七步）等，直到信号关机（第十八步）</li></ol></div></li>
</ol>

<div class="hl"><h5>第十二步结束时状态</h5><p>启动期到此齐活：</p><table class="pair"><thead><tr><th>能力</th><th>状态</th></tr></thead><tbody><tr><td>主站</td><td>已 listen，可正式处理请求</td></tr><tr><td>队列 / 缓存 / 定时 API 端口</td><td>已 listen</td></tr><tr><td>业务进程</td><td>已就绪（或无需）</td></tr><tr><td><code>buildMatches</code> / watcher / upgrade</td><td>已具备</td></tr><tr><td>定时调度</td><td>已 start</td></tr><tr><td>终端</td><td>已打印资源地址（及单项目 Available at）</td></tr><tr><td><code>startPromise</code></td><td>已完成</td></tr></tbody></table></div>

<div class="hl"><h5>一句话</h5><p>第十二步 = 等业务进程就绪 → 打开函数派发开关 → 启动定时调度 → 打印队列/缓存/定时与 Available at；至此 <code>vercel dev</code> 启动链结束，进入长期运行接客阶段。</p></div>

###### 13. 运行期 HTTP 请求路由（超详细重写）

<p class="lead">范围：从主站收到一次 HTTP request，到把响应写回客户端。不含：独立资源口 478x（十四）、队列/定时语义展开（十五）、WebSocket（十六）。</p>
<p class="follow">涉及文件（主线）：</p>
<pre class="tree">CLI：server.ts → devServerHandler / serveProjectAsNowV2 / proxyPass
函数：@vercel/node → start-dev-server.ts → fork → dev-server.mts → serverless-handler.mts（含形态 C 的 listen stub）</pre>
<p class="follow">第五步已让 <code>this.server = http.createServer(this.devServerHandler)</code> listen。操作系统把连接交给 Node 后，进入下面各层。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>第 0 层：请求怎样进到「第十三步」</h5><p class="k">0.1 devServerHandler 逐步</p><table class="pair"><thead><tr><th>顺序</th><th>做什么</th><th>失败/命中时</th></tr></thead><tbody><tr><td>1</td><td><code>handleSchedulesProxyRequest</code></td><td>命中 schedules 主站别名 → 处理完 return（不等 <code>startPromise</code>，方便容器 boot 注册）</td></tr><tr><td>2</td><td><code>await this.startPromise</code></td><td>启动未完成则等；启动失败 → <code>res.destroy()</code>，return</td></tr><tr><td>3</td><td><code>generateRequestId(podId)</code></td><td>—</td></tr><tr><td>4</td><td><code>stopping?</code></td><td>设 <code>Connection:close</code>，发 404，return</td></tr><tr><td>5</td><td>debug 打 METHOD url</td><td>—</td></tr><tr><td>6</td><td><code>getVercelConfig()</code></td><td>可能顺带刷新 env/函数发现等</td></tr><tr><td>7</td><td><code>serveProjectAsNowV2(...)</code></td><td>抛错 → console + 未结束则 500</td></tr></tbody></table><p class="follow">从这里开始进入本步主体。</p><p class="k">0.2 serveProjectAsNowV2 的参数含义</p><pre class="tree">serveProjectAsNowV2(req, res, requestId, vercelConfig, routes?, callLevel = 0)</pre><ul><li><code>routes</code>：默认整份 <code>vercelConfig.routes</code>；递归时可能换成某次 build 自带的 routes</li><li><code>callLevel</code>：0 = 浏览器原始请求；+1 = 内部再走一圈（很多早退只在 0 执行）</li></ul></div></li>
<li class="step plain"><div class="body"><h5>第 1 层：早退与规范化（进入业务路由前）</h5><p>以下默认强调 <code>callLevel === 0</code>。</p><p class="k">1.1 Schedules 别名（再挡一次）</p><p class="follow">与 handler 入口同类：<code>/_svc/_schedules/&lt;token&gt;/...</code> 命中则处理完 return。</p><p class="k">1.2 双斜杠规范化</p><p class="follow"><code>url.parse(req.url)</code>，pathname 含 <code>//</code>：</p><pre class="tree">location = pathname 把连续 / 压成单个 /  + 保留 search</pre><table class="pair"><thead><tr><th>method</th><th>行为</th><th>细节</th></tr></thead><tbody><tr><td>GET</td><td><code>sendRedirect(..., 301)</code> 后 return</td><td>浏览器再请求干净 URL；地址栏变干净</td></tr><tr><td>非 GET</td><td><code>req.url = location</code>，继续</td><td>同一次请求内改写，body 仍在；避免 301 丢 POST / 变 GET</td></tr></tbody></table><p class="k">1.3 队列主站别名</p><p class="follow">前缀：<code>/_svc/_queues/</code> + 本次进程 <code>resourceProxyToken</code>（第三步 <code>randomBytes</code>）。</p><pre class="tree">路径以此前缀开头？
  → Bearer 校验（timing-safe 比 vc-dev-token）
       失败 → 401 + WWW-Authenticate
       成功 → pathname 去掉前缀后 handleQueuesRoute → return</pre><p class="follow">普通 <code>/</code>、<code>/about</code>、<code>/api/x</code> 不会进。</p><p class="k">1.4 缓存主站别名</p><p class="follow">前缀：<code>/_svc/_cache/</code> + token。同样 401 或 <code>handleRuntimeCacheRoute</code> → return。</p><p class="k">1.5 Bulk redirects</p><p class="follow">仅 <code>callLevel===0</code> 且已加载 <code>bulkRedirects</code> 表：</p><pre class="tree">resolveBulkRedirect(表, url, host)
  命中 → sendRedirect(status, location) → return</pre><p class="follow">模拟「CDN 上最先跑的大批量跳转」；内部 rewrite 再进来不再跑。</p><p class="k">1.6 多服务路径代理</p><p class="follow">仅 <code>callLevel===0</code> 且有 orchestrator：</p><pre class="tree">getServiceForRoute(pathname) → service?
  有 → 写 getProxyHeaders 到 req
     → setResponseHeaders
     → proxyPass → http://service.host:port
     → return</pre><p class="k">1.7 请求期刷新能力 + 等阻塞构建</p><pre class="tree">callLevel===0 → updateBuildMatches(vercelConfig)   // 文件可能刚变
若 blockingBuildsPromise 存在 → await   // 第十/十七步挂起的必先 build</pre><p class="follow">debug 会打：<code>Waiting for builds to complete before handling request</code>。</p><p class="k">1.8 为本轮路由准备的局部状态</p><p class="follow">在进 middleware 前，代码还会准备：</p><ul><li><code>getReqUrl(routeResult)</code>：用 dest + query 拼下次 URL</li><li><code>handleMap</code>：把 routes 拆成 miss/hit/error/filesystem…</li><li><code>phases = [null, 'filesystem']</code></li><li><code>prevUrl</code>、<code>prevHeaders</code>、<code>requestTransforms</code>、<code>responseTransforms</code></li><li><code>match = null</code>、<code>routeResult = null</code></li></ul><p class="follow">这些变量贯穿 middleware 之后的 phase 循环与最终 serve。</p></div></li>
<li class="step plain"><div class="body"><h5>第 2 层：Middleware 链（协议头驱动）</h5><p class="k">2.1 列表从哪来</p><pre class="tree">middlewares = [...buildMatches.values()].filter(m => m.config?.middleware === true)</pre><p class="follow">来自第九步登记；按 Map 迭代顺序（声明顺序）串行。</p><p class="k">2.2 单个 middleware 的完整生命周期</p><p class="follow">对每一个：</p><p class="k">① 调用 builder.startDevServer</p><p class="follow">传入：<code>files</code>、<code>entrypoint</code>、<code>workPath</code>、<code>repoRoot</code>、<code>config</code>（含 projectSettings + middleware 配置）、<code>meta</code>：</p><ul><li><code>isDev: true</code></li><li><code>requestUrl: req.url</code>（matcher 要用）</li><li><code>env</code>：经 <code>getBuilderDevEnv</code> 的 <code>runEnv</code>（含队列/缓存等）</li><li><code>devCacheDir</code>、资源 meta 等</li></ul><p class="k">② 返回值三种</p><table class="pair"><thead><tr><th>返回</th><th>含义</th><th>CLI</th></tr></thead><tbody><tr><td>无 <code>startDevServer</code> / 未返回有效结果</td><td>跳过</td><td>continue 下一个</td></tr><tr><td><code>null</code>（常见于 matcher 未命中）</td><td>本文件不管这条请求</td><td>continue</td></tr><tr><td><code>{ port, pid, shutdown }</code></td><td>临时服务已起</td><td>进入 ③</td></tr></tbody></table><p class="follow"><code>@vercel/node</code> 里：用 matcher 正则测 <code>new URL(requestUrl).pathname</code>，不匹配直接 return null。</p><p class="k">③ 构造发往临时端口的请求</p><ul><li>把 Node headers → Fetch Headers</li><li>合并 <code>getProxyHeaders(req, requestId, true)</code>（middleware 场景第三个参数 true）</li><li>path 用当前 <code>req.url</code> 解析出的 path（重要：前面 middleware 可能已 rewrite）</li><li><code>directFetch(http://127.0.0.1:${port}${path}, { method, headers, redirect:'manual' })</code></li></ul><p class="k">④ 读响应</p><ul><li>body → Buffer</li><li><code>status===500</code> 且 body 空 → <code>EDGE_FUNCTION_INVOCATION_FAILED</code> 500，整次请求结束</li><li>否则 <code>res.statusCode = middlewareRes.status</code></li></ul><p class="k">⑤ 扫响应头（协议核心）</p><p class="follow">跳过：<code>date</code>、<code>connection</code>、<code>content-length</code>、<code>transfer-encoding</code>。对其它每个头：</p><table class="pair"><thead><tr><th>头</th><th>动作</th></tr></thead><tbody><tr><td><code>x-middleware-next</code></td><td>值为 <code>'1'</code> → <code>shouldContinue = true</code></td></tr><tr><td><code>x-middleware-rewrite</code></td><td>记下 <code>rewritePath</code>，且 <code>shouldContinue = true</code></td></tr><tr><td><code>content-type</code></td><td>记下，短路写 body 时用</td></tr><tr><td>其它</td><td><code>applyChainResponseHeader(res, …)</code> 且 <code>req.headers[name]=value</code></td></tr></tbody></table><p class="follow"><code>applyOverriddenHeaders</code> 会处理「中间件覆盖请求头」一类逻辑后再进入上面循环。</p><p class="follow">头谁产生？</p><ul><li>用户调用 <code>next()</code> → 库内 <code>headers.set('x-middleware-next','1')</code></li><li>用户调用 <code>rewrite(dest)</code> → 库内 <code>headers.set('x-middleware-rewrite', String(dest))</code></li><li>用户 <code>Response.redirect</code> / 裸 <code>new Response</code> 且不调 next/rewrite → 没有这两头 → 必短路</li></ul><p class="k">⑥ 分支</p><p class="follow">短路（<code>!shouldContinue</code>）：</p><pre class="tree">setResponseHeaders
有 body → content-length + 可选 content-type → res.end(body)
无 body → res.end()
return  // 不再跑后续 middleware / phase / 页面 / API</pre><p class="follow">继续 + 有 <code>rewritePath</code>：</p><pre class="tree">prevUrl = rewritePath
before = req.url
若 rewritePath 是绝对 URL：
  origin === this.address.origin
    → req.url = 去掉 origin 后的路径（空则 '/'）
    → prevUrl 同步
  否则（外域）
    → setResponseHeaders
    → proxyPass(req, res, rewritePath)  // 绝对 URL 当 target
    → return
否则（相对/偏 query）：
  → 保留原 pathname，用 rewrite 的 search 覆盖
  → req.url = format(...)</pre><p class="follow">继续 + 仅 next：不改路径，进入下一个 middleware 或 phase。</p><p class="k">⑦ finally</p><p class="follow">有 <code>middlewarePid</code> → <code>killBuilderDevServer</code>。源码 TODO：希望缓存 middleware 进程，避免每请求重启。</p><p class="k">⑧ startDevServer 抛错</p><p class="follow"><code>ENOENT</code> 会改成「command not found」文案；<code>prettyError</code> 后发 <code>MIDDLEWARE_INVOCATION_FAILED</code> 500 并 return。</p><p class="k">2.3 Middleware 在子进程里（加深）</p><p class="follow">与函数共享 builder 能力：fork → <code>dev-server.mts</code>：</p><ul><li><code>config.middleware===true</code> 时，按项目设置/配置解析 edge vs node</li><li>Edge → <code>createEdgeEventHandler</code></li><li>Node → <code>createServerlessEventHandler</code>，且 <code>isMiddleware: true</code>、常 <code>shouldAddHelpers: false</code></li><li><code>isMiddleware</code> 时 Web 适配：把 default 导出挂到所有 <code>HTTP_METHODS</code> 上再进 bridge</li></ul><p class="follow">最终 CLI 的 fetch 打到外层 port，中间件返回的 Response 头原样成为上面协议判定的输入。</p></div></li>
<li class="step plain"><div class="body"><h5>第 3 层：Phase 路由循环（找 dest + match）</h5><p>Middleware 全部结束后（或没有 middleware）：</p><p class="k">3.1 主循环</p><pre class="tree">for phase in [null, 'filesystem']:
  phaseRoutes = handleMap.get(phase)
  routeResult = await devRouter(prevUrl, method, phaseRoutes, ..., missRoutes, phase)
  累积 requestTransforms / responseTransforms
  若 routeResult.continue：
    有 dest → prevUrl = getReqUrl(routeResult)
    有 headers → prevHeaders 更新
  若 match 到 service destination → delegateToService → return
  若 routeResult.isDestUrl（外链）：
    混合 query → proxyPass(绝对 destUrl) → return
  match = await findBuildMatch(buildMatches, files, dest, ...)
  exitWithStatus(...) 若已能结束（纯 status/redirect）→ return
  无 match 且有 missRoutes：
    再 devRouter(..., 'miss')
    再 findBuildMatch
    再 exitWithStatus?
  有 match 且有 hitRoutes：
    再 devRouter(..., 'hit')（保留原 status）
    累积 transforms
  statusCode = routeResult.status
  有 match → break 出 for
  phase==null 且没有 filesystem routes → break（跳过空 filesystem）</pre><p class="k">3.2 循环后仍无 match</p><p class="follow">跑 error phase：再 <code>devRouter</code> + <code>findBuildMatch</code>；有则用错误页对应的 match；无 dest 的纯 status 也可 <code>exitWithStatus</code>。</p><p class="k">3.3 仍无 routeResult</p><p class="follow">抛内部错误 <code>DEV_INTERNAL_NO_ROUTE_RESULT</code>（理论上不应到这）。</p><p class="k">3.4 名词</p><table class="pair"><thead><tr><th>词</th><th>含义</th></tr></thead><tbody><tr><td><code>devRouter</code></td><td>按当前 phase 的 routes 规则，把 URL 规则匹配成 dest/status/headers…</td></tr><tr><td><code>findBuildMatch</code></td><td>用 dest 在第九步的 <code>buildMatches</code> + files 里找能 serve 的入口</td></tr><tr><td><code>exitWithStatus</code></td><td>路由结果已足够结束响应（不必再找文件）时提前退出</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>第 4 层：把路由结果落到响应，再分流</h5><p class="k">4.1 写头与钉死 status</p><pre class="tree">for (headers of routeResult) res.setHeader
若有 statusCode：
  Object.defineProperty(res, 'statusCode', { get: 固定值, set: 忽略 })
  // 防止后续 http-proxy 改掉路由指定的状态码</pre><p class="follow"><code>requestPath</code> = dest 去掉前导 <code>/</code>。</p><p class="k">4.2 分支一：!match —— 普通页面主路径</p><pre class="tree">有 this.devProcessOrigin（第八步 next 等）？
  是：
    getProxyHeaders 写入 req
    setResponseHeaders
    把 req.url 的 pathname 换成 dest，合并 route query
    prepareTransforms
    proxyPass → devProcessOrigin
    return
  否：
    （404 且 phase==miss）或 目录 listing 失败
      → send404
    return</pre><p class="follow">细节：CLI 零渲染，HTML/RSC 全在框架进程；<code>proxyPass(..., ignorePath=false)</code> 保留路径信息给上游；目录 listing 是无前端时的退化体验。</p><p class="k">4.3 分支二：有 match —— build 自带 routes 时可递归</p><pre class="tree">buildRequestPath = match 有 null 键的 buildResult ? null : requestPath
buildResult = match.buildResults.get(buildRequestPath)
若 buildResult.routes 非空：
  拼 newUrl（dest + query）
  matchedRoute = devRouter(newUrl, method, buildResult.routes)
  若 matchedRoute.found &amp;&amp; callLevel===0：
    req.url = newUrl
    await serveProjectAsNowV2(..., buildResult.routes, callLevel+1)
    return</pre><p class="follow">用于「某次构建产出了自己的子路由表」。<code>callLevel+1</code> 后许多 <code>callLevel===0</code> 早退不再执行。</p></div></li>
<li class="step plain"><div class="body"><h5>第 4 层 · 4.4 分支三：有 match —— startDevServer（函数主路径）</h5><p class="k">4.4.1 CLI：startBuildMatchDevServer</p><pre class="tree">try:
  devServerResult = await startBuildMatchDevServer(match, requestPath)
catch:
  ENOENT → 改成 command not found 文案
  prettyError
  sendError NO_RESPONSE_FROM_FUNCTION 502
  return
若 result 为空：
  debug Skipping startDevServer
  落入 4.5 asset 路径
若有 result：
  requestId = generateRequestId(podId, true)  // 带假 region dev1
  登记 shutdownCallbacks[pid]
  若 !persistent：
    res.once('close', () => killBuilderDevServer(pid))
  合并 route query 到 req.url
  写 getProxyHeaders
  prepareTransforms + setResponseHeaders
  proxyPass → http://127.0.0.1:${port}  (ignorePath=false)
  return</pre><p class="follow"><code>persistent</code>：部分 builder 跨请求复用进程；否则每个请求起停（middleware 也类似）。</p><p class="k">4.4.2 @vercel/node：startDevServer 父进程</p><ul><li>读 entrypoint、static config、bunVersion 等决定 runtime（node/bun）</li><li>middleware 时做 matcher，不匹配 return null</li><li>找 tsconfig/package.json；TS/JS 准备 transpile 配置（allowJs、noEmit；ESM 时 module/nodenext 等）</li><li><code>forkDevServer({ workPath, entrypoint, tsConfig, meta, env… })</code></li><li><code>readDevServerMessage(child)</code> 等到子进程报 port</li><li>返回 <code>{ port, pid, shutdown }</code></li><li>shutdown：Node 用 IPC 发 <code>'shutdown'</code>；失败则 <code>treeKill</code>；bun 用 SIGTERM</li></ul><p class="follow">父进程仍然不执行用户 handler。</p><p class="k">4.4.3 子进程 dev-server.mts：外层 HTTP</p><p class="follow">启动 <code>main()</code>：</p><ul><li>读 env：<code>VERCEL_DEV_ENTRYPOINT</code>、<code>VERCEL_DEV_CONFIG</code>、<code>VERCEL_DEV_BUILD_ENV</code>、<code>VERCEL_DEV_PORT</code>…</li><li>外层 <code>createServer(onDevRequest)</code> → <code>listen(127.0.0.1, requestedPort||0)</code></li><li><code>createEventHandler(entrypoint, config)</code> 得到 <code>handleEvent</code></li><li>middleware/edge → Edge handler</li><li>否则根据是否 Web exports / streaming → <code>createServerlessEventHandler</code></li><li>通过 <code>process.send(address)</code> 或 log 把外层地址告诉父进程</li></ul><p class="follow"><code>onDevRequest</code>（外层每请求）：</p><ul><li>若初始化 handler 失败过 → <code>process.exit(1)</code>（对齐线上 bridge）</li><li>若配置了 <code>publicDir</code> 且文件存在 → 直接读文件返回</li><li><code>handleEvent(req)</code> → <code>{ status, headers, body }</code></li><li>写回外层 res（删 transfer-encoding；set-cookie 特殊处理；body 可以是 Buffer 或 stream）</li></ul><p class="follow">IPC：shutdown / SIGTERM → <code>onExit</code> → exit。</p><p class="k">4.4.4 createServerlessEventHandler：内层 + 再代理</p><pre class="tree">设置 globalThis[@vercel/request-context].waitUntil = awaiter.waitUntil
userCode = await compileUserCode(入口)   // ← A/B/C 判定在这里
{ url: 内层URL, onExit } = await createServerlessServer(userCode)
  // userCode 是 function → createServer(fn) 再 listen(0)
  // userCode 是 Server（形态 C）→ 直接 listen(该 Server, 0)
返回的 handleEvent(外层收到的 req)：
  序列化 body
  undiciRequest(内层URL + path, { method, headers, body })
    headers.host 用 x-forwarded-host
  读内层响应 → streaming 则 pipe body，否则读成 Buffer
  返回 { status, headers, body } 给外层 onDevRequest</pre><p class="follow">所以一次函数请求的跳数是：</p><pre class="tree">浏览器 → CLI:3000 → proxyPass → 外层:P1 → undici → 内层:P2 → 你的代码</pre></div></li>
<li class="step plain"><div class="body"><h5>第 4 层 · 4.4.5 compileUserCode：A / B / C 判定（含形态 C 杜绝自监听）</h5><p class="k">步骤 0：在 import 前安装 Fake Listen（为形态 C）</p><pre class="tree">const originalListen = http.Server.prototype.listen;
http.Server.prototype.listen = function () {
  server = this;                    // 俘获 Express 的 http.Server
  http.Server.prototype.listen = originalListen; // 只 stub「下一次」
  serverFound();
  return this;                      // 不调用 originalListen → 不绑业务端口
};
try {
  listener = await import(entrypointURL);
} catch (e) {
  http.Server.prototype.listen = originalListen; // 失败也恢复
  throw e;
}</pre><p class="follow">业务写：</p><pre class="tree">app.listen(3000, () => console.log('on 3000'));</pre><p class="follow">实际：</p><ul><li>不会 <code>listen(3000)</code></li><li>不会跑成功回调里的 <code>console.log</code>（假 listen 直接 return）</li><li><code>3000</code> 参数被忽略</li><li><code>server</code> 变量指向 Express 底层 Server</li></ul><p class="follow">若 import 时同步就调了 listen，<code>server</code> 立刻有值。若 listen 在异步稍后才调，后面还有最多 1s 等待 <code>serverFound</code>。</p><p class="k">步骤 1：剥 default</p><p class="follow">最多剥 5 层 <code>listener.default</code>（TS→JS 常见套娃）。</p><p class="k">步骤 2：形态 B？Web Handlers</p><p class="follow">条件：<code>isMiddleware</code> 或存在 GET|POST|… 导出或有 <code>fetch</code>。则：</p><ul><li>restore 真 listen（若还没恢复）</li><li>middleware：把同一 listener 填进所有 <code>HTTP_METHODS</code></li><li>有 <code>fetch</code>：所有 method 指向 <code>listener.fetch</code></li><li><code>getWebExportsHandler</code> → 返回 Web→Node 桥接后的 handler 函数（不是 Server）</li></ul><p class="k">步骤 3：形态 A？裸 function</p><p class="follow"><code>typeof listener === 'function'</code>：</p><ul><li>restore listen</li><li>返回包装：<code>shouldAddHelpers</code> 且没有 <code>listener.listen</code>（排除 Express app）时 <code>addHelpers</code></li><li>再 <code>listener(req,res)</code></li></ul><p class="follow">Express app 也是 function，但通常带 <code>.listen</code>，因此不加 Vercel helpers，并会落到形态 C（若 stub 抓到了 server）或依赖 wait。</p><p class="k">步骤 4：形态 C？俘获到的 Server</p><pre class="tree">若还没有 server → 最多等 1s
restore listen
若 server 存在 → return server   // 关键：返回 http.Server 实例
否则 → throw Can't detect way to handle request</pre><p class="follow"><code>createServerlessServer(userCode)</code>：</p><pre class="tree">若 userCode 是 function → createServer(userCode) 再 listen(0)
若 userCode 是 Server   → 直接 listen(这个 Server, 0)   // 形态 C</pre><p class="follow">形态 C 端口结论：</p><table class="pair"><thead><tr><th>谁</th><th>端口</th></tr></thead><tbody><tr><td>业务 <code>app.listen(3000)</code></td><td>永不生效（假 listen）</td></tr><tr><td>内层真正 bind</td><td>运行时 <code>listen(..., port: 0)</code> 系统分配</td></tr><tr><td>CLI 代理目标</td><td>外层 port（子进程 listen 后 IPC 上报）</td></tr></tbody></table><p class="follow">整条形态 C：</p><pre class="tree">假 listen 交出 Server
  → createServerlessServer(Server) 随机绑内层口
  → 外层 handleEvent undici 打内层
  → Express 路由执行
  → 外层写回 → CLI proxy → 浏览器</pre></div></li>
<li class="step plain"><div class="body"><h5>第 4 层 · 4.4.6 Edge 函数/中间件</h5><p>不走 Node <code>compileUserCode</code> 的 A/B/C，而走 Edge 运行时加载；对外仍是「某个 port 上的 HTTP」，CLI 侧无感，仍是 <code>proxyPass</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>第 4 层 · 4.5 分支四：asset / 再转 next / Lambda / 404</h5><p><code>startDevServer</code> 跳过或未实现时：</p><pre class="tree">foundAsset = findAsset(match, requestPath)
没有 &amp;&amp; callLevel==0：
  triggerBuild(...)
  再 findAsset
若有 devProcessOrigin 且（无 asset 或 asset 不是 Lambda）：
  proxyPass → next   // 静态也常交给框架
  return
无 asset → 404
有 asset：
  FileFsRef → serveStaticFile（磁盘）
  FileBlob  → res.end(data)
  Lambda    → rawBody + invoke asset.fn（旧路径）</pre></div></li>
<li class="step plain"><div class="body"><h5>第 5 层：proxyPass 实现</h5><pre class="tree">devServer.proxy.web(req, res, { target: dest, ignorePath }, err => {
  clearResponseTransforms(req)
  若未 headersSent → sendError FUNCTION_INVOCATION_FAILED
})</pre><ul><li>构造于第三步的 httpProxy（<code>changeOrigin</code>、<code>ws</code>、<code>xfwd</code>）</li><li><code>proxyRes</code>：强制 <code>server: Vercel</code>；应用挂起的 responseTransforms</li><li>用于：next、函数外层、外域 rewrite、多 service</li><li>不是 Next 内部 API</li></ul></div></li>
<li class="step plain"><div class="body"><h5>第 6 层：四条端到端故事（对照实现）</h5><p class="k">6.1 页面</p><pre class="tree">GET /about
  早退全 miss → middleware next → phase 无 match
  → proxyPass(devProcessOrigin) → next 渲染</pre><p class="k">6.2 函数形态 A</p><pre class="tree">POST /api/hello
  → match → startDevServer → fork
  → compileUserCode：function(req,res) → 内层 createServer(fn)+listen(0)
  → CLI→外层→undici→内层→handler</pre><p class="k">6.3 函数形态 C</p><pre class="tree">请求打到 Express 入口文件对应的 match
  → fork → import 时 app.listen(3000) 进假 listen，Server 被俘获，3000 不绑
  → createServerlessServer(Server) → listen(0)
  → CLI→外层→内层 Express</pre><p class="k">6.4 Middleware 短路</p><pre class="tree">未登录 → Response.redirect → 无协议头
  → !shouldContinue → 307 直接回浏览器</pre></div></li>
<li class="step plain"><div class="body"><h5>第 7 层：总流程图</h5><pre class="tree">devServerHandler
 ├─ schedules 别名（可不等 start）
 ├─ await startPromise
 └─ serveProjectAsNowV2(callLevel=0)
      ├─ // 规范化（GET 301 / 其它改 url）
      ├─ 队列/缓存别名 → 本机资源 handler → END
      ├─ bulk redirect → END
      ├─ 多服务 proxyPass → END
      ├─ updateBuildMatches + await blocking
      ├─ for middleware:
      │    startDevServer → fetch → 读 next/rewrite
      │    短路 END | 外域 proxy END | 改 url 继续
      ├─ for phase in [null, filesystem]:
      │    devRouter → findBuildMatch → miss/hit…
      ├─ 可选 error phase
      ├─ 写 route headers / 钉 status
      ├─ !match → next 或 404 → END
      ├─ build 子 routes → 可选 callLevel+1 递归
      ├─ startDevServer?
      │    └─ @vercel/node: fork → 外层+内层
      │         compileUserCode: B Web | A fn | C stub listen→Server
      │         proxyPass 外层 → END
      └─ asset / triggerBuild / next / Lambda / 404 → END</pre></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第十三步从主站 handler 开始，经早退、按协议头串行 middleware、分 phase 找 match，再把流量交给 next 或 <code>@vercel/node</code> 双端口函数运行时；函数侧用 Fake Listen 废掉业务 <code>listen(端口)</code>，俘获 Express Server 后改由运行时随机绑口，最终经 CLI <code>proxyPass</code> 回到浏览器。</p></div>

###### 14. 资源端口直打（实现细节）

<p class="lead">第十三步是浏览器打主站（如 <code>:3000</code>）。还有一条并行入口：SDK / 工具直接打第六步开的独立端口（默认约 4782 队列、4783 缓存、4784 定时）。</p>
<p class="follow">处理函数和主站别名是同一套（<code>handleQueuesRoute</code> / <code>handleRuntimeCacheRoute</code> / <code>handleSchedulesRoute</code>），只是进门方式不同。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>14.0 两条进门方式对比</h5><table class="pair"><thead><tr><th></th><th>主站别名（第十三步早退）</th><th>资源口直打（本步）</th></tr></thead><tbody><tr><td>地址例子</td><td><code>localhost:3000/_svc/_queues/&lt;token&gt;/...</code></td><td><code>127.0.0.1:4782/api/v3/topic/...</code></td></tr><tr><td>谁常用</td><td>只能访问主站的容器等</td><td>本机 SDK（第七步注入的 BASE_URL）</td></tr><tr><td>Server</td><td>主站 <code>this.server</code></td><td><code>queueServer</code> / <code>runtimeCacheServer</code> / <code>schedulesServer</code></td></tr><tr><td>鉴权</td><td>Bearer + 路径里的随机 token</td><td>Bearer + Host 必须是本机</td></tr></tbody></table><p class="follow">第七步注入的往往是 direct 地址，所以本地函数跑起来后，默认走本步这条。</p></div></li>
<li class="step plain"><div class="body"><h5>14.1 公共门禁：handleResourceServerRequest</h5><p>三个资源口一进来先过同一扇门：</p><ol><li>没有 <code>Authorization: Bearer vc-dev-token</code> → 401</li><li>Host 不是 <code>127.0.0.1</code> / <code>localhost</code>（带对应端口）→ 403（防被局域网乱打）</li><li>通过 → 把 pathname 交给具体 handler</li></ol><p class="follow">这里的 token 是固定开发串 <code>vc-dev-token</code>，不是第四步的 OIDC。</p></div></li>
<li class="step plain"><div class="body"><h5>14.2 Queues 口（默认 4782）</h5><p>进 <code>handleQueuesRoute</code>，路径落在 <code>/api/v3/topic/...</code>：</p><table class="pair"><thead><tr><th>请求</th><th>作用</th></tr></thead><tbody><tr><td><code>POST /api/v3/topic/{topic}</code></td><td>塞消息（enqueue），可读 delay / 保留时间 / 幂等头</td></tr><tr><td><code>POST .../consumer/{c}</code></td><td>pull 拉一批；没有消息 → 204</td></tr><tr><td><code>POST .../consumer/{c}/id/{id}</code></td><td>按 id 取</td></tr><tr><td><code>DELETE .../lease/{receipt}</code></td><td>ack 确认处理完</td></tr><tr><td><code>PATCH .../lease/.../visibility</code></td><td>延长「可见性/租约」</td></tr></tbody></table><p class="follow">具体 push 怎么调到函数、pull 工人怎么轮询，展开在第十五步；本步先记住：HTTP API 挂在这个端口上。</p></div></li>
<li class="step plain"><div class="body"><h5>14.3 Runtime Cache 口（默认 4783）</h5><p>进 <code>handleRuntimeCacheRoute</code>，前缀大致 <code>/v1/suspense-cache/</code>：</p><table class="pair"><thead><tr><th>请求</th><th>作用</th></tr></thead><tbody><tr><td>GET 某个 key</td><td>读缓存；没有 → 404（MISS）</td></tr><tr><td>写入 key</td><td>set（可带 ttl、tags）</td></tr><tr><td>DELETE key</td><td>删一条</td></tr><tr><td><code>POST .../revalidate?tags=...&amp;itemId=...</code></td><td>按 tag / 单 key 失效</td></tr></tbody></table><p class="follow">背后是第六步那个全项目共用的 <code>RuntimeCacheStore</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>14.4 Schedules 口（默认 4784）</h5><p>进 <code>handleSchedulesRoute</code>：</p><ul><li>查 session / info（session 不对可能 409）</li><li>注册、查询本地日程等 API（给 SDK / 容器在 boot 时用）</li></ul><p class="follow">到点触发仍由第十二步已 <code>start()</code> 的 <code>ScheduleBroker</code> 驱动；本步端口是「管理/注册日程」的 HTTP 面，不是闹钟本身每秒在这里响。</p><p class="follow">主站上的 schedules 别名在 handler 最前面就能进（甚至不等 <code>startPromise</code>），方便容器启动期注册。</p></div></li>
<li class="step plain"><div class="body"><h5>14.5 和主站别名是同一套逻辑</h5><pre class="tree">SDK → http://127.0.0.1:4782/... （直打，本步）
或 → http://localhost:3000/_svc/_queues/&lt;token&gt;/... （主站早退）
↓
都进 handleQueuesRoute → QueueBroker</pre><p class="follow">缓存、定时同理。</p><p class="follow">所以调试时看日志「打了 4782」还是「打了 3000/_svc/...」，只是入口不同，后面大脑是同一个。</p></div></li>
<li class="step plain"><div class="body"><h5>第十四步在运行期的位置</h5><pre class="tree">常驻进程
├─ :3000 页面 / API 路由 / _svc 别名 → 第十三步为主
├─ :4782 Queues API → 本步
├─ :4783 Runtime Cache API → 本步
└─ :4784 Schedules API → 本步</pre></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第十四步 = SDK 直连本机 4782/4783/4784，过 Bearer + 本机 Host 校验后，走与主站别名相同的队列/缓存/定时 HTTP 处理；这是「假平台资源」的默认接线方式。</p></div>

###### 15. 运行期队列投递 / 定时触发 / 缓存读写（实现细节）

<p class="lead">第十四步说的是「HTTP 打到哪个口」。第十五步说的是这些口后面真正发生的业务语义：消息怎么被消费、闹钟响了干什么、缓存命中/失效怎么算。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>15.0 三者在运行期的关系</h5><pre class="tree">你的函数 / next 里的代码
├─ 调 Queue SDK → enqueue / receive / ack
├─ 调 Cache SDK → get / set / revalidate
└─（平台侧）Schedule → 到点后由 ScheduleBroker 主动干活</pre><pre class="tree">Schedule 到期
├─ delivery=queue → 往 QueueBroker 塞消息 → 再走 push/pull
└─ delivery=path → HTTP 打主站某个路径（可带 CRON_SECRET）</pre><p class="follow">缓存相对独立：谁都可以读同一份 <code>RuntimeCacheStore</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>15.1 队列：Push 与 Pull</h5><p class="k">塞消息（enqueue）</p><p class="follow">无论直打 4782 还是主站 <code>_svc/_queues/...</code>，POST topic 后：</p><ol><li>消息进内存（可带 delay、保留时间、幂等键；重复幂等可能当重复）</li><li>找出 topic 匹配的 consumer group（第九/七步登记的函数订阅、或 service 订阅）</li><li>为每个 group 建投递状态</li></ol><p class="k">Push（平台主动推）</p><p class="follow">若 group 绑了「可调目标」（函数 dispatch 或 service origin）：</p><ul><li>无 delay → 尽快 <code>dispatchToConsumer</code></li><li>给目标发 POST，带 CloudEvents 风格头（如 <code>ce-type: com.vercel.queue.v2beta</code>、messageId、receipt、deliveryCount…）</li><li>状态变为 in-flight；失败/超时可按重试、最大投递次数处理</li><li>broker 后台还有 tick，扫 pending / 过期租约再推</li></ul><p class="follow">对应你配置里函数上的 <code>queue/v2beta</code> 一类触发：消息来了 → 本地自动调你的函数。</p><p class="k">Pull（工人自己拉）</p><p class="follow">工人（常驻进程）自己：</p><pre class="tree">POST .../consumer/{name} → 拿到一批消息（或 204 空）
处理业务…
DELETE .../lease/{receipt} → ack
或 PATCH visibility → 还要更多时间</pre><p class="follow">没有「前端用 messageId 轮询业务结果」的平台 API；messageId 是队列消息 id，业务结果要你自己存。</p></div></li>
<li class="step plain"><div class="body"><h5>15.2 定时：到期之后两条路</h5><p>第十二步已 <code>scheduleBroker.start()</code>，运行期到点调用 <code>dispatchSchedule</code>：</p><p class="k">A. type === 'queue'</p><pre class="tree">enqueue(topic, JSON 消息)
→ 进入 15.1 的 push/pull</pre><p class="follow">定时器 =「准时往队列丢活」。</p><p class="k">B. type === 'path'</p><pre class="tree">fetch(主站 origin + path)
Authorization: Bearer CRON_SECRET（若有）</pre><p class="follow">像真人访问那个 URL，会完整走第十三步路由（rewrite、函数、next…）。返回非 2xx 会当调度失败记下。</p></div></li>
<li class="step plain"><div class="body"><h5>15.3 缓存：共用一份 Store</h5><p>所有打到 Runtime Cache API 的请求，读写的是同一个 <code>RuntimeCacheStore</code>：</p><table class="pair"><thead><tr><th>操作</th><th>语义</th></tr></thead><tbody><tr><td>GET</td><td>有且未过期 → HIT 返回值；否则 MISS（404）</td></tr><tr><td>SET</td><td>写入 value，可选 ttl、tags</td></tr><tr><td>DELETE / revalidate</td><td>删 key 或按 tag 批量失效</td></tr></tbody></table><p class="follow">后台定时 tick 清过期条目。</p><p class="follow">为什么强调「一份」：多 service / 多个函数进程都经 HTTP 打这个口，本地才能模拟线上「一个部署一份 cache」，避免每进程自己一份导致跨服务永远读不到。</p></div></li>
<li class="step plain"><div class="body"><h5>15.4 和 OIDC、页面请求的边界</h5><ul><li>打开网页、普通 <code>/api</code> 业务 → 第十三步；不必然经过队列/缓存</li><li>只有代码/SDK 显式用了 Queues、Runtime Cache、或平台定时 → 才频繁走 14/15</li><li>OIDC 是调 AWS/AI Gateway 等时的项目身份，和 <code>vc-dev-token</code> 资源口鉴权不是一回事</li></ul></div></li>
<li class="step plain"><div class="body"><h5>15.5 一条组合例子</h5><pre class="tree">每天 9:00 Schedule 到期
→ delivery=queue，往 topic "jobs" enqueue
→ Push：QueueBroker POST 到本地函数 /api/job-worker
→ 函数里读 Runtime Cache 看有没有缓存配置
→ 处理完 ack（若走 pull 模型则工人自己 ack）</pre><p class="follow">本地全程不经过云上真队列，但调用形状接近线上。</p></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第十五步 = 讲清假平台运行时语义：队列是 push 调函数或 pull 拉消息；定时器到期要么入队要么 HTTP 打路径；缓存是全项目共用的一份 HTTP 可达 Store——它们共同让本地异步能力贴近线上。</p></div>

###### 16. 运行期 WebSocket（实现细节）

<p class="lead">第十一步只是注册了 <code>server.on('upgrade', …)</code>。第十六步是：浏览器真的要建 WebSocket 时，这条回调怎么跑。</p>
<p class="follow">它和普通 HTTP（第十三步）是并行入口，不走完整的 middleware + phase。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>16.0 先搞懂发生了什么</h5><p>浏览器连 <code>ws://localhost:3000/...</code> 时，先发一次带 <code>Upgrade: websocket</code> 的 HTTP。Node 主站不把它当成普通 request，而是触发 <code>upgrade</code> 事件，参数里有 <code>req</code>、<code>socket</code>、<code>head</code>。</p><p class="follow">CLI 的任务：尽快用 <code>proxy.ws</code> 把这条连接接到真正会 WebSocket 的后端（通常是 next 的 HMR，或某个 service）。</p></div></li>
<li class="step plain"><div class="body"><h5>16.1 一进来先等启动完成</h5><pre class="tree">await this.startPromise;</pre><p class="follow">若升级来得太早（第十二步还没收尾），先等整场启动结束再接线。</p></div></li>
<li class="step plain"><div class="body"><h5>16.2 选后端（和第十一挂载时写的逻辑相同）</h5><p>按优先级：</p><p class="k">① 多服务 / sidecar</p><ul><li>用 pathname 找 <code>getServiceForRoute</code></li><li>或用 routes 表解析出 service destination，再取 origin</li><li>找到 → <code>proxy.ws(req, socket, head, { target })</code></li><li>多服务模式下找不到 → <code>socket.destroy()</code>（直接掐掉）</li></ul><p class="k">② 有框架开发服务器（最常见）</p><pre class="tree">if (this.devProcessOrigin) {
  this.proxy.ws(req, socket, head, { target: this.devProcessOrigin });
}</pre><p class="follow">第八步起的 next 等地址。Next 热更新（HMR）基本走这条：改代码 → next 推 WS → 浏览器刷新模块。</p><p class="k">③ 扫 buildMatches</p><p class="follow">谁能 <code>startDevServer</code> 并给出 port → <code>proxy.ws</code> 到 <code>127.0.0.1:port</code>。适合少数「自己持久听 WS」的 builder（注释里提过 Python 一类）。</p><p class="k">④ 都没有</p><p class="follow"><code>socket.destroy()</code>，升级失败。</p></div></li>
<li class="step plain"><div class="body"><h5>16.3 和 HTTP 路径的对比</h5><table class="pair"><thead><tr><th></th><th>普通 HTTP（13）</th><th>WebSocket（16）</th></tr></thead><tbody><tr><td>事件</td><td><code>request</code></td><td><code>upgrade</code></td></tr><tr><td>中间件 / phase</td><td>会走</td><td>基本不走</td></tr><tr><td>转发 API</td><td><code>proxy.web</code>（<code>proxyPass</code>）</td><td><code>proxy.ws</code></td></tr><tr><td>典型用途</td><td>页面、<code>/api</code></td><td>HMR、自定义 WS API</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>16.4 小例子</h5><pre class="tree">打开 Next 页面后，浏览器自动连
ws://localhost:3000/_next/webpack-hmr
→ upgrade
→ 有 devProcessOrigin
→ proxy.ws 到 next 的端口
→ 你改组件，热更新推过来</pre><p class="follow">你仍觉得连的是 <code>:3000</code>；实际聊天在 next 进程上，CLI 只做接线。</p></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第十六步 = 主站收到 WebSocket 升级后，按 service → next → builder 的顺序用 <code>proxy.ws</code> 转接；不跑完整 HTTP 路由链，核心用途是 HMR 和各类 WS 后端。</p></div>

###### 17. 运行期文件变更热更新（实现细节）

<p class="lead">第十一步已经挂上 Watcher。你改代码、增删文件时，真正干活的是这一步：把变更合并、更新文件表和 <code>buildMatches</code>，必要时触发重建。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>17.0 事件怎么进来？</h5><p>磁盘变化 → Watcher 发出 <code>add</code> / <code>change</code> / <code>unlink</code> → <code>enqueueFsEvent</code>：</p><ol><li>若动到 bulk redirects 相关文件 → 标 <code>bulkRedirectsDirty</code></li><li>事件推进聚合数组</li><li>约 500ms 内只开一个定时器，时间到再一次性 <code>handleFilesystemEvents</code></li></ol><p class="follow">目的：保存一次触发一串事件时，不要重建十几遍。</p></div></li>
<li class="step plain"><div class="body"><h5>17.1 handleFilesystemEvents 主流程</h5><p class="k">（1）过滤构建产物目录</p><p class="follow">若变更路径落在某次 build 的 <code>distPath</code> 里 → 忽略。避免「build 写出文件 → 又触发 watcher → 再 build」死循环。</p><p class="k">（2）进入「调和」状态</p><ul><li><code>functionReconciliations++</code>（有计数时，某些函数派发会先等调和完）</li><li><code>configGeneration++</code>，清空函数发现缓存，迫使后面重新解析配置/函数</li></ul><p class="follow"><code>finally</code> 里再把计数减回去，保证失败也能恢复。</p><p class="k">（3）更新 this.files</p><table class="pair"><thead><tr><th>事件</th><th>行为</th></tr></thead><tbody><tr><td>add</td><td>把新文件加入 files（api 仍可能挂 extensionless）</td></tr><tr><td>change</td><td>更新对应 <code>FileFsRef</code></td></tr><tr><td>unlink</td><td>从 files 去掉</td></tr></tbody></table><p class="k">（4）重新读配置 + 刷新匹配表</p><pre class="tree">const vercelConfig = await this.getVercelConfig();
await this.updateBuildMatches(vercelConfig); // 非 initial</pre><p class="follow">新增/删除入口（比如新建 <code>api/foo.ts</code>）会反映到 <code>buildMatches</code>；过时的 match 会关掉。非初次时，需要 blocking build 的新 match 会挂到 <code>blockingBuildsPromise</code>（下一请求可能先 await）。</p><p class="follow"><code>getVercelConfig</code> 里也可能因 env/函数变化而重启 Development Command（例如 OIDC/环境变了）。</p><p class="k">（5）按依赖触发 rebuild</p><p class="follow">每个已有 build 结果若声明了 watch 模式列表：</p><ul><li>变更/删除的文件命中某个 pattern → 加入 <code>needsRebuild</code></li><li>对需要重建的：若 <code>shouldServe</code> 仍为真（或 <code>requestPath</code> 为 null）→ <code>triggerBuild(...)</code></li><li><code>shouldServe</code> 为假 → 跳过这次重建</li></ul><p class="follow">重建失败会打警告，但尽量继续提供服务。</p></div></li>
<li class="step plain"><div class="body"><h5>17.2 和「请求期」怎么配合？</h5><pre class="tree">你保存了 api/hello.ts
→ 500ms 后 handleFilesystemEvents
→ 更新 files / buildMatches，可能 triggerBuild
与此同时有人访问 /api/hello
→ 第十三步：可能 await blockingBuildsPromise
→ 再 startDevServer / 用新产物</pre><p class="follow">页面若走 next：框架自己的 HMR（第十六步 WebSocket）会更新前端；CLI 这边更多管 Vercel 侧匹配表、API builder、配置。</p></div></li>
<li class="step plain"><div class="body"><h5>17.3 和启动期第九步的对比</h5><table class="pair"><thead><tr><th></th><th>第九步（启动）</th><th>第十七步（运行）</th></tr></thead><tbody><tr><td>时机</td><td>开机盘点一次</td><td>每次攒完的变更批次</td></tr><tr><td><code>updateBuildMatches</code></td><td><code>isInitial=true</code></td><td>false，可挂阻塞构建 Promise</td></tr><tr><td>目的</td><td>建立初始登记表</td><td>保持表和产物跟磁盘一致</td></tr></tbody></table></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第十七步 = 文件变更经 500ms 合并后，更新文件清单与 <code>buildMatches</code>，并按 watch 依赖触发重建；与 next 自己的 HMR 分工——CLI 负责平台匹配/API 构建侧的热更新。</p></div>

###### 18. 关机（实现细节）

<p class="lead">Ctrl+C、kill、终端断开，或启动失败需要收摊时，进入关机。分两层：<code>dev.ts</code> 进程级 cleanup（第四步挂上的），和 <code>DevServer._stop()</code>（拆掉本地平台）。</p>
<p class="follow">这是清单里的最后一步。</p>

<ol class="steps">
<li class="step plain"><div class="body"><h5>18.1 谁触发？</h5><table class="pair"><thead><tr><th>来源</th><th>典型场景</th></tr></thead><tbody><tr><td><code>SIGINT</code></td><td>Ctrl+C</td></tr><tr><td><code>SIGTERM</code></td><td>进程管理器停服务</td></tr><tr><td><code>SIGHUP</code></td><td>终端断开（特意走优雅清理，避免 Node 默认直接杀）</td></tr><tr><td>代码路径</td><td>OIDC/启动致命错误、<code>cleanup(exitCode)</code> 等</td></tr></tbody></table><p class="follow">cleanup 有防重入：连按两下 Ctrl+C 不会并行走两遍完整 stop。</p></div></li>
<li class="step plain"><div class="body"><h5>18.2 dev.ts 里的 shutdown 顺序</h5><p>在喊 <code>devServer.stop()</code> 之前/之外还会：</p><ol><li>清掉 OIDC 刷新的 <code>setTimeout</code>，<code>AbortController.abort()</code> 停掉续期循环</li><li>若第二步拿过多服务 dev lock → <code>releaseDevLock</code></li><li>若开过 tunnel → 先 close / release 别名（注释：必须在 <code>devServer.stop()</code> 前，否则 stop 可能卡住事件循环，release 发不出去）</li><li><code>await devServer.stop()</code></li><li><code>process.exit</code>（SIGINT→130，SIGTERM→143，SIGHUP→129）</li></ol></div></li>
<li class="step plain"><div class="body"><h5>18.3 DevServer._stop() 拆什么？</h5><pre class="tree">this.stopping = true;
this.devProcessOrigin = undefined;</pre><p class="follow">之后大致按「先停调度与会话，再杀进程，再关端口」：</p><ol><li>排空还在进行的 listen / schedules session 发布 Promise（避免未处理拒绝、留下残留文件）</li><li><code>scheduleBroker.close()</code> —— 定时器停摆</li><li>dispose schedules local session</li><li>对每个 <code>buildMatches</code> → <code>shutdownBuilder</code></li><li><code>treeKill(devProcess)</code> —— 杀掉 next 等 Development Command 整棵进程树</li><li>排空还在启动中的 <code>devCommandStarts</code></li><li><code>orchestrator.stopAll()</code> / <code>sidecarOrchestrator.stopAll()</code>（若有）</li><li><code>queueBroker.stop()</code>、<code>runtimeCache.stop()</code></li><li>close 四个 HTTP server：queue、cache、schedules、主站<ul><li>若还没 <code>functionDispatchReady</code>（启动中途失败）：<code>closeAllConnections()</code>，把卡在门口的连接清掉</li></ul></li><li>关闭文件 Watcher</li><li>杀掉仍登记在 <code>shutdownCallbacks</code> 里的临时 builder/middleware 进程</li><li><code>Promise.all</code> 等这批异步收尾；清空 <code>devProcess</code> 等字段</li></ol><p class="follow"><code>stop()</code> 本身也只创建一次 <code>stopPromise</code>，避免重复 stop。</p></div></li>
<li class="step plain"><div class="body"><h5>18.4 关机后还剩什么？</h5><p>正常情况下：</p><ul><li>主站与 4782/4783/4784 不再听</li><li>next / 多服务 / sidecar / 临时函数进程应已退出</li><li>队列、缓存内存态丢弃</li><li>开发锁、tunnel 别名已释放</li></ul><p class="follow">下一次再跑 <code>vercel dev</code> 等于重新从第一步走。</p></div></li>
<li class="step plain"><div class="body"><h5>18.5 和整条生命周期的关系</h5><pre class="tree">第 1～12 步：启动到 Available at
第 13～17 步：长期运行（HTTP / 资源口 / 队列定时缓存 / WS / 热更新）
第 18 步：信号或错误 → 进程级 cleanup + DevServer._stop → process.exit</pre></div></li>
</ol>

<div class="hl"><h5>一句话</h5><p>第十八步 = 停 OIDC、放锁、拆 tunnel，再按顺序关掉定时器、杀业务与 builder 进程、停队列/缓存、关四个端口和文件监视，最后退出进程——把本地迷你平台完整拆掉。</p><p class="follow">到这里，当初列的 18 步已经走完。若要复盘，可以说「从第 N 步再讲一遍」或「只要启动期 1～12 / 只要运行期 13～17 的总表」。</p></div>

## 2. 性能优化

### 一、CLI 启动（用户体感最直接）

#### 1.1 Native SEA trampoline

<ol class="steps">
<li class="step plain"><div class="body"><h5>一句话</h5><p>用一个很小的 JS 跳板去启动一个已经打好的单文件程序（里面是 Node + CLI）；少付每次启动时「临时找 Node、拼一堆外部 JS」的成本。</p></div></li>
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>传统跑法：</p><pre class="tree">每次敲 vercel
  → 启动 Node
  → 再去磁盘上找/打开很多 .js
  → 拼模块、解析、才能干活</pre><p class="follow">CLI 依赖多，冷启动时文件系统 + 模块加载很贵。</p></div></li>
<li class="step plain"><div class="body"><h5>三块积木各是什么？</h5><table class="pair"><thead><tr><th>概念</th><th>是什么</th><th>作用</th></tr></thead><tbody><tr><td>Trampoline（跳板）</td><td>很小的 <code>vc.js</code>（你机器上约 23KB 的 JS）</td><td>npm 入口；自己几乎不干活，负责把真正的程序拉起来</td></tr><tr><td>SEA</td><td>Node 的「单文件应用」机制</td><td>把应用数据做成 blob，塞进 Node 可执行文件里</td></tr><tr><td>Native 二进制</td><td>打好的 <code>bin/vercel</code>（Mach-O，约一百多 MB）</td><td>对外是一个可执行文件；对内是「改装过的 Node + 内嵌 CLI」</td></tr></tbody></table><p class="follow"><code>pkg</code> + <code>pkg.config.mjs</code>：发版时按说明书把上面这套打出来；不是你每次运行时用的东西。</p></div></li>
<li class="step plain"><div class="body"><h5>怎么打成那个大文件？（构建期）</h5><pre class="tree">复制一份 Node（本身就是 Mach-O）
  + 把 CLI 入口和资源打成带目录的 blob
  + 注入到固定位置（Mac：NODE_SEA / __NODE_SEA_BLOB）
  + 把 fuse 从 :0 拨成 :1
  → 得到可直接执行的 vercel</pre><p class="follow">blob 里不是「无目录的一长条浆糊」，而是类似 zip：</p><ul><li>入口 JS</li><li>资源表：路径 → 内容（或偏移+长度）</li></ul><p class="follow">运行时按路径查表取模块，不靠猜字节号。</p></div></li>
<li class="step plain"><div class="body"><h5>你敲命令后实际怎样？（运行期）</h5><pre class="tree">vercel
  → 跳板 vc.js（薄）
  → spawn 旁边的原生 bin/vercel
  → 系统加载这个 Mach-O（改装 Node）
  → 见 fuse=1 → 读 blob → 跑入口
  → 需要其它 JS 时从内嵌资源表取</pre><p class="follow">失败或 opt-out 才回落普通 JS CLI；原生已经跑完后不会再用 JS 重跑一遍（防副作用执行两次）。</p></div></li>
<li class="step plain"><div class="body"><h5>优化收益到底在哪？</h5><p>主要省的是启动组装：</p><ul><li>少和「外面成百上千个小文件」打交道</li><li>Node 和 CLI 已提前整合进一个文件</li></ul><p class="follow">没省掉的：</p><ul><li>JS 仍要解析、执行（不是变成 C++ 机器码业务逻辑）</li></ul><p class="follow">所以这是启动形态优化，不是「换一门编译型语言」。</p></div></li>
<li class="step plain"><div class="body"><h5>和你机器上的实物对应</h5><table class="pair"><thead><tr><th>看得见的东西</th><th>角色</th></tr></thead><tbody><tr><td><code>/usr/local/bin/vercel</code> → <code>dist/vc.js</code></td><td>跳板</td></tr><tr><td><code>@vercel/vc-native-darwin-arm64/bin/vercel</code></td><td>SEA 成品（Mach-O，很大）</td></tr><tr><td><code>--version</code> 带 <code>(native)</code></td><td>证明走了原生包</td></tr><tr><td><code>otool</code> 里的 <code>NODE_SEA</code> / fuse <code>:1</code></td><td>证明 SEA 已注入并打开</td></tr></tbody></table></div></li>
</ol>

#### 1.2 Compile cache

<ol class="steps">
<li class="step plain"><div class="body"><h5>一句话</h5><p>Vercel CLI 在入口尽早调用 Node.js 自带的 <code>module.enableCompileCache()</code>，把 JS 模块的 V8 编译结果缓存到磁盘；之后源码未变时，重复启动可跳过大量 parse/compile，加快冷启动。</p></div></li>
<li class="step plain"><div class="body"><h5>优化的问题</h5><p>Node 每次加载模块大致要：读源码 → 解析 → 编译 → 执行。</p><p class="follow">CLI 模块多，反复解析/编译会拖慢启动。Compile cache 针对的是中间的「解析 + 编译」，不是少执行业务逻辑。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p>在跳板 <code>vc.js</code> 加载大坨 CLI 逻辑之前调用：</p><pre class="tree">import { enableCompileCache } from 'node:module';
enableCompileCache();</pre><ul><li>API 来自 Node 官方（约 22.8.0+），不是 Vercel 自研</li><li>老 Node 没有该 API 时用 try/catch 兜底，不影响运行</li><li>必须尽早开启，后面加载的模块才能写入/命中缓存</li></ul></div></li>
<li class="step plain"><div class="body"><h5>效果直觉</h5><ul><li>第一次：编译并写缓存，可能不明显加速，甚至略慢</li><li>之后（同源码、兼容的 Node 版本）：命中磁盘上的编译缓存，启动更快</li></ul></div></li>
</ol>

#### 1.3 SEA 不压缩 + bootstrap code cache

<ol class="steps">
<li class="step plain"><div class="body"><h5>一句话</h5><p>打 Native SEA 二进制时选择内嵌数据不压缩，并为 SEA 引导脚本（bootstrap）开启 code cache：用更大的安装体积，换每次启动更少的解压和重复编译开销。</p></div></li>
<li class="step plain"><div class="body"><h5>优化的问题</h5><p>SEA 可执行文件每次启动都要：</p><ol><li>取出内嵌的 JS/资源</li><li>跑一小段 bootstrap，再进入真正 CLI</li></ol><p class="follow">若打包时压缩了内嵌数据，每次启动都要先解压；bootstrap 本身也要被 V8 反复解析/编译。这两步都会拖慢启动。</p></div></li>
<li class="step plain"><div class="body"><h5>做法（构建配置）</h5><p>在 <code>pkg.config.mjs</code> 一类配置里：</p><p class="k">1. <code>compress: 'None'</code>（不压缩）</p><ul><li>打包时不把内嵌 JS/资源压小</li><li>二进制更大</li><li>启动取出 blob 时不必再解压</li></ul><p class="k">2. <code>seaConfig: { useCodeCache: true }</code>（bootstrap code cache）</p><ul><li>缓存 SEA 引导脚本的 V8 编译结果</li><li>下次启动同一二进制时，少做 bootstrap 的重复编译</li></ul></div></li>
<li class="step plain"><div class="body"><h5>效果直觉</h5><table class="pair"><thead><tr><th>选项</th><th>代价</th><th>收益</th></tr></thead><tbody><tr><td>不压缩</td><td>磁盘/下载包更大</td><td>每次启动少一轮解压</td></tr><tr><td>bootstrap code cache</td><td>多存一份编译缓存（机制层面）</td><td>少反复编译引导脚本</td></tr></tbody></table><p class="follow">压缩发生在打包时（一次）；解压发生在每次启动。不压缩省的是启动时的解压，不是省打包时的压缩。</p></div></li>
</ol>

#### 1.4 Zod-free 热路径

<ol class="steps">
<li class="step plain"><div class="body"><h5>1. 你敲了 vercel</h5><p>系统先启动的是一个很小的 JS 跳板（<code>vc.js</code>），还不是那个很大的原生程序。</p></div></li>
<li class="step plain"><div class="body"><h5>2. 跳板要做的第一件大事：选路</h5><p>跳板有两条路可以走：</p><ul><li>路 A（默认）：去启动旁边「Node + CLI 打在一起」的那个大原生文件</li><li>路 B：不用大文件，改用普通 JS 版 CLI</li></ul><p class="follow">所以它必须先问一句：用户有没有关掉「用原生大文件」？</p></div></li>
<li class="step plain"><div class="body"><h5>3. 答案在哪？</h5><p>在本机配置文件（或环境变量）里，比如有没有：</p><pre class="tree">"useNativeBinary": false</pre><p class="follow">跳板需要读一下这个开关，才能决定走 A 还是 B。</p></div></li>
<li class="step plain"><div class="body"><h5>4. 读开关时，慢在哪？</h5><p>读开关有两种写法。这里才出现 Zod。</p><p class="k">重的写法</p><p class="follow">走完整的配置模块 → 这个模块会加载 Zod（一个用来校验配置格式的 JS 库，和那个大原生文件无关）→ 还可能按规则验整份配置 → 最后才读到开关。</p><p class="follow">问题：你只想看一个 true/false，却先加载了一个挺重的 JS 库，浪费启动时间。</p><p class="k">轻的写法（他们用的）</p><p class="follow">只打开 JSON，取出这一个字段，不加载 Zod。</p></div></li>
<li class="step plain"><div class="body"><h5>5. 所以「Zod-free 热路径」到底指什么？</h5><ul><li>热路径：几乎每次敲 <code>vercel</code>，跳板都会走的「读开关 → 选路 A/B」</li><li>Zod-free：读开关时不加载 Zod</li></ul><p class="follow">优化的是：选路之前少加载一个重 JS 库，让跳板自己更轻、更快。</p></div></li>
<li class="step plain"><div class="body"><h5>6. 读完之后呢？</h5><ul><li>没关原生 → 再去启动那个大原生文件</li><li>关了 / 不能用原生 → 走普通 JS CLI</li></ul><p class="follow">大文件是读完开关以后才可能启动的；Zod 优化发生在这之前。</p></div></li>
</ol>

<div class="hl"><h5>整条链</h5><pre class="tree">敲 vercel
  → 进小跳板
  → 要决定：用不用大原生文件
  → 先读配置开关
  → 读开关时不加载 Zod（这就是 Zod-free 优化）
  → 再根据结果：spawn 大文件，或走 JS CLI</pre><p class="follow">跳板每次启动都要先读「是否关闭原生」才能决定要不要跑大文件；读这个开关时故意不加载 Zod，避免为看一个布尔值先拖进重型校验库，从而加快启动最早几步。</p></div>

#### 1.5 `--help` / `--version` 快路径

<ol class="steps">
<li class="step plain"><div class="body"><h5>--help / --version 快路径是什么意思？</h5><p>意思是：你只敲</p><pre class="tree">vercel --version
vercel --help</pre><p class="follow">时，不要把整套 CLI 都加载起来，只走一条很短的路，打印完就退出。</p></div></li>
<li class="step plain"><div class="body"><h5>正常路径（重）</h5><p>比如 <code>vercel deploy</code>：</p><pre class="tree">启动 → 加载命令路由、各种工具、telemetry…
  → 再执行具体命令</pre></div></li>
<li class="step plain"><div class="body"><h5>快路径（轻）</h5><p>只问版本或根帮助时：</p><pre class="tree">启动 → 认出是 --version / --help
  → 只加载很小一块（版本号文件 / 预生成的帮助数据）
  → 打印 → 直接退出</pre><p class="follow">源码注释也写了：fast path，avoid loading the entire CLI。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p><code>--help</code>、<code>--version</code> 用得很勤，但根本不需要 deploy、login、link 那些逻辑。</p><p class="follow">快路径 = 按需加载：用不到的模块根本不 import。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>对只要版本号或根帮助的请求开绿灯：不进完整命令系统，少加载代码，启动更快。</p></div></li>
</ol>

#### 1.6 命令按使用率拆包

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Vercel CLI 命令很多。若打成「一个大文件、一启动全加载」，你只跑 <code>deploy</code>，也会把很少用的命令代码一起加载 → 启动慢。</p></div></li>
<li class="step plain"><div class="body"><h5>思路</h5><p>产物里命令都在（功能齐全），但拆成多份；运行时按你敲的命令，只加载对应那份。</p></div></li>
<li class="step plain"><div class="body"><h5>怎么拆？</h5><ol><li>高频命令单独一包（如 <code>deploy</code>、<code>dev</code>、<code>env</code>、<code>link</code>、<code>build</code>、<code>list</code>、<code>project</code>）</li><li>其余命令按组打包（如 <code>commands-core.js</code>，<code>login</code>/<code>logout</code> 等可能在同一组）</li></ol><p class="follow">构建用 esbuild 打出这些分文件；不是漏打包，是故意拆开。</p></div></li>
<li class="step plain"><div class="body"><h5>运行时怎么按需加载？</h5><p>主程序先解析你敲的是哪个命令，再用动态 <code>import()</code>：</p><pre class="tree">vercel deploy → import('./commands/deploy/...')
vercel login → import('./commands-core.js') 再取 login</pre><p class="follow">没走到的命令，对应文件不会在这次启动里加载执行。</p></div></li>
<li class="step plain"><div class="body"><h5>和「打包」的关系（易混点）</h5><ul><li>安装包/<code>dist</code> 里：各命令代码都有</li><li>启动进程时：不会立刻执行全部，用哪个加载哪个</li></ul></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>按使用率把命令拆成独立包和分组包；运行时动态 <code>import</code>，常用命令更瘦、启动更快。</p></div></li>
</ol>

#### 1.7 重依赖打进 bundle

<ol class="steps">
<li class="step plain"><div class="body"><h5>背景</h5><p>打包 CLI 时，依赖有两种处理方式：</p><ol><li>External（外置）：运行时再从 <code>node_modules</code> 里一个个文件去加载</li><li>Bundle（打进包）：构建时用 esbuild 把依赖代码揉进 CLI 自己的产出文件里</li></ol><p class="follow">默认很多运行时依赖是外置的。</p></div></li>
<li class="step plain"><div class="body"><h5>问题在哪？</h5><p>像 <code>jose</code>、<code>zod</code>、<code>undici</code> 这种库，纯 JS，但文件特别碎。</p><p class="follow">注释里写：光这几个合计就可能 400+ 个文件。</p><p class="follow">在普通 Node 里已经偏慢；在原生 SEA 二进制里更明显——内部像一个虚拟文件系统，按文件一个个打开更贵。</p></div></li>
<li class="step plain"><div class="body"><h5>优化做法</h5><p>把这些又重又碎、但是纯 JS 的依赖，构建时 bundle 进 CLI 的 chunk，例如：<code>jose</code>、<code>zod</code>、<code>undici</code>、<code>uuid</code>…</p><p class="follow">结果：运行时少做「打开几百个小文件」，改成从已经合并好的代码里用。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>把文件数特别多的纯 JS 重依赖打进产物，减少运行时（尤其 SEA 虚拟文件系统里）逐个加载小文件的开销，加快启动/加载。</p></div></li>
</ol>

#### 1.8 Ajv 预编译

<ol class="steps">
<li class="step plain"><div class="body"><h5>先说 Ajv 是啥</h5><p><code>Ajv</code> 是一个库：用一份 JSON Schema（规则表）检查一份 JSON 合不合格。</p><p class="follow">CLI 用它来校验用户的 <code>vercel.json</code> 写得对不对。</p></div></li>
<li class="step plain"><div class="body"><h5>平时 Ajv 怎么工作（慢在哪）</h5><p>每次要用时大致是：</p><pre class="tree">读 schema 规则
  → Ajv 现场「编译」成一个校验函数
  → 再用这个函数检查 vercel.json</pre><p class="follow">「编译 schema」本身要花时间。若每次用户跑 CLI、一校验配置就现场编译 → 启动/执行变慢。</p></div></li>
<li class="step plain"><div class="body"><h5>「预编译」优化了啥</h5><p>把 schema → 校验函数这一步挪到发版构建 CLI 时做完：</p><pre class="tree">构建 CLI（一次）：
  Ajv 根据 vercel.json 的 schema 生成校验代码
  → 写成现成的文件（如 config-validator.mjs）
用户跑 vercel（很多次）：
  直接加载这个已经生成好的校验函数
  → 检查配置
  → 不再现场编译 schema</pre></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>校验 <code>vercel.json</code> 的 Ajv 校验器在打包 CLI 时就生成好；用户运行时只加载现成函数，避免每次启动都重新编译 schema，加快配置校验相关路径。</p></div></li>
</ol>

#### 1.9 build-utils lazy getters

<ol class="steps">
<li class="step plain"><div class="body"><h5>背景</h5><p><code>@vercel/build-utils</code> 有一个总入口（barrel），对外导出很多工具：下载文件、跑脚本、处理 Lambda……一大堆。</p><p class="follow">别人常写：</p><pre class="tree">import { something } from '@vercel/build-utils';</pre></div></li>
<li class="step plain"><div class="body"><h5>问题</h5><p>若总入口一加载就把所有子模块都 <code>require</code> 进来：</p><pre class="tree">import build-utils
  → 立刻加载 download、glob、lambda、run-user-scripts…
  → 即使用到其中一个，其它也付钱</pre><p class="follow">CLI 启动或不相关命令路径也会变重。</p></div></li>
<li class="step plain"><div class="body"><h5>优化做法（lazy getters）</h5><p>构建时用插件改总入口：子模块改成第一次用到才加载。</p><p class="follow">示意（原理，非逐字源码）：</p><pre class="tree">// 以前（一进来就加载）
var import_download = require('./download');
var import_lambda = require('./lambda');
// 现在（惰性）
var import_download;
var load_download = () => (import_download ??= require('./download'));
var import_lambda;
var load_lambda = () => (import_lambda ??= require('./lambda'));
// 导出时通过 getter：第一次访问才 load_xxx()</pre><p class="follow"><code>??=</code> 表示：加载过就复用，只加载一次。</p></div></li>
<li class="step plain"><div class="body"><h5>优化点一句话</h5><p>保持 <code>@vercel/build-utils</code> 对外 API 不变，但总入口里的子模块改成懒加载；用到哪个加载哪个，避免 import 一个包就拖进全部工具代码，加快启动与无关路径。</p></div></li>
</ol>

#### 1.10 Build worker 预热

<ol class="steps">
<li class="step plain"><div class="body"><h5>一句话</h5><p>在云构建环境里，先拉起一个偏 build 用的内部进程，把 build 相关代码提前加载进内存；真正的构建任务到来时交接目录/环境变量等参数后直接执行，避免每次都新开 CLI、再加载 build 代码。</p></div></li>
<li class="step plain"><div class="body"><h5>优化的问题</h5><p>线上跑 <code>vercel build</code> 时，若每次都是：新开 CLI 进程 → 加载 build 模块 → 再开始构建，会反复付「进程启动 + 模块加载」的时间。</p><p class="follow">注意：这省的是 CLI/模块冷加载，不是消灭整台机器/容器的冷启动。</p></div></li>
<li class="step plain"><div class="body"><h5>预热做了什么</h5><ol><li>启动内部 build worker 进程（偏 build，不是完整交互式全家桶 CLI）</li><li>提前加载 <code>vercel build</code> 相关模块进内存</li><li>后台可继续预加载 builder 相关导入</li><li>就绪后等待构建任务</li><li>任务到来：交接 <code>cwd</code> / 环境变量 / 参数，在已热进程里直接执行 build</li></ol></div></li>
<li class="step plain"><div class="body"><h5>直觉对比</h5><ul><li>无预热：每个任务都「启动 CLI + 加载 build + 执行」</li><li>有预热：先「加载 build」；任务来了只「交接参数 + 执行」</li></ul></div></li>
<li class="step plain"><div class="body"><h5>不是什么</h5><ul><li>不是每个项目 24 小时都挂着一个预热 worker</li><li>不是你本机日常敲命令的默认路径</li><li>是构建容器/构建基础设施侧的加速手段</li></ul></div></li>
</ol>

<p class="follow">证据方向：<code>packages/cli/src/vc.js</code>、<code>docs/launcher.md</code>、<code>scripts/benchmark-published.md</code>、<code>scripts/build.mjs</code>、<code>cli-config/src/paths.ts</code>。</p>

### 二、Deploy 上传（系统题含量最高）

<pre class="tree">ignore 剪枝 → 并行 CAS 哈希 → create(只交 digest)
  → 服务端 missing_files → 只传缺失 → 有界并发 + 重试</pre>

#### 2.1 默认 ignore 先剪树

<p><code>node_modules</code> / <code>.next</code> / VCS 等默认不进 hash；<code>.vercelignore</code> 叠加上去；walk 时子树直接跳过。</p>

#### 2.2 内容寻址（CAS）

<ol class="steps">
<li class="step plain"><div class="body"><h5>内容寻址（CAS）是什么？</h5><p>CAS = Content-Addressed Storage（按内容找数据）</p><p class="follow">普通想法：按文件名/路径认文件，比如 <code>src/app.js</code>。</p><p class="follow">CAS：按文件内容算出的哈希（指纹）认文件，比如 <code>sha1=a1b2c3...</code>。</p><ul><li>内容一样 → 指纹一样 → 视为同一个对象。</li><li>内容变了 → 指纹变了 → 才是新对象。</li></ul></div></li>
<li class="step plain"><div class="body"><h5>在 Vercel 部署里优化了啥？</h5><p>上传项目时不是「路径有哪些文件就全传一遍」，而是：</p><ol><li>本地扫文件，算每个文件的内容哈希</li><li>创建部署时先把「哈希列表」告诉服务器</li><li>服务器返回：这些哈希我已经有了 / 还缺哪些（<code>missing_files</code>）</li><li>客户端只上传「还缺的」那些内容</li></ol><p class="follow">所以：</p><ul><li>同一文件改名、多路径指向相同内容 → 只存/传一份</li><li>上次传过、云端已有的内容 → 这次不用再传</li><li>带宽大致跟变更量走，不跟整个仓库体积死绑</li></ul></div></li>
<li class="step plain"><div class="body"><h5>小例子</h5><table class="pair"><thead><tr><th>本地文件</th><th>内容</th><th>哈希（示意）</th></tr></thead><tbody><tr><td><code>a.js</code></td><td>hello</td><td>H1</td></tr><tr><td><code>b.js</code></td><td>hello</td><td>H1（相同）</td></tr><tr><td><code>c.js</code></td><td>world</td><td>H2</td></tr></tbody></table><ul><li>上传单位是 H1、H2，不是「三个路径各传一次」</li><li>若云端已有 H1，这次可能只传 H2</li></ul></div></li>
<li class="step plain"><div class="body"><h5>和性能的关系</h5><table class="pair"><thead><tr><th>没有 CAS 思维</th><th>有 CAS</th></tr></thead><tbody><tr><td>每次部署可能狂传很多重复/已有文件</td><td>只传缺失的内容哈希对应的数据</td></tr><tr><td>同内容多文件重复传</td><td>去重后一份即可</td></tr></tbody></table><p class="follow">配合有界并发哈希/上传，就是 deploy 准备阶段很核心的加速点。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>CAS 用内容哈希标识文件；部署时先对哈希、再只上传服务器缺失的内容，实现去重和增量传输，让上传成本跟变更走而不是跟仓库体积走。</p></div></li>
</ol>

#### 2.3 分层并发

<ol class="steps">
<li class="step plain"><div class="body"><h5>分层并发是什么意思？</h5><p>不是「能并行就全开」，而是：不同阶段用不同的并发上限。</p><p class="follow">Vercel 客户端部署上传大致是：</p><pre class="tree">扫盘算哈希 → 上传缺失文件 → 调部署相关 HTTP API</pre><p class="follow">每一层压力不一样，所以限制也不一样（源码里用 <code>async-sema</code> 这类信号量卡住）：</p><table class="pair"><thead><tr><th>层</th><th>在干什么</th><th>典型上限（量级）</th><th>为啥这样</th></tr></thead><tbody><tr><td>哈希</td><td>本地读文件、算 SHA</td><td>较高（如 ~100）</td><td>主要吃磁盘/CPU，可相对猛</td></tr><tr><td>上传</td><td>往服务器传文件内容</td><td>中等（如 ~50）</td><td>吃带宽和连接数，太猛易打满/报错</td></tr><tr><td>HTTP API</td><td>创建部署、查状态等接口</td><td>更低（如 ~10）</td><td>接口更金贵，易触发限流</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><ol><li>该快的地方并行：哈希、上传不是一个一个串行傻等</li><li>又不会无脑打爆：连接数、FD、带宽、API 配额有顶</li><li>分层：本地 I/O、网络上传、控制面 API 分开限流，互不套用同一个数字</li></ol><p class="follow">如果全程 <code>Promise.all</code> 几千个文件一起上：</p><ul><li>可能文件描述符耗尽</li><li>网卡/服务器扛不住</li><li>API 429</li></ul><p class="follow">分层并发 = 吞吐和稳定性之间的折中。</p></div></li>
<li class="step plain"><div class="body"><h5>小例子</h5><p>1000 个文件要部署：</p><ul><li>❌ 1000 个同时 hash、同时 upload、同时打 API</li><li>✅ 同时 hash 最多约 100 个；缺的文件同时 upload 最多约 50 个；API 同时大约 10 个</li></ul></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>部署链路里哈希、上传、API 各用不同并发上限：本地阶段更高、上传居中、API 更保守，在并行加速的同时避免打爆磁盘连接和限流。</p></div></li>
</ol>

#### 2.4 大文件流式

<p>&gt;~2GiB 不整文件进 Buffer；流式 hash / 流式 upload。</p>

#### 2.5 元数据与 hash 重叠

<ol class="steps">
<li class="step plain"><div class="body"><h5>部署准备时有两件可以同时做的事</h5><ol><li>元数据：Git 信息、项目/部署选项等（常要跑命令或等 <code>Promise</code>）</li><li>Hash：扫本地文件、算内容哈希（CAS 上传要用）</li></ol></div></li>
<li class="step plain"><div class="body"><h5>慢的写法（串行）</h5><pre class="tree">先等元数据全部好
  → 再开始扫文件、算 hash
  → 再上传</pre><p class="follow">总时间 ≈ 元数据时间 + hash 时间。</p></div></li>
<li class="step plain"><div class="body"><h5>优化写法（重叠）</h5><pre class="tree">一边：解析/等待元数据（Promise 先挂上）
一边：同时扫盘、算 hash
两边都好了 → 再进入上传</pre><p class="follow">总时间 ≈ max(元数据, hash)，不是相加。</p><p class="follow">源码里大致是：创建部署时选项可以是 <code>Promise</code>；hash 先干起来，上传前再 <code>await</code> 选项。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>把两条独立链路并行藏延迟（latency hiding），缩短 deploy 准备阶段的等待。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>算文件哈希和拉 Git/部署元数据同时进行，谁慢等谁，避免先串行再 hash，加快部署准备。</p></div></li>
</ol>

#### 2.6 macOS Git 加速

<ol class="steps">
<li class="step plain"><div class="body"><h5>部署时 CLI 会跑几次 git（提交信息、是否有未提交改动、分支等）</h5><p>在 Mac 上，<code>PATH</code> 里常见的 <code>/usr/bin/git</code> 往往不是真 Git，而是苹果的一个跳板：每次执行都可能先去做「开发者工具 / Xcode / Command Line Tools」那套查找。</p><pre class="tree">部署要连跑多次 git → 每次都付一遍查找税 → deploy 准备变慢。</pre></div></li>
<li class="step plain"><div class="body"><h5>优化做法</h5><p>在 macOS 上：</p><ol><li>看当前的 <code>git</code> 是不是那个 <code>/usr/bin/git</code> 跳板</li><li>若是，用一次 <code>xcrun --find git</code> 找到真正的 <code>git</code> 可执行文件</li><li>结果记下来（memoize），后面直接用真路径</li><li>若你自己装了别的 <code>git</code>（Homebrew 等）且不是 <code>/usr/bin/git</code>，就保持原样不动</li></ol><p class="follow">注释原意：<code>/usr/bin/git</code> 每次调用都会触发 developer-tool discovery。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>少掉 Mac 上反复「假 git → 找真 git」的开销，让收集 Git 元数据更快，从而加快 deploy 准备。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Mac 上避免每次都走 <code>/usr/bin/git</code> 那套 Xcode 查找跳板，改为解析并缓存真正的 <code>git</code> 路径，加速部署时的 Git 信息收集。</p></div></li>
</ol>

#### 2.7 小静态站快路径

<ol class="steps">
<li class="step plain"><div class="body"><h5>部署上传通常走完整 CAS 流程</h5><pre class="tree">算哈希 → 创建部署（带哈希）→ 问缺哪些 → 再上传文件 → 可能还要构建</pre><p class="follow">若项目特别小、全是静态页，这套协议偏重。</p></div></li>
<li class="step plain"><div class="body"><h5>优化：满足条件就「内联」，走捷径</h5><p>客户端判断（大致）：</p><ul><li>只有普通文件</li><li>扩展名仅限：<code>.html</code> / <code>.htm</code> / <code>.md</code></li><li>文件数 ≤ 10</li><li>总大小 ≤ 5MB</li><li>内容已在内存里（不是超大流式文件）</li></ul><p class="follow">满足则创建部署时直接把文件内容 base64 打进创建请求，不再走「先交哈希、再按 <code>missing_files</code> 上传」那套。</p><p class="follow">服务端若认定可走 instant static：创建响应里部署就可能已是 <code>READY</code>，不用再走构建。不够格则退回普通流程，行为不变。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>少掉小静态站上不必要的：多轮哈希协议、单独上传、构建等待。</p><p class="follow">用一次创建请求把东西带上，尽快变成可访问。</p></div></li>
<li class="step plain"><div class="body"><h5>例子</h5><ul><li>一个 <code>index.html</code> + 几篇 <code>.md</code>，总共几百 KB → 可能走快路径</li><li>Next 应用、很多 JS/图片、超过 10 个文件或大于 5MB → 走常规 CAS 部署</li></ul></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>超小纯静态站点把文件内联进创建部署请求，跳过常规哈希上传链路，让服务端走 instant static，更快变 <code>READY</code>。</p></div></li>
</ol>

#### 2.8 状态轮询自适应

<ol class="steps">
<li class="step plain"><div class="body"><h5>「自适应」指什么？</h5><p>部署创建之后，CLI 要等云端「构建完 / 部署好」。常见做法是：隔一段时间问一次服务器：好了没？</p><p class="follow">问的间隔不是固定死，而是随已等待时间变长而变稀：</p><table class="pair"><thead><tr><th>已等待多久</th><th>大约多久问一次</th></tr></thead><tbody><tr><td>前 15 秒内</td><td>每 1 秒</td></tr><tr><td>15 秒～1 分钟</td><td>每 5 秒</td></tr><tr><td>1～5 分钟</td><td>每 15 秒</td></tr><tr><td>更久</td><td>每 30 秒</td></tr></tbody></table><p class="follow">刚开始构建变化快 → 问密一点，尽快知道结果。</p><p class="follow">拖久了状态不会每秒都变 → 问稀一点，少打 API、少浪费。</p><p class="follow">这就是自适应轮询。</p></div></li>
<li class="step plain"><div class="body"><h5>相关的另一点（常一起讲）</h5><p>有时可以用事件流（服务器推送「别名已就绪」等）提前结束等待，而不必一直靠轮询。</p><p class="follow">能推就推；否则继续按上面的间隔轮询。</p><p class="follow">限流时还会加一点随机等待（skew），避免大家同一时刻一起重试。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>在「尽快感知完成」和「别把状态 API 问爆」之间折中：短任务反应快，长任务更省请求。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>等部署完成时，轮询间隔随等待时间变长而加大；必要时用事件流提前结束，减少无效 API 调用。</p></div></li>
</ol>

<p class="follow">证据：<code>packages/client/src/{upload,hashes,create-deployment}.ts</code>、<code>utils/index.ts</code>（ignore / API Sema）。</p>
<div class="hl"><h5>一句话金句</h5><p>带宽跟变更量成正比，不跟仓库体积成正比。</p></div>

### 三、构建产物体积 / 冷启动（Runtime 侧）

#### 3.1 NFT 文件追踪

<ol class="steps">
<li class="step plain"><div class="body"><h5>一句话</h5><p>用 <code>@vercel/nft</code>（Node File Trace）从入口文件静态分析依赖图，只把真正用到的文件打进云函数包，而不是整份 <code>node_modules</code> / 项目都塞进去，从而减小产物体积、加快上传和冷启动。</p></div></li>
<li class="step plain"><div class="body"><h5>优化的问题</h5><p>Node 项目依赖很多。若按目录粗暴打包：</p><pre class="tree">整个 node_modules + 一堆用不到的文件 → Lambda/函数包巨大</pre><p class="follow">后果：部署慢、冷启动慢、更占额度。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><ol><li>选定入口（如某个 API、某个 server 文件）</li><li>NFT 顺着 <code>require</code> / <code>import</code> 把依赖链走一遍</li><li>得到「这个入口实际会用到的文件集合」</li><li>只把这个闭包打进 zip / 函数产物</li></ol><p class="follow">可再配合：缓存/负缓存减少重复 stat、Next 复用构建期 <code>.nft.json</code>、多页面批量 trace 等。</p></div></li>
<li class="step plain"><div class="body"><h5>直觉例子</h5><p>你的函数只 <code>import lodash/get</code>，并不需要整个 lodash 全家桶和其它无关包。</p><p class="follow">NFT 尽量只留下这条链上的文件，而不是「<code>node_modules</code> 有啥打啥」。</p></div></li>
<li class="step plain"><div class="body"><h5>代价/注意</h5><p>静态分析有盲区（特别动态的 <code>require</code>），所以有时会用 catchall 等选项，在正确性和体积之间折中。</p></div></li>
</ol>

#### 3.2 NFT 缓存 + 负缓存

<ol class="steps">
<li class="step plain"><div class="body"><h5>NFT 缓存 + 负缓存是什么意思？</h5><p>NFT 追踪依赖时，会对大量路径做 <code>stat</code> / <code>readFile</code> / <code>readlink</code>（「这个文件在不在？内容是什么？」）。</p><p class="follow">若每次都打真实磁盘，会非常慢。</p><p class="k">1. 普通缓存（命中「有」）</p><p class="follow">查过一次「<code>foo.js</code> 存在、内容是啥」→ 记在内存 Map 里。下次 NFT 再问同一个路径 → 直接用缓存，不再读盘。</p><p class="k">2. 负缓存（命中「没有」）</p><p class="follow">很多探测会问到不存在的路径（试 <code>foo.js</code>、<code>foo/index.js</code>、各种扩展名……）。</p><p class="follow">「不存在」也要缓存：</p><pre class="tree">上次查过 bar.js → ENOENT（没有）
再问 bar.js → 直接返回没有，别再 stat 一次</pre><p class="follow">这就是负缓存（negative cache）：缓存的是失败/不存在的结果。</p><p class="follow">对 NFT 特别重要，因为试错路径往往比命中还多。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>减少追踪阶段海量重复的文件系统调用，让 NFT（进而整个函数打包）更快。</p><p class="follow">注释/实现里还会强调：连 <code>ENOENT</code> 也要缓存，否则外部包一层 FS 时，NFT 自己的内部缓存容易失效。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>NFT 把「文件有什么」和「文件不存在」都缓存起来；负缓存专门避免对缺失路径反复 <code>stat</code>，加速依赖追踪。</p></div></li>
</ol>

#### 3.3 Next：批量 trace + 复用 .nft.json

<ol class="steps">
<li class="step plain"><div class="body"><h5>这是 NFT 在 Next.js 构建上的两项加速</h5><p>都为了少做重复的依赖追踪。</p></div></li>
<li class="step plain"><div class="body"><h5>1. 批量 trace</h5><p>Next 有很多页面/入口。若每个页面单独跑一遍 NFT：</p><pre class="tree">页面A trace 一遍
页面B trace 一遍 ← 大量公共依赖重复分析
页面C trace 一遍</pre><p class="follow">批量做法：把多个入口放进一次 <code>nodeFileTrace</code>，共享同一套缓存，再按图把「每个页面用到哪些文件」拆出来。</p><p class="follow">→ 公共依赖只认真分析一次，构建更快。</p></div></li>
<li class="step plain"><div class="body"><h5>2. 复用 .nft.json</h5><p>Next 自己在 <code>next build</code> 时往往已经做过文件追踪，并写出例如：</p><ul><li><code>next-server.js.nft.json</code></li><li>各页面的 <code>*.js.nft.json</code></li></ul><p class="follow">里面记着「这个入口依赖哪些文件」。</p><p class="follow">Vercel 的 Next builder 优先读这些现成结果，能复用就不在部署/打包阶段再完整 trace 一遍；没有或不够用时才回退现场 NFT。</p><p class="follow">→ 少做第二次昂贵的依赖图分析。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><table class="pair"><thead><tr><th>手段</th><th>省什么</th></tr></thead><tbody><tr><td>批量 trace</td><td>多页面重复 trace 的 CPU/IO</td></tr><tr><td>复用 <code>.nft.json</code></td><td>部署侧重复做 Next 已经做过的追踪</td></tr></tbody></table></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Next 多页面一次批量 NFT，并优先吃构建产物里的 <code>.nft.json</code>，避免每个路由单独追、也避免部署时再追一遍。</p></div></li>
</ol>

#### 3.4 Optimized Lambdas / 伪 layer

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Next 很多页面都会变成云函数（Lambda）。若每个页面各自打一个完整包，公共依赖（Next 运行时、<code>node_modules</code> 等）会被复制很多份 → 总体积巨大 → 部署慢、冷启动差。</p></div></li>
<li class="step plain"><div class="body"><h5>核心思路：共享底座 + 每页增量</h5><p>把大家共用的文件抽成一份共享底座，每个页面只再带自己多出来的那部分：</p><pre class="tree">公共底座 = 很大的共享依赖（一份）
页面 A 包 = 底座 + A 的增量
页面 B 包 = 底座 + B 的增量</pre><p class="follow">而不是：</p><pre class="tree">A = 整份依赖 + A
B = 整份依赖 + B   ← 依赖重复打包</pre></div></li>
<li class="step plain"><div class="body"><h5>「伪 layer」是什么意思？</h5><p>云厂商有真·Layer（给函数挂公共依赖层）。</p><p class="follow">这里是 builder 按「公共层 + 差分」来组织打包，效果像分层，但不一定是你在控制台手动配的那种官方 Layer，所以叫 pseudo-layer（伪 layer）。</p></div></li>
<li class="step plain"><div class="body"><h5>Optimized Lambdas 还常包括什么？</h5><p>在体积预算内，把配置相同的多个路由尽量合并进同一个函数包（能塞多少塞多少）；特别大、塞不进去的路由单独拆成大函数。</p><p class="follow">→ 进一步减少函数个数和重复包装。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Optimized Lambdas / 伪 layer = 用共享依赖底座 + 页面差分（并尽量合并路由）打包，避免每个 Lambda 都复制一整份公共依赖，从而减小产物、改善冷启动。</p></div></li>
</ol>

#### 3.5 API 路由 bundling

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>零配置下很多 API 路由（如 <code>/api/a</code>、<code>/api/b</code>、<code>/api/c</code>）若各自打成一个 Lambda，外面的 handler 包装几乎一样，公共部分被复制 N 份 → 函数多、包重复、体积和冷启动都差。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><ol><li>打成一套共享的 bundling handler（多个路由共用同一套入口形态）</li><li>让这些函数带上相同的 handler digest，平台认得「可以合并」</li><li>平台把能合并的合成更少的 Lambda</li><li>运行时根据匹配到的路径（如 <code>x-matched-path</code>）决定执行哪个 API</li></ol></div></li>
<li class="step plain"><div class="body"><h5>和「伪 layer」的区别（一句话）</h5><ul><li>伪 layer / Optimized Lambdas：偏公共依赖底座 + 页面差分</li><li>API bundling：偏相同 handler + 按路径分发，专门收拾大量相似 API 路由</li></ul><p class="follow">目标同类：少重复；机制不同。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>API 路由 bundling = 把大量相似的 API 打成可合并的共享 handler，平台合并函数后按路径分发，避免每个 API 都单独复制一整套包装。</p></div></li>
</ol>

#### 3.6 Edge gzip 体积门禁

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Edge 函数有硬性大小上限（用户代码按 gzip 压缩后计，大约 4MiB 量级）。</p><p class="follow">若构建时不管，部署上去才发现超限 → 失败晚、排查贵。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p>打包 Edge 产物时：</p><ol><li>把用户相关代码块拼起来</li><li>做 gzip</li><li>看压缩后大小是否超过上限</li><li>超了就在构建期直接报错；没超再继续包装部署</li></ol><p class="follow">按平台真实计费/限制口径卡，而不是只看未压缩体积。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>这是防护 + 早失败：避免无效部署，也倒逼产物保持在 Edge 可承受的体积内（间接利好加载/冷启动）。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Edge gzip 体积门禁 = 构建时按 gzip 后大小检查是否超过 Edge 上限，超限立刻失败，避免按错误口径放行或部署后才爆。</p></div></li>
</ol>

#### 3.7 流式打 zip + 固定 mtime

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>云函数上传前要把文件打成 zip。两个坑：</p><ol><li>内存：先把所有文件读进内存再压包 → 大项目峰值内存很高</li><li>缓存不稳：zip 里带真实修改时间，内容没变但时间变了 → 包字节变了 → 哈希/缓存以为「变了」</li></ol></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p class="k">流式打 zip</p><p class="follow">用读流往 zip 里加文件（边读边写），不把所有文件内容同时堆在内存里。</p><p class="k">固定 mtime</p><p class="follow">zip 内每个条目使用同一个写死的修改时间，不写「此刻真实时间」。相同文件内容 → 更容易得到相同 zip → digest/缓存可复现。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><ul><li>流式：构建打 Lambda 包时更省内存、更稳</li><li>固定 mtime：减少「内容没变却因时间戳导致包变了」的无效缓存失效和重复上传</li></ul></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>流式打 zip 控内存；固定 mtime 让相同内容打出稳定 zip，利于内容寻址和缓存。</p></div></li>
</ol>

#### 3.8 Node helpers 懒计算

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Node 云函数运行时会提供好用的请求助手（helpers），例如：</p><ul><li><code>req.query</code></li><li><code>req.cookies</code></li><li><code>req.body</code></li></ul><p class="follow">若每个请求一进来就全部解析，即使用户代码没用到，也白耗 CPU；高流量下很亏。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p>做成懒属性（lazy）：第一次访问才解析，结果可缓存；一直不访问就不动。</p><p class="follow">例如：</p><ul><li>没读 <code>req.body</code> → 不解析 body（尤其没 content-type 时更可直接跳过）</li><li>没用 cookies / query → 不解析对应部分</li></ul></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>按实际用到的字段付费，减少请求路径上的无用解析，降低运行时延迟和 CPU。</p></div></li>
<li class="step plain"><div class="body"><h5>相关补充</h5><p>helpers 整包还可关掉（配置/<code>NODEJS_HELPERS=0</code>），那是「少注入」；懒计算是「注入了也按需算」。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Node helpers 懒计算 = query/cookies/body 等用到再解析，避免每个请求都做全套预处理。</p></div></li>
</ol>

#### 3.9 Python bytecode packing

<p>按「编译成本密度」往 zip 里塞 <code>.pyc</code>（Node 侧主要靠 NFT/打包，别硬吹 Node bytecode）。</p>

#### 3.10 prepareCache

<ol class="steps">
<li class="step plain"><div class="body"><h5>1. 它到底是什么？</h5><p><code>prepareCache</code> 是 Vercel Runtime / Builder API 里的一个可选导出函数。</p><p class="follow">每个构建器（<code>@vercel/next</code>、<code>@vercel/node</code> 等）除了必须实现 <code>build()</code>，还可以实现：</p><pre class="tree">export async function prepareCache(options): Promise&lt;CacheOutputs&gt;</pre><p class="follow">平台文档约定：</p><ul><li>在 <code>build()</code> 成功跑完之后调用</li><li>返回值是一组 File 对象映射（路径 → 文件内容/引用）</li><li>这些文件会被平台存起来，并在该项目下一次构建时，预先填回工作目录 <code>workPath</code></li></ul><p class="follow">所以它不是「一个缓存算法名字」，而是：构建器向平台交「下次构建要预置哪些文件」的正式接口。</p></div></li>
<li class="step plain"><div class="body"><h5>2. 在整次构建生命周期里排在哪？</h5><p>简化时间线：</p><pre class="tree">【上一次构建】
  build() 干活（装依赖、编译、产出）
      ↓
  prepareCache() 收集「值得留下的文件」并交给平台存档
      ↓
  沙箱清理（临时垃圾不留，但平台侧保留这份 cache 清单/内容）
【这一次构建】
  新建沙箱 / 工作目录
      ↓
  把「上一次 prepareCache 的结果」预填进 workPath
      ↓
  analyze / build 继续跑
      ↓  （此时 node_modules、.next/cache 等可能已经在了）
  再调用 prepareCache，为「下下一次」更新缓存</pre><p class="follow">文档原意：新构建开始时，会把上一次 <code>prepareCache</code> 的结果 pre-populate 进 <code>workPath</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>3. 返回的到底是什么？</h5><p>不是随便写个 JSON 配置文件名就完事，而是大致：</p><pre class="tree">{
  "node_modules/lodash/package.json": File对象,
  "node_modules/lodash/get.js": File对象,
  ".next/cache/...": File对象,
  ...
}</pre><p class="follow">也就是：要缓存的文件清单 + 文件本体（或平台能存取的 File 引用）。平台据此持久化；下次构建再写回磁盘上的对应路径。</p><p class="follow">常用收集方式是 <code>glob('**/node_modules/**', workPath)</code> 这类，把匹配到的文件做成映射返回。</p></div></li>
<li class="step plain"><div class="body"><h5>4. 具体会缓存什么？（举例）</h5><p class="k"><code>@vercel/node</code></p><p class="follow">通常按默认 glob 缓存依赖相关路径（如 <code>node_modules</code>、<code>.yarn/cache</code> 等），且注释强调：结果只依赖仓库/工作目录，不依赖某个 entrypoint——多个入口共用同一 builder 时，基础设施可以少调几次 <code>prepareCache</code>，避免重复劳动。</p><p class="k"><code>@vercel/next</code>（更典型）大致包括：</p><ul><li><code>node_modules/**</code>（monorepo 可能缓存整个仓的）</li><li><code>.next/cache/**</code>（Next 编译增量缓存）</li><li><code>.yarn/cache/**</code>（Yarn 缓存，若有）</li></ul><p class="follow">老旧 Next 模式可能直接 <code>return {}</code> 跳过缓存（避免依赖在 production/all 之间切换出问题）。</p><p class="follow">不同 Runtime 列表不同，但思想一致：把「贵、可复用」的装依赖/框架缓存留下。</p></div></li>
<li class="step plain"><div class="body"><h5>5. 这如何变成「性能优化」？</h5><p class="k">没有 prepareCache 时（示意）</p><pre class="tree">每次构建：
  空目录 → yarn/npm install（很慢）
        → next build（.next/cache 也从零长）</pre><p class="k">有 prepareCache 时（示意）</p><pre class="tree">第二次及以后：
  工作目录里先有上一次的 node_modules、.next/cache…
  → install 可变成增量/更快或大量命中
  → Next 能利用已有 cache 加速编译</pre><p class="follow">省的是构建墙钟时间，尤其是装依赖和框架增量编译。</p></div></li>
<li class="step plain"><div class="body"><h5>6. 和你理解的对齐 + 微调</h5><p>你的理解：构建完成返回下次还要用的文件缓存列表，下次从缓存取，不用重新引入加载。</p><p class="k">对的部分</p><p class="follow">就是交一份「要保留的文件集合」，下次构建预置进工作区。</p><p class="k">更精确的说法</p><ul><li>不只是「列表配置」，而是清单 + 文件内容/引用交给平台存</li><li>「不用重新引入加载」更准确是：少做完整重装依赖、少从零重建 <code>.next/cache</code> 等；<code>build()</code> 还是会跑，只是起点不再是空荡荡的目录</li><li>不保证 100% 跳过 install；只是让 install/编译有缓存可吃，通常快很多</li><li>这是构建期优化，不是线上请求冷启动优化（那是 NFT/Lambda 体积那条线）</li></ul></div></li>
<li class="step plain"><div class="body"><h5>7. 重要边界（面试加分）</h5><ol><li><code>build</code> 和 <code>prepareCache</code> 不一定在同一进程，但共享同一套工作区文件系统语义。</li><li>每次部署沙箱是新的；靠 <code>prepareCache</code> 跨构建传可复用文件，不是靠进程内存。</li><li>可选钩子：不做 <code>prepareCache</code> 也能构建，只是下次更慢。</li><li>和客户端 deploy 的 CAS 上传不是一回事：<ul><li>CAS：部署上传源码/产物按内容去重</li><li>prepareCache：云端两次 build 之间复用依赖/框架缓存</li></ul></li></ol></div></li>
<li class="step plain"><div class="body"><h5>8. 一句话收束</h5><p><code>prepareCache</code> 是 Builder 在 build 之后调用的钩子：返回要留给下次构建的文件集合；平台存起来并在下次构建预填工作目录，从而加速后续构建的装依赖与框架缓存复用。</p></div></li>
</ol>

#### 3.11 hardLinkDir

<ol class="steps">
<li class="step plain"><div class="body"><h5>是什么？</h5><p><code>hardLinkDir</code> 是 build-utils 里的工具函数：把一个目录「弄到」另一个（或多个）目标目录时，优先用硬链接（hard link），不行再复制。</p><p class="follow">实现思路来自 pnpm 同类工具。</p></div></li>
<li class="step plain"><div class="body"><h5>硬链接 vs 复制（为啥快）</h5><table class="pair"><thead><tr><th></th><th>复制 <code>copyFile</code></th><th>硬链接 <code>fs.link</code></th></tr></thead><tbody><tr><td>磁盘</td><td>再存一份完整数据</td><td>同一块数据多个路径名</td></tr><tr><td>速度</td><td>慢（读+写很多字节）</td><td>快（几乎只建目录项）</td></tr><tr><td>条件</td><td>通用</td><td>一般要在同一文件系统上</td></tr></tbody></table><p class="follow">所以「拷贝一整棵 <code>node_modules</code> / public」若改成硬链接，墙钟时间和磁盘占用都会好很多。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p>递归遍历源目录，对每个文件：</p><ol><li>先尝试 link 到目标路径</li><li>若跨盘等失败（如 <code>EXDEV</code>）→ 回退成真正复制</li><li>某些情况（如已存在）按错误码处理；目录则 mkdir 后继续递归</li><li>常跳过嵌套的 <code>node_modules</code> 等，避免乱链</li></ol></div></li>
<li class="step plain"><div class="body"><h5>用在哪？</h5><p>构建编排里需要「这份文件树在另一处也要有一份」时：例如物化产物、Gatsby 的 public、prerender 回退等——能链就链，不能链再拷。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p><code>hardLinkDir</code> = 用硬链接「秒级复用」目录树，避免整树字节级复制；跨文件系统时再 fallback 到 copy，从而加速构建期文件物化。</p></div></li>
</ol>

#### 3.12 增量 download

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>云构建时要把部署相关的源文件/文件集下载到工作目录。</p><p class="follow">若每次全量重下所有文件 → 即使用户只改了一个文件，也白白下载整棵树，又慢又费带宽。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p>下载函数支持增量信息（示意）：</p><ul><li><code>filesChanged</code>：这次有变更、需要重新下载的路径</li><li><code>filesRemoved</code>：这次删掉了、本地应去掉的路径</li></ul><p class="follow">逻辑大致是：</p><pre class="tree">对每个已知文件名：
  若在 filesRemoved 里 → 删本地文件
  若提供了 filesChanged 且不在其中 → 跳过，不重下
  否则 → 下载/更新该文件</pre><p class="follow">注释原意：文件没变就不要重新 download；不存在了就 remove。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>只处理变更集和删除集，跳过未改文件，缩短构建前「拉文件」阶段，带宽和 IO 都跟 diff 走。</p></div></li>
<li class="step plain"><div class="body"><h5>和 CAS / prepareCache 的区别（一句话）</h5><ul><li>CAS：按内容哈希决定上传是否可跳过</li><li>增量 download：按 changed/removed 决定构建侧下载是否可跳过</li><li>prepareCache：跨构建复用 <code>node_modules</code> 等缓存目录</li></ul></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>增量 download = 下载部署文件时只拉变更、只删移除项，未改动的文件不重下，加速构建准备。</p></div></li>
</ol>
<p class="follow">证据：<code>packages/node/src/build.ts</code>、<code>packages/next/src/{index,utils,server-build}.ts</code>、<code>packages/build-utils/src/{lambda,hard-link-dir,file-ref}.ts</code>、<code>packages/python/src/bytecode-packing.ts</code>。</p>
<div class="hl"><h5>金句</h5><p>冷启动优化 = 缩小 /var/task + 少做请求期工作 + 构建期缓存。</p></div>

### 四、检测 / 配置解析（隐藏但很“工程”）

#### 4.1 DetectorFilesystem Promise 缓存

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>框架探测会跑很多 detector：有的查 <code>package.json</code>，有的查 <code>next.config.js</code>，有的 <code>readdir</code> 根目录。</p><p class="follow">它们常会重复问同一个路径（「有没有这个文件？」「读一下这个文件」）。</p><p class="follow">若每次都打真实磁盘/网络 → 探测阶段 IO 被放大。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p>DetectorFilesystem 基类给所有读操作加 <code>Map&lt;path, Promise&lt;…&gt;&gt;</code> 缓存：</p><table class="pair"><thead><tr><th>操作</th><th>缓存</th></tr></thead><tbody><tr><td><code>hasPath</code></td><td><code>pathCache</code></td></tr><tr><td><code>isFile</code></td><td><code>fileCache</code></td></tr><tr><td><code>readFile</code></td><td><code>readFileCache</code></td></tr><tr><td><code>readdir</code></td><td><code>readdirCache</code></td></tr></tbody></table><p class="follow">模式统一：</p><pre class="tree">看 Map 里有没有这个 path 的 Promise
有 → 直接 return 同一个 Promise
没有 → 发起真实 _hasPath / _readFile / …
立刻把这个「进行中的 Promise」塞进 Map
再 return 它</pre><p class="follow">关键点：缓存的是 Promise 本身，不是等结果再存。所以两个 detector 同时问 <code>package.json</code>，也只打一次 IO，都挂在同一条 Promise 上。</p></div></li>
<li class="step plain"><div class="body"><h5>额外：readdir 给后续探测「预热」</h5><p><code>readdir</code> 完成后还会：</p><ol><li>目录里真实存在的文件 → 把 <code>fileCache</code> / <code>pathCache</code> 标成 true</li><li>若传入 <code>potentialFiles</code>（候选文件名）→ 不在目录里的标成 false（负缓存）</li></ol><p class="follow">后面 detector 再 <code>hasPath('nuxt.config.js')</code> 之类，往往直接命中，不再 stat。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>多 detector 去重读操作，并发也合并；<code>readdir</code> 一次把「有/没有」写进缓存，减少框架探测的磁盘/网络往返。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>DetectorFilesystem Promise 缓存 = 探测用的虚拟 FS 把每次读操作的 Promise 按路径记住；同路径只真正读一次，并发共享，<code>readdir</code> 还能预填正/负缓存。</p></div></li>
</ol>

#### 4.2 potentialFiles 负缓存

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p><code>readdir</code> 已经知道目录里有哪些文件。</p><p class="follow">但后面很多 detector 还会问：有没有 <code>config.rb</code>？有没有 <code>vercel.json</code>？</p><p class="follow">若每个都再 <code>hasPath</code> / stat 一次 → 明明刚列过目录，还在重复探不存在的文件。</p></div></li>
<li class="step plain"><div class="body"><h5>「负缓存」是什么？</h5><ul><li>正缓存：知道「这个文件存在」→ 以后直接答 true</li><li>负缓存：知道「这个文件不存在」→ 以后直接答 false，不再打磁盘</li></ul><p class="follow">「不存在」也要记住，否则「找不到」会反复变成真实 IO。</p></div></li>
<li class="step plain"><div class="body"><h5>做法</h5><p><code>readdir(dir, { potentialFiles: [...] })</code> 时：</p><ol><li>先做正常 <code>readdir</code>，目录里真实有的文件 → 正缓存（<code>pathCache</code> / <code>fileCache</code> = true）</li><li>再看传入的 <code>potentialFiles</code>（探测侧「可能关心」的文件名）</li><li>只处理当前目录一层的文件名（<code>basename(path) === path</code>，不含 <code>app1/xxx</code> 这种嵌套）</li><li>候选里不在目录列表中的 → 写入：</li></ol><pre class="tree">fileCache[path] = Promise.resolve(false)
pathCache[path] = Promise.resolve(false)</pre><p class="follow">之后 <code>hasPath('config.rb')</code> 直接 false，不再调用底层 <code>_hasPath</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>眼见为实（测试里的行为）</h5><p>根目录只有 <code>package.json</code>、<code>packages/</code>，调用：</p><pre class="tree">readdir('/', { potentialFiles: ['config.rb'] })</pre><p class="follow">之后：</p><table class="pair"><thead><tr><th>询问</th><th>结果</th><th>是否再打底层 FS</th></tr></thead><tbody><tr><td><code>hasPath('package.json')</code></td><td>true</td><td>否（正缓存）</td></tr><tr><td><code>hasPath('config.rb')</code></td><td>false</td><td>否（负缓存）</td></tr><tr><td><code>hasPath('tsconfig.json')</code></td><td>false</td><td>会（没进 potentialFiles，不能擅自断定）</td></tr></tbody></table><p class="follow">要点：负缓存不是「目录里没有的一律记成不存在」，而是「调用方声明过的候选里、且目录列表里没有的」才记成不存在。未声明的路径仍可能真实探测。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>用一次目录列表把一批「探测常问但往往不存在」的文件标成 false，砍掉后续 detector 对缺失文件的重复 stat。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>potentialFiles 负缓存 = <code>readdir</code> 时带上探测器可能查的文件名；目录里没有的候选直接缓存为不存在，后续 <code>hasPath</code> 不再打盘。</p></div></li>
</ol>

#### 4.3 框架探测 Promise.all

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Vercel 要判断项目是 Next、Nuxt、Remix……框架列表很长。</p><p class="follow">若一个接一个跑 detector → 大量 <code>hasPath</code> / <code>readFile</code> 串行排队，探测变慢。</p><p class="follow">这些检查彼此独立，适合并行。</p></div></li>
<li class="step plain"><div class="body"><h5>做法（两层并行）</h5><p class="k">1）框架与框架之间（主优化）</p><p class="follow"><code>detectFramework</code> / <code>detectFrameworks</code> / <code>detectFrameworkRecord</code> 都是：</p><pre class="tree">Promise.all(
  frameworkList.map(framework => matches(fs, framework))
)</pre><p class="follow">整份列表同时探测，再 <code>orderFrameworkMatches</code> 排序、处理 supersedes，取最终结果。</p><p class="k">2）单个框架内部的 every</p><p class="follow">某个框架要求「这些条件全都满足」时：</p><pre class="tree">Promise.all(every.map(item => check(item)))</pre><p class="follow"><code>every</code> 里的多项检查并行。</p><p class="follow">对比：<code>some</code>（满足任一即可）是 for + await，命中就 break——短路比并行更省，因为多跑无意义。</p></div></li>
<li class="step plain"><div class="body"><h5>和 Promise 缓存怎么配合？</h5><p>多框架并行会同时问 <code>package.json</code>、根目录文件。</p><p class="follow">DetectorFilesystem 缓存的是 Promise：同路径只真正读一次，大家挂同一条 Promise。</p><p class="follow">→ 并行不翻倍打盘，多数时间叠在一起等同一批 IO。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>把「串行扫几十个框架」变成「一起跑、共享 FS 缓存」；探测总时长接近最慢那几次真实 IO，而不是次数 × 单次延迟。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>框架探测 <code>Promise.all</code> = 对框架列表（以及 <code>every</code> 条件）并行 matches；配合 FS 的 Promise 缓存，同文件只读一次，探测从串行排队变成重叠等待。</p></div></li>
</ol>

#### 4.4 Oxc 优先解析 static config

<ol class="steps">
<li class="step plain"><div class="body"><h5>背景：函数里常有一段「配置」</h5><p>Serverless / Edge 入口文件里，除了业务 handler，常会写：</p><pre class="tree">export const config = {
  runtime: 'edge',
  maxDuration: 30,
};</pre><p class="follow">构建/部署前需要知道这些值：用 Edge 还是 Node、超时多久、内存/区域等，才能按配置去打包和调度。</p></div></li>
<li class="step plain"><div class="body"><h5>为什么不能直接跑这个文件？</h5><p>文件里还有真实业务逻辑（连库、读环境变量等）。真去 import / 执行：</p><ul><li>可能触发副作用、缺环境就报错</li><li>慢、也不安全</li></ul><p class="follow">所以只能静态解析：把源码当文本，从语法树里抽出 <code>export const config</code>，不执行业务代码。</p><p class="follow">「抽出」≠ 删掉；配置读走后，函数代码仍会正常打包、部署、运行。</p></div></li>
<li class="step plain"><div class="body"><h5>以前怎么抽？—— ts-morph</h5><p>主要靠 ts-morph（基于 TypeScript 那套能力读 AST）。</p><p class="follow">兼容性好，但偏重、偏慢：只为抠一个小对象，却请了一套较重的 TS 解析能力。函数一多，成本会叠起来。</p></div></li>
<li class="step plain"><div class="body"><h5>现在怎么抽？—— Oxc 优先，失败再回退</h5><p><code>@vercel/static-config</code> 的 <code>getConfig</code>：</p><pre class="tree">① 先用 oxc-parser（Rust 原生、轻量快）解析源文件，抽出 config
      ↓ 成功 → 直接用（热路径）
② 失败（语法太怪 / Oxc 不支持的节点 / oxc-parser 加载失败等）
      ↓
   再回退 ts-morph（慢但更兼容）</pre><p class="follow">oxc-parser 还是懒加载：原生模块挂了也不直接打崩构建，而是走 ts-morph。</p><p class="follow">观测上会标记这次是 oxc 还是 ts-morph、为何回退（load / parse / unsupported_node 等）。</p><p class="follow">抽出后会对 config 对象做 schema 校验（字段类型是否合法）；那是校验配置内容，不是「整份函数写法不合规就不让跑」。</p></div></li>
<li class="step plain"><div class="body"><h5>优化了啥？</h5><p>日常绝大多数「普通字面量 config」走 Oxc 快路径，少付 ts-morph 的重解析成本；怪写法仍有兼容兜底。</p><p class="follow">省的是「读配置」这段时间，不是省掉函数本身的执行。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>部署前要从源码里不执行地抽出 <code>export const config</code>；Oxc 优先做这件事以加速，抠不出或加载失败再回退 ts-morph。</p></div></li>
</ol>
<p class="follow">证据：<code>packages/fs-detectors</code>、<code>packages/static-config</code>。</p>

### 五、CI / Monorepo（体现「平台公司怎么控成本」）

#### 5.1 Turbo affected testing

<ol class="steps">
<li class="step plain"><div class="body"><h5>先补几个概念</h5><table class="pair"><thead><tr><th>概念</th><th>含义</th></tr></thead><tbody><tr><td>Monorepo</td><td>很多包放在同一个 git 仓库（本仓库有 CLI、各种 runtime、<code>build-utils</code> 等几十个包）</td></tr><tr><td>Unit test</td><td>测单个模块/函数，快、轻</td></tr><tr><td>E2E（端到端）</td><td>测整条真实流程（构建、部署相关链路等），慢、重，但更接近真实使用</td></tr><tr><td>CI</td><td>提 PR / 推代码后，服务器自动跑测试与检查</td></tr><tr><td>Turbo（Turborepo）</td><td>monorepo 任务编排工具：按包跑 build/test、做缓存、用 <code>--filter</code> 限定范围</td></tr><tr><td>Affected</td><td>「这次改动波及到的」包，不是仓库里每一个包</td></tr></tbody></table><p class="follow">没有 affected 时：每次 CI 容易变成「全仓库 unit + e2e」→ 包一多就极慢。</p><p class="follow">有了 affected：只测该测的，CI 才扛得住。</p></div></li>
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Vercel 这个仓库是大型 monorepo。</p><p class="follow">若每个小 PR 都跑全部包的测试：</p><ul><li>改一行 python 也要等 cli、node、一堆无关 e2e</li><li>反馈慢、机器浪费、队列拥堵</li></ul><p class="follow">目标：在「够安全」的前提下，尽量少跑测试。</p></div></li>
<li class="step plain"><div class="body"><h5>「Affected」到底包含谁？</h5><p>相对 PR 的 base（通常是 main），看 git 改了哪些文件，再结合包依赖图算出：</p><ol><li>直接变更：文件落在哪个包里，那个包算 affected</li><li>间接波及：依赖这些包的包也算（A 变了，依赖 A 的 B、C 也可能坏）</li><li>通常还会筛：真正有 <code>test</code> / <code>type-check</code> 等任务的包</li></ol><p class="follow">Turbo 侧常见写法：<code>--filter=package-name...</code></p><p class="follow">后面的 <code>...</code> 表示带上 dependents（依赖方）。</p><p class="follow">本地可预览：</p><pre class="tree">node utils/test-affected.js main</pre></div></li>
<li class="step plain"><div class="body"><h5>整条链路怎么走？</h5><pre class="tree">① 确定对比基准：PR base SHA（如 main）
↓
② Turbo（GraphQL 查询等）根据变更文件 + 依赖图
→ 列出 affected 包
↓
③ 看变更是否碰到「基础设施」
→ 决定 e2e 是「只相关」还是「扩大/全开」
↓
④ 生成 turbo --filter，只对这些包跑 test / type-check 等
↓
⑤ 未受影响的包：本次 CI 跳过</pre><p class="follow">关键实现大致在：</p><ul><li><code>utils/get-affected-packages.js</code> / <code>utils/test-affected.js</code></li><li><code>utils/affected-query.gql</code></li><li><code>.github/workflows/test.yml</code></li><li>说明文档：<code>.github/AFFECTED_TESTING.md</code></li></ul><p class="follow">没有可用 base SHA 时（例如某些全量场景）会退回测全部，保底。</p></div></li>
<li class="step plain"><div class="body"><h5>Unit 和 E2E 策略不一样</h5><p class="k">Unit</p><ul><li>基本跟着 affected 走：改了谁、谁依赖谁，就测谁</li><li>目标是快反馈</li></ul><p class="k">E2E</p><ul><li>更常跨包、测集成，所以要额外判断：<ul><li>只改某个业务包 → 往往只跑相关 e2e</li><li>改了基础设施 → 可能触发全部 e2e（怕漏集成问题）</li></ul></li></ul><p class="follow">典型会触发「全量 e2e」的基建（文档所列思路）：</p><ul><li><code>.github/workflows/</code>、<code>turbo.json</code></li><li>根 <code>package.json</code>、<code>pnpm-lock.yaml</code></li><li><code>utils/*.js</code>、共享 test 工具</li><li><code>packages/build-utils/src/</code> 等会影响所有 builder 的底层</li></ul><p class="follow">可以记：</p><ul><li>Unit：按依赖图精确缩小</li><li>E2E：平时缩小，动基建时放大甚至全开</li></ul></div></li>
<li class="step plain"><div class="body"><h5>两个小例子</h5><p>假想依赖：</p><pre class="tree">build-utils ← 底层，很多人依赖
↑
node
↑
cli
python ← 相对独立的一条线</pre><p class="k">例子 A：只改 python</p><ul><li>Affected ≈ python</li><li>cli / node / build-utils 这次不测</li><li>CI 快</li></ul><p class="k">例子 B：改 build-utils</p><ul><li>Affected ≈ build-utils + 依赖它的 node、cli 等</li><li>又因属于基建，e2e 可能扩大/全开</li><li>CI 慢，但更稳</li></ul></div></li>
<li class="step plain"><div class="body"><h5>优化收益是什么？</h5><table class="pair"><thead><tr><th>没有 affected</th><th>有 affected</th></tr></thead><tbody><tr><td>每次接近全仓库测试</td><td>按变更影响面测试</td></tr><tr><td>小 PR 也等很久</td><td>小 PR 明显加快</td></tr><tr><td>机器时间浪费在无关包上</td><td>算力集中在可能坏的地方</td></tr><tr><td>—</td><td>动基建时仍可全量 e2e，不牺牲关键集成安全</td></tr></tbody></table><p class="follow">本质：用「变更影响分析」换 CI 时间，不是少写测试，而是少跑这次用不上的测试。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Turbo affected testing = 用 Turbo 根据 git 变更和包依赖图算出受影响包，CI 只测这些包；基建变更则扩大或全开 e2e。</p></div></li>
</ol>

#### 5.2 Remote cache + host/platform key

<ol class="steps">
<li class="step plain"><div class="body"><h5>这条优化在优化什么？</h5><p>对象是 Turborepo 的任务缓存（<code>turbo run build</code> / <code>test-unit</code> / <code>test-e2e</code> 等），不是 CLI 启动，也不是用户项目的 Deploy CAS。</p><p class="follow">要同时做到两件事：</p><ol><li>Remote cache：让 CI 机器之间共享任务结果，少做重复 build/test</li><li>host/platform key：把运行环境写进缓存指纹，避免环境不同却误用同一份结果</li></ol><p class="follow">缺一不可：只有远程缓存会快但不安全；只有环境 key 没有共享，换机器仍要重跑。</p></div></li>
<li class="step plain"><div class="body"><h5>Turbo 缓存在干什么？（前置）</h5><p>Turbo 对每个任务根据 <code>inputs</code> 算一把哈希钥匙：</p><pre class="tree">钥匙相同 → 复用上次产物/日志（HIT）
钥匙不同 → 重新执行，再存一份（MISS）</pre><p class="follow">本地默认缓存在本机（如 <code>.turbo/cache</code>）。</p><p class="follow">CI 每次可能是新机器，本机缓存带不走 → 需要 Remote cache。</p></div></li>
<li class="step plain"><div class="body"><h5>Remote cache：结果存到哪里、怎么用？</h5><p class="k">含义</p><p class="follow">任务结果上传到团队共享的远程缓存（本仓库 CI 用 Vercel Remote Cache），其它 job / 其它机器用同一把钥匙可以下载复用。</p><p class="k">本仓库怎么接通（你在源码里能看到的）</p><p class="follow">CI（如 <code>.github/workflows/test.yml</code>）先跑：</p><pre class="tree">- uses: vercel/setup-turborepo-remote-cache-action@...
  with:
    team: ${{ vars.TURBO_TEAM }}</pre><p class="follow">Action 运行时用 GitHub OIDC 向 Vercel 换临时凭证，写入环境变量：</p><ul><li><code>TURBO_TOKEN</code>：访问远程缓存的通行证（不进 git）</li><li><code>TURBO_TEAM</code>：缓存在哪个团队命名空间（来自 GitHub vars）</li></ul><p class="follow">之后同一 job 里照常：</p><pre class="tree">turbo run test-unit --filter=...</pre><p class="follow">没有单独的「上传命令」。 Turbo 自己：</p><pre class="tree">算哈希 → 问远程有没有
有 → 下载 artifact，恢复 outputs + 日志，跳过执行
无 → 本地执行 → 成功后把结果按同一哈希上传</pre><p class="k">上传地址</p><p class="follow">本仓库不写死自定义 URL；不设 <code>TURBO_API</code> 时默认走 Vercel Remote Cache API。自建缓存才配 <code>TURBO_API</code>。</p><p class="k">上传的具体内容</p><table class="pair"><thead><tr><th>内容</th><th>说明</th></tr></thead><tbody><tr><td>任务 outputs</td><td>如根 <code>turbo.json</code> 里 build 的 <code>dist/**</code></td></tr><tr><td>任务日志</td><td>命中时回放终端输出</td></tr><tr><td>钥匙</td><td>由 <code>inputs</code> 算出的哈希（不是给人看的「版本清单」）</td></tr></tbody></table><p class="follow">不是整仓打包，而是每个任务一份产物包。</p></div></li>
<li class="step plain"><div class="body"><h5>host / platform / native key：解决什么问题？</h5><p>有些任务结果依赖环境。若指纹只看源码：</p><pre class="tree">Linux + Node 20 跑完 → 上传
macOS + Node 22 源码相同 → 误 HIT → 可能错复用</pre><p class="follow">因此跑任务前先执行 <code>utils/gen.js</code>（Turbo 任务 <code>//#generate:cache-keys</code>），生成三个 JSON，作为相关任务的 <code>inputs</code>：</p><table class="pair"><thead><tr><th>文件</th><th>大致指纹</th><th>典型用途</th></tr></thead><tbody><tr><td><code>turbo-host-cache-key.json</code></td><td>OS + CPU 架构（+ <code>cacheVersion</code>）</td><td>主要跟宿主机有关的产物</td></tr><tr><td><code>turbo-platform-cache-key.json</code></td><td>再加 Node 版本、CI 镜像等</td><td>一般平台敏感的 test/e2e</td></tr><tr><td><code>turbo-native-cache-key.json</code></td><td>platform 信息 + Go 等</td><td>原生/Go 相关构建</td></tr></tbody></table><p class="follow">各包 <code>turbo.json</code> 里常见：<code>dependsOn: ["//#generate:cache-keys"]</code>，并把对应 key 文件列入 <code>inputs</code>。</p><p class="follow">环境变了 → JSON 变了 → 哈希变了 → 强制 MISS。</p><p class="follow"><code>cacheVersion</code> 还可在缓存被污染时手动 bump，让旧远程条目全体失效。</p></div></li>
<li class="step plain"><div class="body"><h5>和「依赖升级会不会乱」的关系</h5><p>远程缓存不是「记下包版本后永远按旧报告放行」。</p><p class="follow">依赖 / lockfile / workspace 包产物变了 → 通常会改变 <code>inputs</code> → 新钥匙 → 旧缓存对不上 → 重跑。</p><p class="follow">host/platform key 管的是环境维度；lockfile、<code>package.json</code>、<code>$TURBO_DEFAULT$</code>、<code>^build</code> 依赖产物等管的是代码与依赖维度。</p><p class="follow">只有「实际影响结果的东西没写进 <code>inputs</code>」时才会错误命中——那是配置洞，不是 Remote cache 故意忽略版本。</p></div></li>
<li class="step plain"><div class="body"><h5>和 Affected testing 怎么分工？</h5><table class="pair"><thead><tr><th>优化</th><th>作用</th></tr></thead><tbody><tr><td>Turbo affected testing</td><td>无关包根本不跑</td></tr><tr><td>Remote cache + host/platform key</td><td>该跑的任务里，能安全复用就复用</td></tr></tbody></table><p class="follow">两者叠加：少跑 + 跑过的可跨机器共享。</p></div></li>
<li class="step plain"><div class="body"><h5>一条完整流水线（面试可画）</h5><pre class="tree">CI 启动
→ setup remote cache（写入 TURBO_TOKEN / TURBO_TEAM）
→ generate:cache-keys（写出 host/platform/native JSON）
→ turbo run …
      用源码 + lock/依赖产物 + 环境 key 等算哈希
→ 远程 HIT：下载 outputs/日志，跳过
→ 远程 MISS：执行任务 → 上传 outputs/日志</pre></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>CI 用 Vercel Remote Cache 跨机器共享 Turbo 任务结果以加速；并用 host/platform（及 native）环境指纹作为缓存输入，保证只有环境兼容时才命中。</p></div></li>
</ol>

#### 5.3 测试分片

<ol class="steps">
<li class="step plain"><div class="body"><h5>「分片」是啥意思？</h5><p>把一大坨测试拆成多份，分给多台 CI 机器同时跑，最后都通过才算过。</p><p class="follow">类比：100 道题一个人做要 100 分钟；拆成 5 份给 5 个人，墙上时钟大约 20 分钟量级（再加一点准备开销）。</p><p class="follow">注意：总计算量不见得变少，变少的是等待时间（墙钟时间）。</p></div></li>
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>这个 monorepo 测试很多（尤其 CLI unit、各 runtime e2e）。</p><p class="follow">若一个 job 从头跑到尾：</p><ul><li>容易顶满超时</li><li>PR 反馈极慢</li><li>一台机器 CPU 吃不满「并行机器」的红利</li></ul><p class="follow">所以 CI 做测试分片（sharding / chunking）。</p></div></li>
<li class="step plain"><div class="body"><h5>本仓库怎么做？（核心脚本）</h5><p>主要靠 <code>utils/chunk-tests.js</code>，在 <code>.github/workflows/test.yml</code> 里生成 GitHub Actions matrix：</p><pre class="tree">先结合 affected 算出要测哪些包/哪些测试文件
↓
intoChunks：把文件列表切成多块（受 min/max 限制，e2e 一类常见最多约 7 片）
↓
每个 matrix 格子 = 一台机器跑「某一包 + 某一片测试」
↓
turbo run &lt;testScript&gt; --filter=&lt;包&gt; -- &lt;这片的文件或 --shard&gt;</pre><p class="follow">切分函数大意：</p><pre class="tree">intoChunks(min, max, 文件数组)
→ 按 max 片上限，尽量均分文件路径</pre><p class="follow">不同脚本还有不同策略，例如某些 e2e <code>max: 7</code>；还可叠加 OS × Node 版本矩阵（那是覆盖面，不只是分片）。</p></div></li>
<li class="step plain"><div class="body"><h5>两种常见「一片」长什么样？</h5><p class="k">方式 A：按测试文件路径分片（chunk）</p><pre class="tree">Job 1 拿到文件 a.test.ts b.test.ts …
Job 2 拿到另一批路径</pre><p class="follow">Turbo/Vitest 只跑这一批。</p><p class="k">方式 B：Vitest 官方 <code>--shard=i/n</code>（<code>useVitestShards</code>）</p><p class="follow">例如 CLI 相关：<code>VITEST_SHARD=6/7</code> → <code>vitest --shard=6/7</code></p><p class="follow">表示「共 7 片里的第 6 片」，由 Vitest 按自己的规则均分用例/文件。</p><p class="follow"><code>packages/cli/scripts/test.mjs</code> 会读 <code>VITEST_SHARD</code> 并传给 vitest。</p><p class="follow">注释里也写了：Vercel 自家 CI 可能用大 CPU 一台跑；GitHub Actions 则拆成多个 job + shard。</p></div></li>
<li class="step plain"><div class="body"><h5>和前面优化的关系</h5><table class="pair"><thead><tr><th>优化</th><th>作用</th></tr></thead><tbody><tr><td>Affected testing</td><td>哪些包要测</td></tr><tr><td>测试分片</td><td>选定的测试里，怎么拆到多台机器并行</td></tr><tr><td>Remote cache</td><td>某片/某任务若输入没变，可命中缓存少干活</td></tr></tbody></table><p class="follow">顺序直觉：先决定测谁（affected）→ 再切开并行（分片）→ 能缓存则缓存。</p></div></li>
<li class="step plain"><div class="body"><h5>小例子</h5><p>假设 <code>@vercel/cli</code> 的 unit 有很多文件，CI 拆成 7 片：</p><pre class="tree">Job shard 1/7 → 跑第 1 份
Job shard 2/7 → 跑第 2 份
…
Job shard 7/7 → 跑第 7 份
（可同时进行）</pre><p class="follow">全部绿 → 这包 unit 过；任一红 → 失败。</p><p class="follow">墙钟时间接近「最慢那一片」，而不是「所有文件串行总和」。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>测试分片 = 用 <code>chunk-tests.js</code>（及 Vitest <code>--shard</code>）把大测试集拆成多个 CI matrix job 并行跑，缩短 PR 等待时间；常与 affected、Turbo remote cache 一起用。</p></div></li>
</ol>

#### 5.4 turbo-ignore

<p>monorepo 无相关变更可跳过 Vercel 构建。</p>
<p class="follow">证据：<code>.github/AFFECTED_TESTING.md</code>、<code>utils/chunk-tests.js</code>、<code>turbo.json</code>。</p>

### 六、运行时延迟（补充分）

#### 6.1 Response streaming

<p>可选，降 TTFB / 内存。</p>

#### 6.2 waitUntil

<ol class="steps">
<li class="step plain"><div class="body"><h5>要解决什么问题？</h5><p>Serverless / Edge 函数里，常有两类活：</p><ol><li>用户等着用的：算好结果，尽快返回 Response</li><li>可以稍后做的：打点、写日志、报错到监控、发内部 webhook……</li></ol><p class="follow">若全部 await 完再 return：</p><pre class="tree">用户请求 → 业务逻辑 → 等日志/打点全部完成 → 才返回</pre><p class="follow">用户感知延迟 = 主逻辑 + 后台杂活，白白变慢。</p></div></li>
<li class="step plain"><div class="body"><h5>waitUntil 做什么？</h5><p>告诉运行时：</p><p class="follow">响应可以先发给用户；但函数先别立刻冻住/退出，等我交进去的这个 Promise 做完。</p><p class="follow">典型写法（<code>@vercel/functions</code>）：</p><pre class="tree">import { waitUntil } from '@vercel/functions';
export function GET(request) {
  waitUntil(fetch('https://example.com/analytics')); // 后台继续
  return new Response('OK'); // 马上返回
}</pre><p class="follow">Edge 上也有 <code>ctx.waitUntil(promise)</code>，语义相同。</p><p class="follow">平台会延长这次请求对应的执行寿命，直到这些 Promise settle（仍受 <code>maxDuration</code> 等限制）。</p></div></li>
<li class="step plain"><div class="body"><h5>「性能」优化的是哪一层？</h5><p>优化的是用户侧延迟（TTFB / 响应时间），不是少干活：</p><table class="pair"><thead><tr><th></th><th>不把杂活丢进 waitUntil</th><th>用 waitUntil</th></tr></thead><tbody><tr><td>用户何时拿到响应</td><td>等主逻辑 + 打点全做完</td><td>主逻辑完就可以返回</td></tr><tr><td>打点/日志</td><td>仍会做</td><td>仍会做，但在响应之后继续</td></tr><tr><td>计费/时长</td><td>函数仍可能跑满后台时间</td><td>后台仍占用执行时间，只是不挡响应</td></tr></tbody></table><p class="follow">所以：快的是「用户等到的时间」，不是「服务器总工作量为零」。</p></div></li>
<li class="step plain"><div class="body"><h5>和「直接不 await」的区别</h5><p>在普通 Node 里自己 <code>fetch(...)</code> 不 await 就 return，进程/隔离环境可能马上结束，后台请求被掐掉。</p><p class="follow"><code>waitUntil</code> 是和平台约定：先回应用户，但保活到后台 Promise 结束（Node/Edge 行为已对齐；超时会有告警路径）。</p></div></li>
<li class="step plain"><div class="body"><h5>适合 / 不适合</h5><p class="k">适合</p><p class="follow">日志、分析、错误上报、缓存预热、非关键副作用。</p><p class="k">不适合</p><p class="follow">用户响应里必须用到的结果（仍应 await）；也不能假设后台一定在超时前跑完。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p><code>waitUntil</code> = 先返回响应给用户，同时向平台登记后台 Promise，让函数在响应后继续跑完打点/日志等；优化的是用户等待时间，而不是取消这些工作。</p></div></li>
</ol>

#### 6.3 Remix skew cookie

<ol class="steps">
<li class="step plain"><div class="body"><h5>Skew 问题与 __vdpl</h5><p>发版后，用户可能还拿着旧前端资源，请求却打到新部署（或反过来），前后版本拧巴，叫 version skew。</p><p class="follow">Vercel Skew Protection 用 cookie <code>__vdpl=&lt;部署ID&gt;</code> 标记「钉在哪次部署」；浏览器后续同站请求会自动带上 cookie，边缘才能做版本对齐。</p><p class="follow">必须用 cookie：普通自定义响应头不会在下次整页导航时自动变回请求头。部署 ID 来自 <code>VERCEL_DEPLOYMENT_ID</code>；未开 Skew 则不插入相关规则。</p></div></li>
<li class="step plain"><div class="body"><h5>性能坑：在 SSR 上 Set-Cookie</h5><p>若在渲染函数响应里直接 <code>Set-Cookie: __vdpl=...</code>，即便写了 <code>Cache-Control: s-maxage=...</code>，CDN 也常因 Set-Cookie 拒绝公共缓存。</p><p class="follow">结果是：Skew 有了，文档却总回源，缓存头等于白写——慢在回源，不是「没有 <code>__vdpl</code> 所以不知道版本」。</p></div></li>
<li class="step plain"><div class="body"><h5>优化做法：路由层盖 cookie</h5><p><code>@vercel/remix</code>（React Router 构建）在 <code>VERCEL_SKEW_PROTECTION_ENABLED=1</code> 且有部署 ID 时，插入 <code>getSkewProtectionRoute()</code>：</p><ul><li>匹配 document 导航（<code>Sec-Fetch-Dest: document</code>）</li><li>由路由层设置 <code>__vdpl=...; Path=/; SameSite=Strict; Secure; HttpOnly</code></li><li><code>continue: true</code>：只装饰响应，继续走静态/SSR</li><li>规则靠前：CDN HIT、预渲染页也能盖上 cookie</li></ul><p class="follow">这样 源站文档响应本身无 Set-Cookie，CDN 可按 <code>s-maxage</code> 缓存；cookie 仍在出站时种上，Skew 保留。</p></div></li>
<li class="step plain"><div class="body"><h5>优化点（一句话）</h5><p>不是发明部署 ID，而是把 <code>__vdpl</code> 从 SSR Set-Cookie 挪到路由层，避免废掉文档 CDN 缓存，在 Skew 保护下仍能边缘命中、少回源。</p></div></li>
</ol>

#### 6.4 Client 请求合并

<ol class="steps">
<li class="step plain"><div class="body"><h5>用一个场景理解</h5><p>你执行一条 CLI 命令（比如 <code>vercel deploy</code>）。命令跑起来后，好几个模块几乎同时想问同一件事：</p><p class="follow">「当前登录的是谁？」</p><p class="follow">比如打点要 user id、scope 要用户信息、别的逻辑也要。</p><p class="follow">它们都会调用类似 <code>getUser()</code>。</p><p class="follow">没有合并时：每人各打一次 <code>/v2/user</code> → 同样的请求发 3 遍，又慢又浪费。</p><p class="follow">有合并时：</p><ol><li>第一个调用真正发网络请求，并把「正在进行中的 Promise」记下</li><li>紧接着的调用发现已经有人在问了 → 不新发请求，共用这一个 Promise</li><li>结果回来后，大家都拿到同一份用户数据，并缓存在 Client 上</li><li>之后再问 → 直接读内存，不再打网</li></ol><p class="follow">团队列表 <code>getTeams</code> 同理。重新登录（reauth）也会把并发挤成一条流程，避免同时弹多次。</p></div></li>
<li class="step plain"><div class="body"><h5>优化点是什么？</h5><p>把「同一时刻、同一身份类问题」从 N 次 API 收成 1 次；同一次 CLI 进程里后续再问走缓存。</p></div></li>
<li class="step plain"><div class="body"><h5>范围（避免误解）</h5><p>这是 CLI 的 Client（<code>packages/cli</code>）对 user / teams / reauth 等热路径做的合并，不是对所有 HTTP 请求按 URL 自动去重，也不是部署包 <code>packages/client</code>。</p></div></li>
<li class="step plain"><div class="body"><h5>一句话</h5><p>Client 请求合并 = 一次命令里多处同时要用户/团队信息时，共用同一次进行中的请求并缓存结果，避免重复打 API。</p></div></li>
</ol>
