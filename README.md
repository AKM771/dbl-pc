# 推送更新怎么用(不用自己的电脑/服务器)

启动器启动 2 秒后在后台 HTTP GET 一个静态 JSON 检查版本(失败静默)。
**更新源已经放在 GitHub Pages 上,由 GitHub 服务器 24 小时提供,你的电脑关不关机都没关系。**

- 主源:  `https://akm771.github.io/dbl-pc/version_map_pc.json`
- 备用:  `https://cdn.jsdelivr.net/gh/AKM771/dbl-pc@main/docs/version_map_pc.json`
- 备用:  `https://raw.githubusercontent.com/AKM771/dbl-pc/main/docs/version_map_pc.json`
- (三个源按顺序自动回退;可用 `-Ddbl.updateUrl=...` 覆盖成单个某个地址)
- 仓库: https://github.com/AKM771/dbl-pc  (docs/ = Pages 源)
- jar 放 Release 资产: `releases/download/v<版本>/DisplayBoxLauncher-PC.jar`
  (GitHub 直连国内慢时,更新器第 2/3 次自动改走 `https://ghproxy.net/` 镜像)

## JSON 格式(数组第一条 = 最新;兼容原版 version_map.json)

```json
[
  {
    "version": "2.7.0",
    "url": "https://github.com/AKM771/dbl-pc/releases/download/v2.7.0/DisplayBoxLauncher-PC.jar",
    "sha256": "新 jar 的 sha256(填了会校验)",
    "date": "2026-12-21",
    "notes": "更新说明(会显示在弹窗里)"
  }
]
```

## 发布一个新版本(3 步,电脑只用一下,上传完就可以关)

1. **建 Release 并传 jar**:在 `AKM771/dbl-pc` 仓库 → Releases → 新建 tag `v2.7.0` → 把新的
   `DisplayBoxLauncher-PC.jar` 拖上去(资产名就叫 `DisplayBoxLauncher-PC.jar`)。
2. **改清单**:跑 `推送更新\发布更新.ps1`(见下)拿到 `version_map_pc.json`,
   把第一项的 `url` 改成新 Release 的下载地址,提交到 `AKM771/dbl-pc` 的 `docs/version_map_pc.json`
   (网页上直接编辑保存也行,或 git push)。
3. 完成。所有装了启动器的人**下次打开**就会弹「发现新版本」:
   - 一键更新(下载并重启)→ 下载 jar → 校验 sha256 → 退出后自动替换 + 重启
   - 复制下载地址 / 跳过此版本 / 以后再说

### 发布脚本

```powershell
.\推送更新\发布更新.ps1 -Jar "新jar路径" -Version "2.7.0" `
    -BaseUrl "https://github.com/AKM771/dbl-pc/releases/download/v2.7.0" -Notes "更新说明"
```
会生成改名好的 jar(按需上传成 Release 资产名 `DisplayBoxLauncher-PC.jar`)和带 sha256 的
`version_map_pc.json`。

## 本地测试推送

```powershell
cd 某目录   # 放 version_map_pc.json 和 new.jar
python -m http.server 18765 --bind 127.0.0.1
javaw -Ddbl.updateUrl=http://127.0.0.1:18765/version_map_pc.json -jar DisplayBoxLauncher-PC.jar
```

(已验证:解析、版本比较、下载、坏 sha256 拦截、退出后替换脚本生效、线上 GitHub Pages→Release 端到端 全部通过。)
