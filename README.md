# GYX-Assets

知识库图片资源仓库（Public）。只存放**最终进入知识库**的文档图片与文档级元数据，文档正文由知识库（WeKnora）保存。

## 分类（顶层仅三类）

| 目录 | 中文分类 |
|---|---|
| `wechat/` | 微信聊天记录 |
| `feishu/` | 飞书 |
| `email/` | 邮箱 |

不新增其他顶层分类；中文名只用于展示，不进入路径。

## 路径与命名

```
<source>/<YYYY-MM>/<docId>/<md5>.<ext>
```

- `source`：`wechat` / `feishu` / `email`，写入后不变。
- `YYYY-MM`：年月层。
- `docId`：日更文档 `YYYY-MM-DD`；同日多篇 `YYYY-MM-DD-<slug>`（小写 ASCII，一经建立不改名）。
- 图片文件名：完整 32 位小写 md5 + 按文件头判定的扩展名（如 `66e526ee81b6689875cf37768e2f5e66.png`），不用原始文件名。

外链模板（域名走配置 `ASSET_BASE_URL`，manifest 只存相对 path）：

```
https://cdn.jsdelivr.net/gh/G1234-cod/GYX-Assets@main/<source>/<YYYY-MM>/<docId>/<md5>.<ext>
```

## 发布条件与元数据

- 文档必须先经人工审阅/审批并最终进入知识库；仅“批准入库”且 `visibility=public` 的文档图片，在入库环节通过 **PicGo** 上传进入本仓库。
- 未审批、未入库、不入库文档的图片一律不上传，留在本地；本仓库不设 draft/preview 目录。
- 上传前把 PicGo 的存储路径（path）设为 `<source>/<YYYY-MM>/<docId>/`。
- 含手机号、住址、账号等隐私的截图不进本公开仓库，走私有鉴权图床或仅本地保留。
- 每个文档文件夹可放 `_manifest.json`，记录 `docId/domain/status(ingested|archived)/visibility/kb/review.approvedAt/images[].md5/path`。

## 维护规则

1. 仓库保持 Public，否则 jsDelivr 不可用。
2. 发布后路径是契约：不改名、不移动、不覆盖、不删除；内容更正上传新 md5 文件并更新引用。
3. 单文件不超过 20 MB（jsDelivr 对 GitHub 的限制），建议截图压缩到 2 MB 内。
4. 归档只改 `_manifest.json` 的 `status=archived`，文件保留。
5. 无图片的文档不建空目录。

详细方案见本地项目 `docs/图片存储与命名分类方案.md`。
