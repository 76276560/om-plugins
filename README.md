# OpenManager 插件国内镜像

官方插件包（`https://github.com/uamo11/OpenManager-Plugins`）的数据侧重打包版本：包内 manifest 里的境外地址
（raw.githubusercontent / github.com / cdimage.ubuntu.com / registry.npmjs.org / opencode.ai 等）已替换为国内可访问地址，
官方 App 代码不做任何改动。

## 索引地址（App「插件 → 添加仓库」填这个）

```
https://fastly.jsdelivr.net/gh/76276560/om-plugins@main/registry.json
```

备用（内容相同，节点不同）：

```
https://gcore.jsdelivr.net/gh/76276560/om-plugins@main/registry.json
https://testingcf.jsdelivr.net/gh/76276560/om-plugins@main/registry.json
https://jsd.onmicrosoft.cn/gh/76276560/om-plugins@main/registry.json
```

## 目录

- `registry.json` — 自建索引（20 款插件：3 个 items + 17 个 tools）
- `dist/` — 20 个重打包 `.omplugin`
- `mirror/` — 运行期需要的镜像文件（lua/voices/netvex 的 release json、opencode 安装脚本与本版元数据）

## 换地址规则

- `raw.githubusercontent.com` → jsDelivr（截图等静态资源）
- `cdimage.ubuntu.com/ubuntu-base/` → `https://mirrors.tuna.tsinghua.edu.cn/ubuntu-cdimage/ubuntu-base/`
- `registry.npmjs.org` → `https://registry.npmmirror.com`
- `github.com/...releases` → 走本仓 `dist/` 或 jsDelivr
- `opencode.ai/install` → 本仓 `mirror/opencode-install.sh`
- `claude.ai/install.sh` → `npm i -g @anthropic-ai/claude-code --registry=https://registry.npmmirror.com`

## 注意

jsDelivr 对分支地址有缓存（默认 12 小时），更新 `registry.json` 后短时间内可能仍返回旧内容；
需要立即生效时把地址里的 `@main` 换成对应 commit 的 SHA。

所有包由上游官方包重打包生成，仅改 manifest 内的下载地址，插件逻辑与官方一致。
