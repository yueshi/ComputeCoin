# ComputeCoin

去中心化算力交易平台经济系统 —— 基于 Solidity 智能合约、React Web3 前端和 Express 后端 API。

核心经济循环：用户支付 $CC 购买算力 → 平台燃烧 1.5% $CC 并奖励提供商 → 激励更多提供商加入。

## 技术栈

| 模块 | 技术 |
|------|------|
| 智能合约 | Solidity 0.8.20, Hardhat, OpenZeppelin, hardhat-deploy |
| 前端 | React 18, TypeScript, Vite, Wagmi, Viem, Tailwind CSS, react-i18next |
| 后端 | Express.js, TypeScript, better-sqlite3, JWT |
| 区块链浏览器 | 独立子应用 (`blockchain-explorer/`) |

## 目录结构

```
contracts/            智能合约源码
deploy/               部署脚本 (020_enhanced_system.js)
test/                 Hardhat 合约测试
scripts/              部署/健康检查/ABI生成等工具脚本
frontend/             React 前端应用
backend/              Express 后端 API
blockchain-explorer/  区块浏览器
contract_abis/        合约 ABI
docs/                 补充技术文档
design/               设计与计划文档
```

## 核心合约

- **CCToken.sol** — ERC-20 代币，总量 10 亿，支持销毁
- **MockUSDC.sol** — 稳定币 CCUSD（用于算力交易结算）
- **CustomerNFT.sol** — 用户 NFT，提供 5%–15% 算力折扣
- **ProviderNFT.sol** — 提供商 NFT，提供 105%–115% 奖励加成
- **StakingPool.sol** — 质押池，支持 ETH / CC 质押，8% 基础 APR
- **ComputeMarket.sol** — 算力市场，CC + CCUSD 混合支付，1.5% 燃烧、2.5% 平台费
- **ProviderIncentive.sol** — 提供商激励分发（约 110 万 CC/天）
- **CCUSDReservePool.sol** / **CCUSDTokenVault.sol** / **EthToCCUSDConverter.sol** / **RiskManagement.sol** — 储备、金库、兑换与风控
- **ComputeMarketLite.sol** — 轻量级算力市场

## 快速开始

### 1. 启动本地链并部署合约

```bash
npm install
npm run compile
npm run node                    # 终端 1：启动本地 Hardhat 节点 (localhost:8545)

npm run deploy:complete         # 终端 2：部署完整系统
npm run generate:frontend       # 生成前端部署配置
```

或一键：

```bash
npm run quick:deploy            # compile + deploy:complete + generate:frontend
```

### 2. 启动前端

```bash
cd frontend
npm install
npm run dev                     # http://localhost:8088
```

### 3. 启动后端

```bash
cd backend
npm install
npm run dev                     # http://localhost:3001
```

前端需要配置 `VITE_API_URL=http://localhost:3001/api`（见 `frontend/.env`）。

### 使用 Makefile

```bash
make quick-start                # 一键完整启动
make dev                        # 开发模式
make stop-dev                   # 停止开发模式
make health                     # 系统健康检查
make test-all                   # 运行全部测试
make help                       # 查看所有命令
```

## 常用命令

### 合约

```bash
npm test                                      # 运行合约测试
npm run coverage                              # 测试覆盖率
npm run deploy:localhost                      # 部署到本地网络
npm run deployments                           # 查看部署状态
npx hardhat test test/CCToken.test.js         # 单个测试文件
```

### 前端

```bash
cd frontend
npm run build                   # 构建生产版本
npm run type-check              # 类型检查
npm run test                    # Vitest 测试
```

### 工具脚本

```bash
node scripts/health-check.js              # 系统健康检查
node scripts/deployment-verification.js   # 部署验证
node scripts/check-contract-state.js      # 检查合约状态
node scripts/fund-test-account.js         # 为测试账户充值
```

## 前端页面

主页 · 算力市场 · 质押 · NFT 管理 · 订单管理 · 兑换中心 · 个人中心 · 钱包连接（支持中英文国际化）

## 文档

- [CLAUDE.md](./CLAUDE.md) — 项目架构与开发指南
- [ARCHITECTURE_STATUS.md](./ARCHITECTURE_STATUS.md) — 架构现状
- [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) — 部署指南
- [LOCAL_TESTING_GUIDE.md](./LOCAL_TESTING_GUIDE.md) — 本地测试指南
- [docs/](./docs/) — 索引器、密钥管理、RPC 服务等技术分析

## 许可

ISC
