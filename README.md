# Aetheria's Tale

> 一个基于 Tuanjie Engine 的第一人称 Web3 冒险游戏 Demo — 探索村庄、购买道具，链上水晶代币自动扣款结算。

![Main Menu](screenshots/mainmenu_final.png)

---

## 🎮 游戏简介

在宁静的 Suntail Village 中自由探索，与场景交互、在商店购买道具。游戏内嵌链上钱包系统——玩家通过 MetaMask 登录并一次性授权后，购买由后端运营密钥自动代扣水晶代币（ERC-20），无需每笔交易都签名。

### 核心玩法循环

1. **钱包登录** — 主菜单点击"钱包登录"，浏览器打开钱包页连接 MetaMask
2. **一次性授权** — 登录后自动发起 `approve`（唯一一次 MetaMask 弹窗）
3. **探索村庄** — 第一人称视角探索，按 `E` 与门/物品/商店交互
4. **购买道具** — 商店中用金币或链上水晶购买，水晶物品由运营密钥代扣（无弹窗）
5. **查看库存** — 按 `B` 打开背包

![Gameplay - Village](screenshots/game_view_1080p.png)

![Shop UI](screenshots/GameView_2026-08-08_14-48-26.png)

---

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 游戏引擎 | Tuanjie Engine 1.10.0 (Unity 2022.3) |
| 渲染管线 | Built-in RP |
| 目标分辨率 | 1920×1080 |
| UI 框架 | uGUI + TextMeshPro |
| 链上交互 | Node.js + Express + ethers v6 + WebSocket |
| 区块链 | Monad 测试网 (Chain ID 10143) |
| 代币 | 水晶 Crystal (ERC-20, 18 decimals) |
| 钱包 | MetaMask（浏览器钱包页签名） |

---

## 📁 项目结构

```
Aetheria's Tale/
├── Assets/
│   ├── Scripts/                  # 游戏逻辑
│   │   ├── MainMenuController.cs    # 主菜单 + 钱包登录/授权/断开
│   │   ├── GameUIController.cs      # 游戏内 UI + 商店/背包面板
│   │   ├── ShopManager.cs          # 商店系统（金币 + 水晶购买）
│   │   ├── ShopTrigger.cs          # 商店触发区
│   │   └── Web3/
│   │       └── WalletClient.cs     # 钱包桥接 REST 客户端（UnityWebRequest + MiniJson）
│   ├── Suntail Village/          # 场景资产（村庄模型、角色控制器）
│   ├── Scenes/
│   │   ├── MainMenu.unity        # 主菜单场景
│   │   └── wolrd.unity           # 游戏场景
│   └── ui/ sound/ actor/         # UI 资产、音效、角色
├── wallet-bridge/                # 链上钱包网关子系统（独立 Node.js 服务）
│   ├── src/
│   │   ├── index.js              # Express + WebSocket 入口 (:9081)
│   │   ├── api.js                # REST API 路由
│   │   ├── chain.js              # ethers v6 链上交互（代币/代扣合约）
│   │   ├── bridge.js             # WebSocket 桥接（转发 MetaMask 签名请求）
│   │   └── config.js / store.js  # 配置 + 交易记录存储
│   ├── config/items.json         # ★ 商品唯一来源（id / name / price）
│   ├── public/                   # 钱包页（静态 HTML/CSS/JS）
│   ├── scripts/
│   │   ├── gen_operator_key.js   # 生成运营密钥
│   │   └── demo_bridge.js        # 模拟钱包页（无浏览器联调用）
│   └── .env.example              # 配置模板
└── README.md
```

---

## 🔗 钱包桥接架构

```
游戏 (Unity)                后端 (:9081)              钱包页 (浏览器)
     │                          │                         │
     │ GET /api/status          │                         │
     │─────────────────────────>│                         │
     │ POST /api/login          │                         │
     │─────────────────────────>│  (检查 WebSocket 连接)   │
     │ POST /api/authorize       │                         │
     │─────────────────────────>│  WS: sign_tx(approve)   │
     │                          │────────────────────────>│
     │                          │  ← txHash (MetaMask 签名) │
     │ POST /api/purchase        │                         │
     │─────────────────────────>│  运营密钥代扣 buy()      │
     │  ← {status: confirmed}   │  (无需玩家签名)          │
     │                          │                         │
```

**关键原则：**
- 玩家私钥永远只在 MetaMask，后端不持有玩家私钥
- 后端持有一把运营业务密钥（`OPERATOR_PRIVATE_KEY`），仅用于代扣已授权玩家的购买交易
- 登录后一次性 `approve`，之后购买由运营密钥直接 `SpendController.buy()` 代扣

### REST API 一览

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/status` | 服务/钱包/代扣合约状态 |
| POST | `/api/login` | 登录（返回玩家地址） |
| GET | `/api/allowance` | 查询授权额度 + 每日限额 |
| POST | `/api/authorize` | 一次性授权（唯一 MetaMask 弹窗） |
| GET | `/api/items` | 商品列表 |
| POST | `/api/purchase` | 购买（运营密钥代扣，无弹窗） |
| GET | `/api/balance` | 查询水晶 + MON 余额 |
| GET | `/api/transactions` | 交易记录 |

> 完整 API 文档见 [`wallet-bridge/AGENTS.md`](wallet-bridge/AGENTS.md)

---

## 🚀 快速开始

### 前置要求

- [Tuanjie Editor 1.10.0](https://unity.cn/tuanjie/releases)
- [Node.js](https://nodejs.org/) 18+
- [MetaMask](https://metamask.io/) 浏览器扩展

### 1. 启动钱包桥接后端

```bash
cd wallet-bridge
npm install
cp .env.example .env
# 编辑 .env，填入合约地址和运营密钥（见 wallet-bridge/AGENTS.md）
npm start
```

服务启动后访问 http://localhost:9081/ 即可看到钱包页。

### 2. 用 Tuanjie Editor 打开游戏

```bash
# 用 Tuanjie Hub 打开项目，选择 Tuanjie 1.10.0
# 打开 Assets/Scenes/MainMenu.unity 播放
```

### 3. 游戏内操作

1. 点击 **钱包登录** → 浏览器自动打开钱包页 → MetaMask 连接
2. 自动弹出授权窗口 → MetaMask 确认 `approve`（仅需一次）
3. 点击 **新游戏** → 进入村庄
4. 走到商店 → 按 `E` 打开商店 → 选择物品购买
5. 按 `B` 打开背包查看已购物品
6. 按 `Esc` 返回主菜单（自动断开钱包连接）

### 无浏览器联调（可选）

```bash
# 终端 1：启动后端
npm start

# 终端 2：模拟钱包页（自动确认签名请求）
npm run demo
```

---

## 🎨 游戏内商店

| 物品 | 货币 | 价格 |
|------|------|------|
| Apple | 金币 | 50 |
| Potion | 金币 | 70 |
| Sword | 水晶 (链上) | 30 |
| Ring | 水晶 (链上) | 50 |

> 金币为本地货币，水晶为链上 ERC-20 代币。商品价格以 `wallet-bridge/config/items.json` 为唯一来源。

---

## 📸 截图

### 主菜单

![Main Menu](screenshots/mainmenu_final.png)

### 村庄探索

![Village](screenshots/game_view_1080p.png)

### 商店界面

![Shop](screenshots/GameView_2026-08-08_14-48-26.png)

### 游戏内 HUD

![HUD](screenshots/game_view_full.png)

---

## 📄 License

本项目仅用于学习和演示目的。`Assets/Suntail Village/` 为第三方资产，请勿用于商业用途。
