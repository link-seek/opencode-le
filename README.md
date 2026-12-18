# opencode-le

`le` 的独立 OpenCode 实例部署清单（catalog 模式，与 `link-seek/cognee` / `link-seek/erpnext` 同构）。

## 拓扑

```
本仓 push deploy/** → .github/workflows/publish.yml → OCI: swr.../link-seek/opencode-le-manifests:latest
                                                   → k8s-platform/clusters/prod/catalog/opencode-le.yaml（只写 URL + path ./）
                                                   → Flux OCIRepository + Kustomization → 滚动
入口：le.linkseek.net.cn → A 120.77.76.20（Traefik / talos-ali-sz）→ IngressRoute → Service opencode:4097
诊断/备用：le.xieyucheng.top（同服务，默认通配符证书），用于客户端对 linkseek.net.cn 域名策略异常时绕行。
```

## 隔离边界

- **namespace**：`opencode-le`（独立 ns / 独立 PVC `opencode-work`、`opencode-data`，各 5Gi Longhorn RWX）。
- **记忆**：共享 `cognee-trial` 服务，但 `le` 有独立 Cognee 账号与独立数据集 `u_le`；
  env 走 `COGNEE_USERS`（单用户实例直连模式），不会读其它实例的 `u_*`。
- **模型**：`LITELLM_*` 走 `gateway/opencode-go-policy:14002`；`COROUTER_*`（OpenDesign Go）走
  `gateway/opendesign-go-policy:14003`，key 来自 `opencode-le-env` 的 `COROUTER_API_KEY`。
- **浏览器**：复用 `gateway/browserless`（`BROWSER_CDP_URL` / `OPEN_DESIGN_BROWSER_URL`），本实例不起 sidecar。
- **集群权限**：`automountServiceAccountToken: false`，不建 RBAC；需要 kubectl 时另按 xie 的模式加只读绑定。

## Secret（不进本仓）

运行时 Secret `opencode-le/opencode-le-env`，由 `talos-prod` 的 `seed-k8s-secret` 从 GitHub
Secrets 播种（bootstrap 阶段）；后续可迁入 Infisical（`infisical-migrate-app` → `InfisicalStaticSecret`）。

| key | 来源 |
|---|---|
| `COROUTER_API_KEY` | org secret `OPENDESIGN_KEY` |
| `LITELLM_API_KEY` | org secret `OPENCODE_API_KEY` |
| `OPENCODE_SERVER_PASSWORD` | org secret `PROD_OPENCODE_SERVER_PASSWORD` |
| `GH_TOKEN` | org secret `PROD_GH_TOKEN` |
| `COGNEE_USERS` | `le` 专用 Cognee 账号 JSON（talos-prod repo secret `LE_COGNEE_USERS`） |

### bootstrap 命令（值不进日志）

```bash
# env_template 只含占位符，不含值
gh workflow run seed-k8s-secret.yml -R link-seek/talos-prod \
  -f namespace=opencode-le -f secret_name=opencode-le-env \
  -f create_swr_pull=true -f dry_run=false \
  -f env_template='COROUTER_API_KEY=__OPENDESIGN_KEY__
LITELLM_API_KEY=__OPENCODE_API_KEY__
OPENCODE_SERVER_PASSWORD=__PROD_OPENCODE_SERVER_PASSWORD__
GH_TOKEN=__PROD_GH_TOKEN__
COGNEE_USERS=__LE_COGNEE_USERS__'
```

`COGNEE_USERS` 是 `{"le":{"email":"le@link-seek.dev","password":"..."}}`，账号在 Cognee
`/api/v1/auth/register` 注册、数据集 `u_le` 独立；插件走单用户直连模式（不共享 broker token）。


## 发布 / 升级

- 镜像以 digest pin：升级 = 改 `deploy/deployment.yaml` 的 digest 发 PR（同 docke-images 的 bake digest）。
- 清单变更：PR → CI（render check + publish）→ 合并 main → Flux 拉取滚动。
- 回滚 = revert 提交；`replicas: 0` 可停机保数据。

## 首次上线顺序

1. `talos-prod` 的 `seed-k8s-secret` 建 ns / `opencode-le-env` / `swr-pull`（org secrets 注入）。
2. 本仓 publish 出制品。
3. `k8s-platform` catalog 加 `opencode-le.yaml` → Flux 拉起。
4. Cloudflare 加 `le.linkseek.net.cn` A 记录；cert-manager 签 `le-linkseek-tls`。
