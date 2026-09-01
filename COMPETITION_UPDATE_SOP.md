# CompeteInChina 赛事数据定期更新规范（SOP）

**版本**: v1.0  
**创建日期**: 2026-09-01  
**用途**: 本项目定期更新赛事数据的标准操作流程，所有更新均按此流程执行

---

## 一、数据源（按优先级，多渠道交叉验证）

> ⚠️ 关键经验：**大量赛事首发于微信公众号**，官网反而不太好找。必须以公众号渠道为主，官网用于核实细节。

| 优先级 | 数据源 | 检索方法 | 说明 |
|:---:|------|------|------|
| 1 | **搜狗微信搜索** | `site:weixin.sogou.com` 或 `site:mp.weixin.qq.com` + 关键词 | 检索微信公众号文章的**首选渠道**，覆盖"创业大赛指南"等赛事号 |
| 2 | 通用搜索引擎 | 中文关键词：`2026 国际/海外 创新创业大赛 报名 截止`；英文关键词：`China international innovation/entrepreneurship competition 2026` | 兜底+发现新赛事 |
| 3 | 政府官网核实 | `site:gov.cn`、`site:org.cn`、各城市人社局/科技局官网 | **核实截止日期、奖金、参赛条件**等细节 |

### 关键检索词模板（中英双语）
```
# 中文
2026 国际 创新创业大赛 报名 海外人才
2026 [城市] 创新创业大赛 海外 报名 截止
2026 留学回国人员 创新创业大赛 报名
2026 [城市名] 高层次人才 创新创业大赛

# 英文
2026 China international innovation competition registration
2026 China overseas talent startup pitch competition

# 微信精准检索（搜狗）
site:weixin.sogou.com 2026 创新创业大赛 国际 报名
site:mp.weixin.qq.com [赛事主题] 2026 征集
```

### 核心公众号参考
- **创业大赛指南**（xiaochuangice）— 214+ 篇原创，分类含区域赛事/人才引进/产业赛事/科创资讯

---

## 二、更新前：检查线上当前状态

> ⚠️ 关键经验：**线上实际生效的是 Cloudflare D1 数据库**，不是 `competitions.json`。改文件只是本地/兜底生效，必须同步数据库。

```bash
# 查看线上 API 当前全部赛事与 Featured
curl -s https://api.competeinchina.com/api/competitions | python3 -c "
import sys, json
data = json.load(sys.stdin)
comps = data if isinstance(data,list) else data.get('competitions',[])
print(f'总赛事: {len(comps)}')
featured = [c for c in comps if c.get('featured')==1]
print(f'Featured ({len(featured)}):')
for c in featured:
    print(f'  ID={c[\"id\"]} [{c[\"stage\"]}] {c[\"title\"][:55]} | {c.get(\"deadline\",\"?\")}')
"
```

**前端加载优先级**（必须牢记）：
```
API (/api/competitions)  →  优先，从 D1 数据库读取
competitions.json        →  API 失败时兜底
index.html 内嵌数据       →  最后兜底
```

---

## 三、更新流程（标准步骤）

### 第 1 步：搜索并收集赛事
1. 用搜狗微信搜索 + 官网核实，收集所有**未收录**的国际赛事
2. 对每个赛事整理字段：`title, titleCN, city, deadline, prize, prizeCategory, industries, level, desc, highlights, applyUrl, englishUrl, stage, featured, sort_order`

### 第 2 步：更新 `competitions.json`（本地文件）
用 Python 脚本统一处理：
- 修正过期赛事状态 → `Closed`
- 新增赛事（统一 `prizeCategory` 字段：`huge/large/medium/small`）
- **修改前先备份**：`cp competitions.json competitions.json.bak`

### 第 3 步：Git 提交并 push（触发 Pages 部署）
```bash
cd /workspace/competeinchina
git add competitions.json
git commit -m "feat: 更新赛事 — 修正X个过期状态，新增Y个国际赛事"
git push origin main
```

### 第 4 步：⚠️ 同步 D1 数据库（线上真正生效的关键）
1. 获取 admin token：
   ```bash
   curl -s -X POST https://api.competeinchina.com/api/users/login \
     -H "Content-Type: application/json" \
     -d '{"email":"admin@competeinchina.com","password":"CompeteInChina2026!"}'
   ```
   > 返回 JSON 中的 `token` 字段即为 JWT
2. 用 Admin API 操作 D1：
   - **更新状态**：`PUT /api/admin/competitions/{id}`（body 含 `stage`）
   - **新增赛事**：`POST /api/admin/competitions`（body 含全部字段）
   - 字段映射：JSON 的 `applyUrl→apply_url`、`englishUrl→english_url`、`prizeCategory→prize_category`、`titleCN→title_cn`

### 第 5 步：调整 Featured 重点推荐
- **撤下**：已过期 / 即将过期的赛事（`featured=0`）
- **保留**：仍在报名中的大牌赛事
- **新增**：有分量的新赛事（`featured=1`）
- 通过 `PUT /api/admin/competitions/{id}` 更新 `featured` 字段

### 第 6 步：同步文件 + 再次 push
把 `competitions.json` 的 `featured` 字段改成与 D1 一致，二次 commit + push。

### 第 7 步：✅ 验证闭环（必须）
```bash
# 1. 验证 API 返回数量
curl -s https://api.competeinchina.com/api/competitions

# 2. 验证 Featured
# 3. 浏览器无痕模式打开 https://www.competeinchina.com 确认渲染
```
> ⚠️ 浏览器缓存顽固：无痕模式 或 `?v=时间戳` 参数强制刷新。

---

## 四、常见坑 & 注意事项

| 坑 | 说明 |
|------|------|
| **改文件不生效** | 赛事数据必须同步到 **D1 数据库**，仅改 `competitions.json` 线上不生效 |
| **前端旧缓存** | API 优先，D1 更新后若仍旧 → 刷新/无痕模式 |
| **字段名不一致** | D1 用 `snake_case`（`apply_url`），JSON 用 `camelCase`（`applyUrl`），注意映射 |
| **过期赛事 Featured** | 已截止赛事不应出现在重点推荐，需撤下 |
| **公众号信息需核实** | 微信文章信息可能不全，用官网/政府网站核实截止日期与奖金 |

---

## 五、更新频率建议
- **每月一次**例行更新（新增赛事 + 修正过期状态）
- **每次重大赛事季**（如3-5月报名高峰、秋季大赛）加强更新
- 关注重点：报名中的国际赛事、新增城市的旗舰赛事

---

## 六、当前线上状态（2026-09-01 基线）
- **总赛事**: 31 个
- **Featured**: 9 个（全部报名中）：ITEC、深圳国际赛、全球AI、光谷3551、石家庄海石杯、天津海河英才、重庆留学人才、青岛留学人才、创客中国
- 下一轮更新时对照此基线即可
