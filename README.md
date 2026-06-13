# macOS/iOS 开发环境

> AMD Ryzen 8845H + Ubuntu 24.04 | Docker-OSX + GitHub Actions

## 路径规划

```
~/下载/dev/macos-dev/          ← 项目根
├── docker-osx/                ← Docker-OSX 容器配置
│   └── docker-compose.yml     ← 一键启动 macOS VM
├── shared/                    ← 宿主机↔macOS 共享目录
│   └── (Xcode 项目放这里)      ← 在 macOS VM 里挂载为 /mnt/shared/
├── projects/                  ← Git 仓库根 (每个项目一个文件夹)
│   └── MyApp/                 ← 示例: 你用 Xcode 创建的项目
├── .github/workflows/         ← GitHub Actions CI/CD
│   └── ios-build.yml          ← 自动构建 iOS .ipa
└── README.md
```

## 使用流程

### 1. 启动 macOS VM
```bash
cd ~/下载/dev/macos-dev/docker-osx/
docker compose up -d
# 首次启动需等 5-10 分钟（生成序列号 + 安装）
```

### 2. 连接 macOS 桌面
```bash
# VNC (图形桌面)
vncviewer localhost:5900
# 或 macOS 自带的: 前往 → 连接服务器 → vnc://localhost:5900

# SSH
ssh user@localhost -p 50922
# 密码: alpine
```

### 3. 开发流程
```
宿主机                           macOS VM
───                            ───
~/下载/dev/macos-dev/shared/   →  /mnt/shared/
    ↓                                ↓
  git clone 项目               Xcode 打开 /mnt/shared/MyApp
  git push → GitHub            → 自动触发 Actions 构建
```

### 4. Docker 命令
```bash
docker compose pull          # 更新镜像
docker compose up -d         # 启动
docker compose down          # 关闭
docker compose logs -f macos # 看日志
```

## 环境详情
- CPU: AMD Ryzen 7 8845H (8核16线程) → macOS VM 分 6核
- 内存: macOS VM 分 12GB
- 系统盘: 80GB
- Xcode: 在 macOS VM 内从 App Store 安装
