# Aetheria's Tale

> 第一人称 Web3 冒险游戏 Demo — 探索村庄、购买道具，链上水晶代币自动扣款结算。

![Main Menu](screenshots/mainmenu_final.png)

---

## 🎮 游戏简介

在宁静的 Suntail Village 中自由探索，与场景交互、在商店购买道具。游戏内嵌链上钱包系统——玩家通过 MetaMask 登录一次 。

### 核心玩法循环

3. **探索村庄** — 第一人称视角探索，按 `E` 与门/物品/商店交互
4. **购买道具** — 商店中用金币或链上水晶购买，水晶物品由运营密钥代扣（无弹窗）
5. **查看库存** — 按 `B` 打开背包
---

## 🛠️ 技术栈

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
│   │   ├──
│   │   └── demo_bridge.js        # 模拟钱包页（无浏览器联调用）
│   └── .env.example              # 配置模板
└── README.md
```

## 🚀 快速开始
游戏内操作

1. 点击 **钱包登录** → 浏览器自动打开钱包页 → MetaMask 连接
2. 自动弹出授权窗口 → MetaMask 确认 `approve`（仅需一次）
3. 点击 **新游戏** → 进入村庄
5. 按 `B` 打开背包查看已购物品
6. 按 `Esc` 返回主菜单


## 🎨 游戏内商店

| 物品 | 货币 | 价格 |
|------|------|------|

> 金币为本地货币，水晶为链上 ERC-20 代币。

---

## 📸 截图

### 主菜单

![Main Menu](screenshots/mainmenu_final.png)

### 村庄探索

![Village](screenshots/game_view_1080p.png)

---

## 📄 License

本项目仅用于学习和演示目的。请勿用于商业用途。
