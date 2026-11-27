# AI审美skill · aesthetic

给 AI 装上审美外挂：一个帮 AI 为海报、网页与界面交互建立**有区别的设计方向**，并把作品真正做完的 Skill。

它把“高级、好看、科技感”这类模糊要求，落实到构图、字形、素材、材质和操作反馈上；优先交付可查看、可操作的完成作品，说明只解释关键取舍。

## 能做什么

- **海报、封面、宣传图**：大透视、分层跃出、原生三维三种 3D 路线，多比例分别排版
- **官网、作品集、产品页、数据界面**：可打开的页面与关键状态，内容与素材对应
- **交互与动效**：拖动、翻转、层叠、遮罩文字、滚动叙事、3D 反馈
- **定向精修**：针对“像模板”“不够高级”“不够惊艳”等反馈，保留已选部分、做出看得见的差异
- **12 种风格方向**：东方编辑、瑞士秩序、复古拼贴、时尚编辑、未来字形、明亮工业、大透视商业、空间艺术、街头与新粗野、亲和实体、工作工具、数据编排

## 目录

```
aesthetic-upgrade/
├── SKILL.md                 # Skill 主体
├── agents/openai.yaml       # Codex 界面配置
├── references/              # 按任务按需读取的参考
│   ├── directions.md        # 风格与构图
│   ├── posters.md           # 海报与 3D 跃出
│   ├── web.md               # 网页设计
│   ├── motion.md            # 交互与运动
│   ├── effects.md           # 网页特效与动效索引
│   ├── refinement.md        # 定向精修
│   └── sources.md           # 来源与边界
└── assets/
    ├── motion-lab/          # 离线动效实验室（拖动、对比、翻转、视差、滚动）
    └── three-stage.js       # 可选的 Three.js 接入（需项目已安装 Three.js）
使用说明.md                   # 简短使用说明
包清单.json                   # 资源清单与 SHA256 校验值
```

## 安装

**Codex**：把整个 `aesthetic-upgrade` 文件夹放进用户目录的 `.codex/skills/`（不要只复制 `SKILL.md`），新聊天输入 `$aesthetic-upgrade` 使用。

**Claude Code**：把整个 `aesthetic-upgrade` 文件夹放进 `~/.claude/skills/`。

其他支持 `SKILL.md` 格式的 Agent，同样以整个文件夹为单位安装。

## 使用示例

> 用 $aesthetic-upgrade 做一张新品海报，主体有冲出画面的 3D 大透视感，包装文字清楚，先给我看图

> 用 $aesthetic-upgrade 做一个有特色的设计师作品集，重点展示作品；点击进入详情，滚动有层次

> 给我三版明显不同的方向，构图、字体和材质都拉开区别

> 选第二版，保留文案和配色，只改主视觉与交互，让前后变化看得出来

可以直接指定“只讨论”“先看样张”“做可运行网页”“只改这一处”，它会按当前范围执行。

动效参考：直接用浏览器打开 `aesthetic-upgrade/assets/motion-lab/index.html`，离线体验拖动、对比、翻转和滚动切换。

## 说明

- 本包提供设计方法与轻量动效代码；实际生图、3D 和网页制作使用你当前可用的工具。不附视频配音、人物身份、字体包或外部图库。
- 不包含个人信息、私人照片、声音、本机路径或密钥。
- 借鉴来源与边界见 [`references/sources.md`](aesthetic-upgrade/references/sources.md)。包内代码为独立编写，未复制上游项目的代码、媒体或示例品牌。

## 授权

本项目采用双授权，按内容类型区分：

| 内容 | 授权 | 条款 |
| --- | --- | --- |
| 文档与设计方法：`SKILL.md`、`references/`、`agents/openai.yaml`、`使用说明.md`、`包清单.json`、`README.md` | [知识共享 署名 4.0 国际（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) | [LICENSE](LICENSE) |
| 代码：`aesthetic-upgrade/assets/` 下的 `three-stage.js` 与 `motion-lab/`（`index.html`、`motion-kit.js`、`motion-kit.css`） | [MIT](https://opensource.org/license/mit) | [LICENSE-CODE](LICENSE-CODE) |

两者都允许自由复制、分享、修改和商用。

- 使用或改编**文档与方法**时，请注明出处：

  > 审美外挂（aesthetic-upgrade），作者 [dengouxiong-source](https://github.com/dengouxiong-source)，CC BY 4.0

- 使用**代码**时，请在副本中保留 [LICENSE-CODE](LICENSE-CODE) 中的版权声明与许可声明。
