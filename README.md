# 天钺 SOLARIS · 东南大学成贤学院 RoboMaster 战队主页

战队官方主页，纯静态单文件站点，通过 GitHub Pages 发布。

**在线访问**：<https://seu-cx-rm-solaris.github.io/solaris-rm/>

| 项目 | 值 |
| --- | --- |
| 战队 | 东南大学成贤学院 · 天钺（Solaris）RoboMaster 战队 |
| 中文名 | 天钺 |
| 英文名 | Solaris（源自古拉丁语"太阳"） |
| 口号 | 秣陵行胜，共赴千山 |
| 27 赛季目标 | RMUL 高校联盟赛 · 步兵 1v1 |

## 这个仓库是什么

面向**招新**的战队主页：介绍天钺是谁、27 赛季在做什么、四个技术方向各自招什么人、
新人怎么上手，以及我们已经开源了哪些东西。

页面里的数字和进展状态都来自战队代码仓库的实测统计，不是宣传口径。
没做完的事（整机闭环、标定、实弹）直接写在页面上，不放别人的赛场照片冒充战绩。

## 页面构成

```
index.html          唯一页面，内联 CSS 与 JS，无构建步骤
├── hero            战队名 / 口号 / 首战目标
├── #about          关于天钺 + 实测数据（1 台在研 / 4 仓库 / 17.6k 行自研 / 32 篇拆解）
├── #work           我们在做什么 —— 整机链路图（SVG）+ 进展状态表
├── #roles          招新方向 —— 电控嵌入式 / 视觉算法 / 机械 / 运营宣发
├── #tech           技术实况 —— 代码构成图（SVG）+ 工程约定 + 仓库入口
├── #path           新人上手路径（5 步）
├── #faq            常见问题
├── #oss            开源项目与技术博客
└── #join           招新群二维码
images/             站点图片资源
```

两张技术图为内联 SVG，不依赖外部图床或图表库；`prefers-reduced-motion` 下动画自动关闭。

## 关联仓库

战队代码托管在 GitHub 组织 [SEU-CX-RM-Solaris](https://github.com/SEU-CX-RM-Solaris)，
并在 atomgit [seu-cx-solaris](https://atomgit.com/seu-cx-solaris) 保留同步副本。

| 仓库 | 内容 |
| --- | --- |
| [solaris-stm32](https://atomgit.com/seu-cx-solaris/solaris-stm32) | 电控固件：19 号云台与发射机构、20 号麦轮底盘，含上位机脚本与离线回归 |
| [solaris_vision_26](https://atomgit.com/seu-cx-solaris/solaris_vision_26) | 27 赛季自瞄主线：双进程共享内存、OpenVINO 推理、EKF 跟踪、PnP 解算 |
| [simple_aim](https://atomgit.com/seu-cx-solaris/simple_aim) | 仅依赖 OpenCV 的教学最小实现（C++） |
| [simple-aim-py](https://atomgit.com/seu-cx-solaris/simple-aim-py) | 同一套逻辑的 Python 版本 |
| [rm-open-source-leaderboard](https://github.com/SEU-CX-RM-Solaris/rm-open-source-leaderboard) | RM 开源资源目录 |
| [solaris-blog-rm-seu-cxxy](https://github.com/SEU-CX-RM-Solaris/solaris-blog-rm-seu-cxxy) | 天钺技术博客 |

## 本地开发

```bash
git clone https://github.com/SEU-CX-RM-Solaris/solaris-rm.git
cd solaris-rm
# 直接用浏览器打开 index.html，或起任意静态服务器
python -m http.server 8000
```

改完在浏览器里确认桌面端与移动端（390px）都正常再提交。

## 发布

推送到 `main` 分支后 GitHub Pages 自动构建，无需额外部署步骤。

## License

内容以介绍与招新为目的。图片版权归原作者所有；代码采用 MIT License。

---

秣陵行胜，共赴千山 · Built with passion in Nanjing
