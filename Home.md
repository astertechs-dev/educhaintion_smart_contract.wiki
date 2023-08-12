# Educhaintion Project

## Abstruct

Smart contract for Astar Network chain educational platform using Rust (wasm) 

* The core components would be learner accounts, educator/content creator accounts, educational content NFTs, and a token contract to facilitate payments and rewards.
* Learners and educators would have wallet accounts on Astar to hold tokens and NFTs. The token contract would implement functions for purchasing and transferring tokens.
* Educational content would be tokenized into NFTs. The NFT contract would implement access control so only purchasers can access the content. Royalties can be programmed to reward creators.
* Astar smart contracts for business logic like enrollments, content licensing, rewards, etc. Rust is a good choice for writing secure and efficient contracts.
* Off-chain services could supplement the blockchain, like user profiles, content hosting, analytics. But key interactions would happen on-chain.
* Transactions would be settled rapidly and cheaply on Astar's WASM-optimized PoS blockchain.
* For transparency, important events and parameters configured in the smart contracts could be logged on-chain. The event history would be verifiable.
* Upgradability is important for long-term sustainability. Use open standards like ERC721, proxy contracts and diamond patterns.

## Business Concept diagram
```mermaid
graph LR
subgraph Learners
    A[Learner] -->|Token Purchase| B[Platform]
    A -->|Access Rights| D[Educational Content]
end

subgraph Platform
    B -->|Token Transaction| A 
    B -->|Pricing| A
    B -->|Transparency and<br/>Smart Contracts| E[Smart Contracts]
    E -->|Token<br/>Distribution| A
    E -->|Process<br/>Transactions| B 
end

subgraph Educators
    C[Educator/Content<br/>Creator] -->|Tokenize and<br/>Contribute Content| B
    B -.->|Content<br/>Management| C  
end
```

## User and Role

<table>
  <tr>
    <th>Role</th>
    <th>Permissions</th>
    <th>和訳</th>
  </tr>
  <tr>
    <td rowspan="6"><b>Learners</b></td>  
    <td> Can browse available courses and content</td>
    <td> 利用可能なコースとコンテンツを閲覧できる</td>
  </tr>
  <tr>
    <td> Can purchase course access via tokens</td>
    <td> トークンを使用してコースへのアクセスを購入できる</td>
  </tr>
  <tr>
    <td> Access purchased content and learning materials</td>
    <td> 購入したコンテンツや学習教材にアクセスできる</td>
  </tr>
  <tr>
    <td> Participate in course activities like assignments, quizzes, discussions</td>
    <td> 課題、クイズ、ディスカッションなどのコース活動に参加できる</td>
  </tr>
  <tr>
    <td> Provide ratings and reviews for courses</td>
    <td> コースに対して評価やレビューを提供できる</td>
  </tr>
  <tr>
    <td> Earn rewards and badges for achievements</td>
    <td> 成果に対して報酬やバッジを獲得できる</td>
  </tr>
  <tr>
    <td rowspan="5"><b>Educators</b></td>
    <td> Can create and publish new courses</td>
    <td> 新しいコースを作成して公開できる</td>
  </tr>
  <tr>  
    <td> Manage and edit their existing courses</td>
    <td> 既存のコースを管理・編集できる</td>
  </tr>
  <tr>
    <td> Set price and access conditions for their courses</td>
    <td> コースの価格やアクセス条件を設定できる</td> 
  </tr>
  <tr>
    <td> Review analytics on course performance</td>
    <td> コースのパフォーマンスに関する分析を確認できる</td>
  </tr>
  <tr>
    <td> Receive token payments and royalties from course purchases</td>
    <td> コースの購入からトークンの支払いやロイヤルティを受け取ることができる</td>
  </tr>
  <tr>
    <td rowspan="5"><b>Admins</b></td>
    <td> Manage user accounts and profiles</td>
    <td> ユーザーアカウントとプロフィールを管理する</td>
  </tr>
  <tr>
    <td> Oversee course moderation and quality control</td>
    <td> コースのモデレーションと品質管理を監督する</td>
  </tr>
  <tr>
    <td> Set platform fees and revenue distribution</td>
    <td> プラットフォームの手数料と収益分配を設定する</td>
  </tr>
  <tr> 
    <td> Manage disputes and policy issues</td>
    <td> 紛争やポリシーの問題を管理する</td>
  </tr>
  <tr>
    <td> Ban users or content if needed</td>
    <td> 必要に応じてユーザーやコンテンツを禁止する</td>
  </tr>
  <tr>
    <td rowspan="3"><b>Optional Roles</b></td>
    <td> Teaching assistants - help manage course activities</td>
    <td> ティーチング・アシスタント - コース運営をサポート</td>
  </tr>
  <tr>
    <td> Affiliates/partners - promote content, get commissions</td>
    <td> アフィリエイト／パートナー - コンテンツを宣伝し、コミッションを得る。</td>
  </tr>
  <tr>
    <td> Auditors - verify learner completions/credentials</td>
    <td> 監査役 - 受講者の修了証／資格証明書を確認する。</td>
  </tr>
</table>

## User attributes & Account management flow
Here are some ideas for specifying user profile attributes and account flows for an education platform

### User Profile Attributes
* Name
* Email address (used as username)
* Password
* Profile photo
* Biography
* Social media links
* Payment details
* Education history
* Credentials/certificates
* Skills/interests
* Settings (notifications, privacy)

### Account Creation
* Email, password, name
* Confirm email
* Optionally connect social media
* Accept Terms of Service

### Account Management
* Edit profile attributes
* Change password
* Manage payment methods
* View purchase history
* Download certificates/credentials
* Enable 2FA for security

### Educator Accounts
* Include instructor bio
* Bank details for payouts
* Upload credentials/qualifications
* Specify subjects taught

### Identity Verification
* Email verification required
* KYC for instructors receiving payments
* Audit learner credentials on request


## KYC/AML
Here are some common KYC/AML (Know Your Customer/Anti-Money Laundering) requirements for setting up accounts on an education platform:

* **Identity verification** - Require government ID upload (driver's license, passport, etc) to confirm user identity.
* **Address verification** - User provides documentation for proof of address (utility bill, bank statement, etc).
* **Photo/video verification** - User uploads a selfie photo or records a live video for facial recognition match.
* **PEP screening** - Screen users against watchlists to identify politically exposed persons or sanctioned individuals.
* **Background checks** - For educators/instructors, run background checks for any red flags.
* **Transaction monitoring** - Analyze transactions to identify any suspicious patterns indicative of money laundering.
* **Limited accounts** - Allow limited access without KYC, but require ID for high-risk activities like withdrawals.
* **Audit logs** - Maintain detailed logs of verification checks and investigatory trails.
* **Automated workflows** - Use AI/ML to automate identity verification steps for efficiency.
* **External integrations** - Integrate with specialized KYC providers like Jumio, Onfido for automated checks.

The level of KYC/AML required depends on the platform's risk assessment. A balanced approach reduces friction for users while still maintaining compliance.

## 主な機能

- 機能A
- 機能B
- 機能C

---

# Getting Started

## 前提条件

- 必要なソフトウェアやツールのリスト
- その他の設定

## インストール

1. 手順1
2. 手順2
3. ...

## 実行方法

---

# Documentation

## モジュールA

### 機能A1

説明...

### 機能A2

説明...

## モジュールB

### 機能B1

説明...

---

# FAQ

**Q1: 質問内容1?**  
答えやリンク...

**Q2: 質問内容2?**  
答えやリンク...

---

# Contribution

1. フォークする
2. 新しいブランチを作成 (`git checkout -b my-new-feature`)
3. 変更をコミットする (`git commit -am 'Add some feature'`)
4. ブランチにプッシュする (`git push origin my-new-feature`)
5. Pull Requestを作成する

---

# Contact

質問やフィードバックがある場合は [名前] まで [連絡方法] でお知らせください。

