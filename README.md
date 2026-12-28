<div align="center">

<a href="https://zuemen.net"><img src="./assets/live/header.svg" alt="Zuemen Chu 朱廷翊 — blockchain & digital trust" width="100%"/></a>

<a href="https://zuemen.net"><img src="https://img.shields.io/badge/site-zuemen.net-0d1117?style=flat-square&labelColor=0d1117&color=39D0D8" alt="site"/></a>
<a href="https://www.linkedin.com/in/ting-yi-chu-95838538a/"><img src="https://img.shields.io/badge/LinkedIn-Ting--Yi%20Chu-0d1117?style=flat-square&labelColor=0d1117&color=39D0D8&logo=linkedin" alt="LinkedIn"/></a>
<a href="https://orcid.org/0009-0000-5374-9232"><img src="https://img.shields.io/badge/ORCID-0009--0000--5374--9232-0d1117?style=flat-square&labelColor=0d1117&color=39D0D8&logo=orcid&logoColor=white" alt="ORCID"/></a>
<img src="https://img.shields.io/badge/focus-blockchain_·_digital__trust-0d1117?style=flat-square&labelColor=0d1117&color=39D0D8" alt="focus"/>

</div>

### `❯ whoami`

<img src="./assets/whoami.svg" alt="whoami — Zuemen Chu 朱廷翊, Project Management Intern, Blockchain Technology @ Cathay Financial Holdings, NCCU MIS '27. Focus: self-sovereign identity (W3C DID, VC, SD-JWT, Taiwan digital wallet); on-chain finance &amp; RWA (Solidity, Foundry, credential-gated markets); agent identity &amp; payments (agent DIDs, on-chain mandates, x402 USDC); contract security (Slither, manual review, Foundry tests). &quot;Verify the credential, not the person handing it to you.&quot;" width="100%"/>

<details>
<summary>純文字版（可複製）</summary>

```text
$ whoami
Zuemen Chu 朱廷翊 — Project Management Intern, Blockchain Technology @ Cathay Financial Holdings · NCCU MIS ’27

$ cat ~/.focus
[1] Self-sovereign identity ..... W3C DID · VC · SD-JWT · Taiwan digital wallet
[2] On-chain finance & RWA ...... Solidity · Foundry · credential-gated markets
[3] Agent identity & payments ... agent DIDs · on-chain mandates · x402 (USDC)
[4] Contract security ........... Slither · manual review · Foundry tests

$ echo $PRINCIPLE
"Verify the credential, not the person handing it to you."
```

</details>

### `❯ ls ~/blockchain`

<sub>動畫用 <a href="https://www.manim.community/">Manim</a>（3Blue1Brown 的動畫引擎）製作，原始碼在 <code>manim/</code>，改動後由 GitHub Actions 自動重新算圖</sub>

<a href="https://github.com/zuemen/ChainLens"><img src="./assets/manim/chainlens.gif" alt="ChainLens 動畫：情境 07 的一筆出金，規則引擎回溯得 0.19 放行，圖模型 0.98 升為加強審查，最後由人決定（合成情境）" width="100%"/></a>
<b><a href="https://github.com/zuemen/ChainLens">ChainLens</a></b> · 🏆 FinTech Taipei Awards 2026 — Winner · <a href="https://github.com/zuemen/zuemen/blob/main/assets/manim/chainlens.mp4">▶ 1080p</a><br/>
<sub>規則引擎沿資金路徑往上游回溯，GraphSAGE 評估目的地周邊結構；模型只能把放行升為加強審查、不能自行扣留或降級，每個警示附證據鏈與 STR 草稿，由人決定。（合成情境，模型以合成資料訓練與測試）</sub>

<br/>

<a href="https://github.com/zuemen/evidence-at-source"><img src="./assets/manim/evidence-at-source.gif" alt="Evidence at Source 動畫：銀行的 agent 依序通過 L0、L1、L2 三道閘門只拿到 true；仲介費金額藏在憑證裡；品牌方問個別勞工被 L2 拒絕（虛構人物、vLEI 鏈為模擬）" width="100%"/></a>
<b><a href="https://github.com/zuemen/evidence-at-source">Evidence at Source</a></b> · 🏆 GLEIF Appreciation Award · <a href="https://github.com/zuemen/zuemen/blob/main/assets/manim/evidence-at-source.mp4">▶ 1080p</a><br/>
<sub>移工持有雙方簽章的事實憑證；AI 代理依序通過 L0 授權 → L1 憑證 → L2 提問三道閘門，只拿到是非題答案與 k-匿名匯總，拿不到原始資料，仲介費金額從不揭露。（虛構人物，vLEI 鏈為模擬）</sub>

<br/>

<a href="https://github.com/zuemen/pepelab_v2"><img src="./assets/manim/medssi.gif" alt="MedSSI 動畫：病人皮夾裡六個欄位，藥局只拿到處方與過敏卡、多要診斷被拒，授權驗證只拿到病況與同意卡（虛構病人，2025 數位部沙盒）" width="100%"/></a>
<b><a href="https://github.com/zuemen/pepelab_v2">MedSSI</a></b> · 🏆 Digital Credential Challenge 2025 — Merit Award · <a href="https://github.com/zuemen/zuemen/blob/main/assets/manim/medssi.mp4">▶ 1080p</a><br/>
<sub>醫院發一次健康憑證，病人存在政府數位皮夾；藥局與授權驗證方各自只看到情境允許的欄位，越界請求直接拒絕。（虛構病人；發卡與驗章在 2025 數位部錢包沙盒）</sub>

<br/>

<a href="https://zuemen.net/projects"><img src="./assets/manim/chaintrust.gif" alt="ChainTrust 動畫：一次 KYC 發成 SD-JWT 憑證，Bank B 與 Securities C 只拿到 kycLevel；AI 防詐風險分數 0–100 分三段，block 時拒絕轉帳（PoC，中華電信整合為 mock）" width="100%"/></a>
<b><a href="https://zuemen.net/projects">ChainTrust</a></b> · 🔷 Chunghwa Telecom Smart Innovation 2026 — Finalist · <a href="https://github.com/zuemen/zuemen/blob/main/assets/manim/chaintrust.mp4">▶ 1080p</a><br/>
<sub>一次 KYC、跨機構重用（SD-JWT 最小揭露：只揭露 kycLevel，姓名、生日不外流）；AI 防詐以 0–100 風險分數分三段，即時攔截高風險轉帳。（概念驗證；中華電信整合點為 mock，防詐模型以合成資料訓練）</sub>

<br/>

<a href="https://zuemen.net/projects#pepefi-onchain-cfd"><img src="./assets/manim/pepefi.gif" alt="PepeFi 動畫：沒有通行證開 sGOLD 被合約 revert；休市的 sAAPL 只能減倉；agent 在 session 上限內交易、超過上限被拒；以 x402 付 0.01 USDC 買訊號（測試網、團隊自簽憑證）" width="100%"/></a>
<b><a href="https://zuemen.net/projects#pepefi-onchain-cfd">PepeFi On-Chain CFD</a></b> · 🟡 NCCU Capstone 2026 — Base Sepolia Testnet · <a href="https://github.com/zuemen/zuemen/blob/main/assets/manim/pepefi.mp4">▶ 1080p</a><br/>
<sub>參考美股、黃金、加密的永續 CFD；RWA 部位需鏈上驗證的合格投資人憑證（團隊自簽），休市只能 reduce-only，agent session 有鏈上上限，訊號以 x402 付費。（Base Sepolia 測試網、合成曝險）</sub>

<br/>

<a href="https://zuemen.net/projects#rwa-tokenization"><img src="./assets/manim/rwa-tokenization.gif" alt="RWA 動畫：代幣合約在轉帳時檢查身分，A 轉 C 成功、A 轉未登記的 D 被 revert；租金每單位 100，持有人各自 claimRent() 領取（本地 Hardhat、範例資料）" width="100%"/></a>
<b><a href="https://zuemen.net/projects#rwa-tokenization">RWA Real Estate Tokenization</a></b> · Blockchain Implementation · <a href="https://zuemen.net/projects#rwa-tokenization">▶ 1080p</a><br/>
<sub>身分檢查寫在代幣合約裡：非白名單地址的轉讓由合約自己拒絕；租金依持有比例分配，持有人自行領取。（本地 Hardhat 網路、範例資料）</sub>

<br/>

<a href="https://zuemen.net/projects"><b>全部專案與案例研究 →</b></a> <sub>zuemen.net/projects</sub>

### `❯ tail -f ~/chain`

<sub>我部署合約的測試網，每 6 小時由 GitHub Actions 即時讀取一次</sub>

<img src="./assets/live/onchain-pulse.svg" alt="Live testnet blocks on Base Sepolia, Ethereum Sepolia and Monad" width="100%"/>

### `❯ cat stack.toml`

| DESK | INSTRUMENTS |
| ---- | ----------- |
| **`on-chain`** | ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white) ![Foundry](https://img.shields.io/badge/Foundry-1C1C1C?style=flat-square) ![Hardhat](https://img.shields.io/badge/Hardhat-F7DF1E?style=flat-square&logoColor=black) ![Base](https://img.shields.io/badge/Base-0052FF?style=flat-square&logo=coinbase&logoColor=white) |
| **`identity`** | ![W3C DID](https://img.shields.io/badge/W3C_DID%2FVC-005A9C?style=flat-square&logo=w3c&logoColor=white) ![SD-JWT](https://img.shields.io/badge/SD--JWT-30363d?style=flat-square) ![vLEI](https://img.shields.io/badge/GLEIF_vLEI-30363d?style=flat-square) |
| **`app`** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| **`ml / quantum`** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white) |

### `❯ ls ~/research`

<details>
<summary><b>Quantum ML</b> · 政大資管 AI+QC 計畫研究助理（變分 QNN、IBM Quantum 實機）</summary>

<br/>

<a href="https://zuemen.net/projects#qml-simulation"><img src="./assets/manim/qml-simulation.gif" alt="QML 動畫：資料來源 × 模型家族的 2×2 設計，古典資料 make_moons、量子資料由雙量子位元電路產生，QSVM 與 QNN 對照邏輯迴歸；沒有存結果，不畫誰贏" width="100%"/></a>
<b><a href="https://zuemen.net/projects#qml-simulation">QML Simulation</a></b> · Quantum ML Study · <a href="https://zuemen.net/projects#qml-simulation">▶ 1080p</a><br/>
<sub>資料來源 × 模型家族的 2×2 設計，區分資料優勢與模型優勢；ZZFeatureMap 量子核 QSVM、變分 QNN 對照邏輯迴歸。（單一 seed、notebook 未存結果：展示方法，不代表優勢）</sub>

<br/>

<img src="./assets/live/quantum-finance.svg" alt="BTC return distribution amplitude-loaded into 3 qubits" width="100%"/>
<sub>BTC 日報酬分佈以 Grover–Rudolph 振幅載入 3 個 qubit（每 6 小時更新）</sub>

</details>

### `❯ echo $CONTACT`

```text
open to  ›  blockchain · digital identity · agent payments · research collaboration
reach me ›  zuemen.net
```
