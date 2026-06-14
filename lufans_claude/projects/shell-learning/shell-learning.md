# AI 学生需要学 Shell 吗？

## 一句话结论

**不需要精通，但至少要会"生存级 Shell"。**

你不需要成为厨师，但你得会用微波炉和电饭煲。Shell 之于 AI 学生，就是那个"电饭煲"——不必做 Shell 高手，但基本操作绕不开。

---

## AI 学生的 Shell 应用场景（按频率排序）

### 🔥 高频场景（几乎每天都用）

| 场景 | 典型命令 | 为什么必须会 |
|------|---------|------------|
| **远程服务器跑实验** | `ssh`, `scp` | 模型训练不可能在你笔记本上跑，你一定得连 GPU 服务器 |
| **Python 环境管理** | `conda activate`, `pip install` | 每个项目环境不同，不会这个寸步难行 |
| **Git 版本控制** | `git add/commit/push/pull` | 代码协作、论文复现、交作业 |
| **文件浏览/操作** | `cd`, `ls`, `mv`, `rm`, `cat` | 服务器没有图形界面，只能靠命令行 |

### ⚡ 中频场景（每周几次）

| 场景 | 你会在干嘛 |
|------|-----------|
| **查看 GPU 状态** | `nvidia-smi` — 看显卡有没有被别人占满 |
| **后台跑训练** | `nohup python train.py &` 或 `tmux`/`screen` — 关掉终端训练不中断 |
| **监控资源** | `htop`, `df -h` — 看内存/硬盘有没有炸 |
| **批量处理数据** | `find`, `xargs`, 简单 `for` 循环 — 你有几万张图片要改名/分类的时候 |
| **看训练日志** | `tail -f`, `grep` — 实时看 loss 下降、找报错信息 |

### 📉 低频但救命

| 场景 | 例子 |
|------|------|
| **写个自动化脚本** | 每天自动备份实验 checkpoint 到云盘 |
| **Docker 部署** | 把模型打包成 Docker 镜像给导师/demo 用 |
| **调试环境** | `which python`、`echo $PATH` — 排查"明明装了为啥跑不了" |

---

## 针对 CV + 三维重建方向的典型一天

```bash
ssh student@lab-gpu-01          # 连上实验室服务器
conda activate nerf             # 切到 NeRF 环境
nvidia-smi                      # 看看 GPU 空不空
tmux new -s training            # 开个不会断的终端窗口
python train_nerf.py --epoch 100 | tee log.txt   # 跑训练 + 记日志
tail -f log.txt | grep "loss"   # 实时盯着 loss 下降
scp checkpoint.pth me@my-pc:~/  # 把模型下载回自己电脑
```

> 现在在 Grasshopper 里拖电池，以后在 Shell 里敲命令——本质都是"操控工具"，思维模式其实很像。

---

## 建议学习路线（约 2 周）

| 天数 | 内容 |
|------|------|
| 第 1 天 | `cd`, `ls`, `pwd`, `mkdir`, `rm`, `cp`, `mv`, `cat`, `less` |
| 第 2-3 天 | `ssh` 远程连接、`scp` 传文件、`conda` 环境管理 |
| 第 4-5 天 | `git` 基本工作流（clone → add → commit → push） |
| 第 6-7 天 | `tmux`、`nohup`（后台跑任务不中断） |
| 第 8-10 天 | `grep`、`tail`、`管道 \|`、简单 `for` 循环 |
| 之后 | 用到什么学什么，不要提前啃 |

### 推荐资源

- **MIT Missing Semester** — 免费的 Shell 生存技能课，6 节课覆盖上面全部
- 不需要买书，轻装上阵

---

## 核心心态

> Shell 就像数学——你不需要当数学家，但不能不会算数。

对跨考选手来说，早点熟悉服务器操作，绝对是竞争优势。💪

---

## 📖 命令速查

> 学一个记一个，慢慢攒。

### `ls` — list（列出目录内容）

全称：**l**i**s**t segments

```bash
ls                  # 列出当前目录有哪些文件和文件夹
ls /opt/anaconda3   # 列出指定路径的内容
ls -l               # 详细信息：权限、大小、修改日期
ls -a               # 包括隐藏文件（.开头的那种）
ls -la              # 上面两者的合体，最常用
```

| 常用选项 | 含义 |
|----------|------|
| `-l` | long format，显示权限/大小/时间 |
| `-a` | all，显示隐藏文件 |
| `-h` | human-readable，文件大小用 K/M/G 显示 |
| `-t` | 按修改时间排序，最新的在最上面 |
| `-r` | reverse，倒序排列 |

### `pwd` — print working directory（打印当前目录）

全称：**p**rint **w**orking **d**irectory

```bash
pwd                 # 显示你现在在哪个目录里
# 👆 例：/Users/fan/projects/shell-learning
```

> 最单纯的命令之一——迷路的时候敲一下，立刻知道自己在哪 📍。不需要任何参数。

### `bash` — Bourne Again SHell

- **Bourne**：致敬 Unix 原始 Shell 作者 Stephen Bourne（他的 Shell 叫 `sh`）
- **Again**："再来一次"，暗示它是 `sh` 的升级重生版
- **Shell**：操作系统外面的那层"壳"，接收你的命令传递给内核

| 名称 | 全称 | 关系 |
|------|------|------|
| `sh` | Bourne Shell | 祖师爷 |
| `bash` | Bourne Again SHell | sh 的增强版 |
| `zsh` | Z Shell | bash 的再增强版（macOS 默认） |

### `sudo` — SuperUser DO（以管理员身份执行）

```bash
sudo chmod +x /opt/anaconda3/bin/*   # 用管理员权限改权限
sudo apt install python               # 用管理员权限装软件
```

> 相当于 Windows 的"以管理员身份运行"。第一次输入 `sudo` 需要输密码。

### `join` — 合并文件（按共同字段）

```bash
# 文件 A：学号 + 姓名        文件 B：学号 + 成绩
join file_A.txt file_B.txt
# 👆 按第一列合并 → "学号 姓名 成绩"
```

> 类似数据库里的 JOIN，把两个文件按相同的 key 合并成一行。
