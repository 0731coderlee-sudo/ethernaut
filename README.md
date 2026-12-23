# Ethernaut 靶场笔记

手工整理的 [OpenZeppelin Ethernaut](https://ethernaut.openzeppelin.com/) 解题与学习笔记。仓库里放了关卡合约、攻击合约、writeup，以及在 Sepolia 上用 Foundry / `cast` / viem 操作的记录。

## 目录

- `src/`：关卡源码与攻击合约（`01`–`32`），另有 `helpers/`
- `writeups/`：各关 writeup（`01`–`31`）
- `script/`：部分关卡的 Node（viem）脚本，以及 Motorbike、DoubleEntryPoint 的 Foundry 脚本
- `notes.txt`：后半段关卡的命令与考察点笔记
- `foundry.toml`、`remappings.txt`、`lib/`：Foundry 工程配置与依赖（forge-std、OpenZeppelin 3.4.0 / 4.9.0）

## 关卡索引

| 关卡 | 源码 | Writeup |
| --- | --- | --- |
| 01 Hello Ethernaut | [`src/01-HelloEthernaut`](src/01-HelloEthernaut) | [`writeups/01-HelloEthernaut.md`](writeups/01-HelloEthernaut.md) |
| 02 Fallback | [`src/02-Fallback`](src/02-Fallback) | [`writeups/02-Fallback.md`](writeups/02-Fallback.md) |
| 03 Fallout | [`src/03-Fallout`](src/03-Fallout) | [`writeups/03-Fallout.md`](writeups/03-Fallout.md) |
| 04 CoinFlip | [`src/04-CoinFlip`](src/04-CoinFlip) | [`writeups/04-CoinFlip.md`](writeups/04-CoinFlip.md) |
| 05 Telephone | [`src/05-Telephone`](src/05-Telephone) | [`writeups/05-Telephone.md`](writeups/05-Telephone.md) |
| 06 Token | [`src/06-Token`](src/06-Token) | [`writeups/06-Token.md`](writeups/06-Token.md) |
| 07 Delegation | [`src/07-Delegation`](src/07-Delegation) | [`writeups/07-Delegation.md`](writeups/07-Delegation.md) |
| 08 Force | [`src/08-Force`](src/08-Force) | [`writeups/08-Force.md`](writeups/08-Force.md) |
| 09 Vault | [`src/09-Vault`](src/09-Vault) | [`writeups/09-Vault.md`](writeups/09-Vault.md) |
| 10 King | [`src/10-King`](src/10-King) | [`writeups/10-King.md`](writeups/10-King.md) |
| 11 Reentrance | [`src/11-Reentrance`](src/11-Reentrance) | [`writeups/11-Reentrance.md`](writeups/11-Reentrance.md) |
| 12 Elevator | [`src/12-Elevator`](src/12-Elevator) | [`writeups/12-Elevator.md`](writeups/12-Elevator.md) |
| 13 Privacy | [`src/13-Privacy`](src/13-Privacy) | [`writeups/13-Privacy.md`](writeups/13-Privacy.md) |
| 14 GatekeeperOne | [`src/14-GatekeeperOne`](src/14-GatekeeperOne) | [`writeups/14-GatekeeperOne.md`](writeups/14-GatekeeperOne.md) |
| 15 GatekeeperTwo | [`src/15-GatekeeperTwo`](src/15-GatekeeperTwo) | [`writeups/15-GatekeeperTwo.md`](writeups/15-GatekeeperTwo.md) |
| 16 NaughtCoin | [`src/16-NaughtCoin`](src/16-NaughtCoin) | [`writeups/16-NaughtCoin.md`](writeups/16-NaughtCoin.md) |
| 17 Preservation | [`src/17-Preservation`](src/17-Preservation) | [`writeups/17-Preservation.md`](writeups/17-Preservation.md) |
| 18 Recovery | [`src/18-Recovery`](src/18-Recovery) | [`writeups/18-Recovery.md`](writeups/18-Recovery.md) |
| 19 MagicNum | [`src/19-MagicNum`](src/19-MagicNum) | [`writeups/19-MagicNum.md`](writeups/19-MagicNum.md) |
| 20 AlienCodex | [`src/20-AlienCodex`](src/20-AlienCodex) | [`writeups/20-AlienCodex.md`](writeups/20-AlienCodex.md) |
| 21 Denial | [`src/21-Denial`](src/21-Denial) | [`writeups/21-Denial.md`](writeups/21-Denial.md) |
| 22 Shop | [`src/22-Shop`](src/22-Shop) | [`writeups/22-Shop.md`](writeups/22-Shop.md) |
| 23 Dex | [`src/23-Dex`](src/23-Dex) | [`writeups/23-Dex.md`](writeups/23-Dex.md) |
| 24 DexTwo | [`src/24-DexTwo`](src/24-DexTwo) | [`writeups/24-DexTwo.md`](writeups/24-DexTwo.md) |
| 25 PuzzleWallet | [`src/25-PuzzleWallet`](src/25-PuzzleWallet) | [`writeups/25-PuzzleWallet.md`](writeups/25-PuzzleWallet.md) |
| 26 Motorbike | [`src/26-Motorbike`](src/26-Motorbike) | [`writeups/26-Motorbike.md`](writeups/26-Motorbike.md) |
| 27 DoubleEntryPoint | [`src/27-DoubleEntryPoint`](src/27-DoubleEntryPoint) | [`writeups/27-DoubleEntryPoint.md`](writeups/27-DoubleEntryPoint.md) |
| 28 GoodSamaritan | [`src/28-GoodSamaritan`](src/28-GoodSamaritan) | [`writeups/28-GoodSamaritan.md`](writeups/28-GoodSamaritan.md) |
| 29 GatekeeperThree | [`src/29-GatekeeperThree`](src/29-GatekeeperThree) | [`writeups/29-GatekeeperThree.md`](writeups/29-GatekeeperThree.md) |
| 30 Switch | [`src/30-Switch`](src/30-Switch) | [`writeups/30-Switch.md`](writeups/30-Switch.md) |
| 31 HigherOrder | [`src/31-HigherOrder`](src/31-HigherOrder) | [`writeups/31-HigherOrder.md`](writeups/31-HigherOrder.md) |
| 32 Stake | [`src/32-Stake`](src/32-Stake) | — |

`08-Force` 另有 [`src/08-Force/DEPLOY.md`](src/08-Force/DEPLOY.md)。`notes.txt` 从第 14 关写到第 32 关（第 32 关目前只有标题）。

## 使用

本仓库按 Foundry 工程组织，可用 `forge build` 编译。`script/` 里的 Node 脚本依赖 `viem`，先在该目录执行 `npm install`；脚本从环境变量读取 `sepolia_rpc`、`PRIVATE_KEY` 和对应关卡地址，例如 `node script/HelloEthernaut.js`。各关具体命令见对应 writeup 与 `notes.txt`。
