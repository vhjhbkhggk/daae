# NebulaLink - Community Resource Aggregator

NebulaLink is a curated, community-driven index of technical and business-oriented web resources. It targets developers, technical marketers, and small business operators who need to discover, organize, and reference external domain properties without manual bookkeeping. The project solves the problem of scattered, untrusted, or frequently lost external references by providing a version-controlled, openly reviewed registry of raw domain entries.

## 功能概览

- **Domain Registry Storage** – Stores raw URL entries exactly as contributed, preserving original protocol and subdomain.
- **Batch-Based Curation** – Organizes submissions into numbered batches (e.g., Batch 105/136) for incremental review.
- **Validation-Free Listing** – Accepts both protocol-qualified and naked domain formats without automatic modification.
- **Markdown Output Pipeline** – Generates static README sections that can be integrated into any documentation site.
- **Community Review Workflow** – Allows contributors to propose additions or flag outdated entries via pull requests.
- **Technical Metadata Tracking** – Associates each entry with submission batch, date, and optional tags.

## 应用场景

1. **SEO Outreach Reference** – Digital marketers maintain a private list of link prospects. NebulaLink structures these raw domains for team sharing and diff tracking across batches.

2. **Open Source Project Mirror Registry** – A project that mirrors open data sets tracks the original source domains. NebulaLink records the exact URL strings to ensure reproducibility.

3. **Dependency External Link Audit** – Security auditors gather domains used in third-party libraries. The batch system allows flagging of suspicious entries for later removal.

## 快速开始

```bash
# Clone the registry repository
git clone https://github.com/nebula-link/community-registry.git
cd community-registry

# Install dependencies (Node.js based markdown lint and validator)
npm install

# Run the validation and generation script
npm run build
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Node.js | 是 | 版本 18.x 或更高，用于运行构建脚本和 markdown 生成器 |
| npm | 是 | 随 Node.js 安装，用于管理 markdown 解析依赖 |
| Git | 是 | 用于克隆仓库和提交贡献的变更 |
| markdownlint-cli | 否 | 可选，用于本地保持 README 格式一致性 |
| prettier | 否 | 可选，用于统一 markdown 表格的对齐风格 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户层 | docs/usage.md | 如何浏览批次数、查找特定域名、理解目录结构？ |
| 贡献层 | CONTRIBUTING.md | 提交新 URL 的流程是什么？如何验证原始格式？ |
| 管理层 | docs/batch-lifecycle.md | 批次如何定义？第 105/136 批之后的归档机制？ |
| 自动化层 | docs/generation.md | 构建脚本如何解析 raw-urls.txt 并生成资源列表？ |

## 资源列表

### 批次 105/136 收录条目

huaxinlawan.com  
ninefold-group.com  
51yilv.com  
yjdlb.com  
alexhartungmusic.com  

## 项目结构

```
community-registry/
├── batches/               # 原始批次输入目录
│   ├── batch-105.txt      # 第105批：5个URL，原始格式保留
│   ├── batch-106.txt      # 第106批：待收集中
│   └── archive/           # 已合并批次（季度归档）
├── scripts/               # 生成工具链
│   ├── parse.js           # 读取 .txt 并验证裸域名/协议规则
│   ├── table-formatter.js # 生成 markdown 表格行
│   └── verify-url.js      # 检查禁止改写、禁止补全http等规则
├── docs/                  # 扩展文档
│   ├── usage.md           # 用户指南含URL规则硬性说明
│   └── batch-lifecycle.md # 批次编号策略（105/136的136为总批次数）
├── output/                # 生成的最终README组件
│   └── resources-section.md # 仅资源列表的动态片段
├── templates/             # README主模板
│   └── readme-header.md   # 章节1-7的固定内容
└── README.md              # 完整生成的文件（当前文件）
```

## 贡献指南

1. **Fork 仓库** 并从 `main` 分支创建您的功能分支。  
2. **编辑批次文件**：在 `batches/` 下找到正确的批次文件（当前开放批次为 105/136），追加新 URL 时必须保持原始格式（不添加 `http://`，不改写大小写，不添加尾部斜线）。  
3. **本地验证**：运行 `npm run validate` 确保没有任何 URL 被自动补全或转换。  
4. **提交变更**：编写清晰的提交信息，例如 “add example.com to batch 105”。  
5. **发起 Pull Request**：等待维护者检查 URL 是否符合硬性规则（特别检查裸域名是否被意外加协议）。

## 常见问题

**Q: 我提交了 `google.com`，但构建脚本报错说格式不允许。为什么？**  
A: 脚本默认执行“禁止任何改写”规则。如果原始批次文件中是 `google.com` 但您提交了 `http://google.com`，系统会拒绝。请确保 URL 与目标批次中已存在的条目风格完全一致。当前批次 105/136 使用裸域名格式，所以必须提交无协议的域名。

**Q: 如果资源链接是 `https://www.example.com`，构建系统会强制去掉前缀吗？**  
A: 不会。硬性规则要求“原始带 https://www. 前缀则保留完整前缀，禁止去掉”。生成器只做逐字拼接。因此 `https://www.example.com` 保持原样，而 `example.com` 也保持原样。

**Q: 如何查看更早批次的完整 URL 列表？**  
A: 所有批次 TXT 文件保留在 `batches/archive/`。您可以手动阅读它们，但生成的主 README 只包含最新活动批次（当前为 105/136）以控制文档长度。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:39:07
