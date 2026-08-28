# マルウェア解析レポート

## 1. 基本情報

| 項目 | 内容 |
|---|---|
| レポートID | `[REPORT-ID]` |
| 解析対象 | `[ファイル名 / URL / その他]` |
| 解析日時 | `YYYY-MM-DD HH:MM` |
| 解析担当者 | `[担当者名]` |
| 検体入手元 | `[メール / EDR / SOC / Web / その他]` |
| 機密区分 | `[Public / Internal / Confidential / Restricted]` |
| 解析ステータス | `[暫定 / 完了]` |
| 判定 | `[Malicious / Suspicious / Benign / Unknown]` |
| 深刻度 | `[Critical / High / Medium / Low / Informational]` |

---

## 2. エグゼクティブサマリー

### 概要

`[検体の概要、解析結果、影響を簡潔に記載する]`

### 主な解析結果

- `[主要な発見事項 1]`
- `[主要な発見事項 2]`
- `[主要な発見事項 3]`

### 想定される影響

`[情報窃取、ランサムウェア、遠隔操作、追加ペイロード取得などの影響を記載]`

### 推奨対応

- `[端末隔離]`
- `[IOC のブロック]`
- `[認証情報の変更]`
- `[追加調査]`

---

## 3. 検体情報

### 3.1 ファイル情報

| 項目 | 値 |
|---|---|
| ファイル名 | `[sample.exe]` |
| ファイルサイズ | `[bytes]` |
| ファイル形式 | `[PE32 / ELF / PDF / Office / Script / etc.]` |
| MIME Type | `[application/x-dosexec]` |
| MD5 | `[MD5]` |
| SHA-1 | `[SHA1]` |
| SHA-256 | `[SHA256]` |
| ssdeep / TLSH | `[Fuzzy Hash]` |
| コンパイル日時 | `[YYYY-MM-DD HH:MM:SS]` |
| デジタル署名 | `[有 / 無 / 不正 / 不明]` |

### 3.2 検体の由来

`[検体がどこから取得されたか、関連インシデントやメール等について記載]`

---

## 4. 解析環境

### 4.1 ホスト環境

| 項目 | 内容 |
|---|---|
| OS | `[Windows 11 / Ubuntu / etc.]` |
| アーキテクチャ | `[x86 / x64 / ARM]` |
| ホスト名 | `[ANALYSIS-VM]` |
| ネットワーク | `[隔離 / シミュレーション / 制限付きインターネット]` |
| スナップショット | `[Snapshot ID]` |

### 4.2 使用ツール

| カテゴリ | ツール |
|---|---|
| ハッシュ / ファイル確認 | `[sha256sum, file, etc.]` |
| 静的解析 | `[Ghidra, IDA, Detect It Easy, strings, etc.]` |
| 動的解析 | `[Process Monitor, Process Explorer, etc.]` |
| ネットワーク解析 | `[Wireshark, INetSim, FakeNet-NG, etc.]` |
| メモリ解析 | `[Volatility, etc.]` |
| その他 | `[使用ツール]` |

---

## 5. 静的解析

### 5.1 ファイル構造

`[PE/ELF セクション、ヘッダ、エントリポイントなどの特徴を記載]`

| 項目 | 内容 |
|---|---|
| Entry Point | `[0x...]` |
| Image Base | `[0x...]` |
| セクション数 | `[N]` |
| 特徴的なセクション | `[.text / .data / custom section]` |
| パッカー | `[UPX / Themida / Unknown / None]` |
| エントロピー | `[値 / 所見]` |

### 5.2 Strings

特徴的な文字列:

```text
[example-domain.test]
[/api/v1/...]
[registry/path]
[mutex-name]
```

### 5.3 Import / API

注目すべき API:

| API / Function | 推定用途 |
|---|---|
| `[API名]` | `[ファイル操作 / プロセス生成 / 通信 / 暗号処理など]` |
| `[API名]` | `[用途]` |

### 5.4 埋め込みデータ

`[設定情報、URL、追加ペイロード、証明書、暗号化データ等について記載]`

---

## 6. コード解析

### 6.1 処理概要

```text
Entry Point
    |
    v
[初期化]
    |
    v
[環境チェック]
    |
    v
[永続化]
    |
    v
[C2通信]
    |
    v
[主要機能]
```

### 6.2 主な機能

#### 機能 1: `[機能名]`

`[解析内容]`

#### 機能 2: `[機能名]`

`[解析内容]`

#### 機能 3: `[機能名]`

`[解析内容]`

### 6.3 難読化・解析妨害

確認された手法:

- `[文字列暗号化]`
- `[API の動的解決]`
- `[パッキング]`
- `[デバッガ検知]`
- `[仮想環境検知]`
- `[制御フロー難読化]`

所見:

`[解析への影響や実装について記載]`

---

## 7. 動的解析

### 7.1 実行時タイムライン

| 時刻 | イベント |
|---|---|
| `T+0s` | `[検体実行]` |
| `T+Xs` | `[プロセス生成]` |
| `T+Xs` | `[ファイル作成]` |
| `T+Xs` | `[レジストリ変更]` |
| `T+Xs` | `[ネットワーク通信]` |

### 7.2 プロセス

```text
explorer.exe
└── sample.exe
    ├── [child-process-1.exe]
    └── [child-process-2.exe]
```

確認されたプロセス:

| Process | PID | Parent | Command Line | 所見 |
|---|---:|---|---|---|
| `[sample.exe]` | `[PID]` | `[parent]` | `[command line]` | `[説明]` |

### 7.3 ファイル操作

作成:

```text
[C:\path\file]
```

変更:

```text
[C:\path\file]
```

削除:

```text
[C:\path\file]
```

### 7.4 レジストリ操作

```text
[HKCU\...]
[HKLM\...]
```

目的:

`[永続化 / 設定保存 / セキュリティ機能変更など]`

### 7.5 サービス / タスク

| 種別 | 名前 | 内容 |
|---|---|---|
| `[Service / Scheduled Task]` | `[名称]` | `[設定内容]` |

---

## 8. ネットワーク解析

### 8.1 通信概要

| 項目 | 内容 |
|---|---|
| プロトコル | `[HTTP / HTTPS / DNS / TCP / UDP]` |
| 宛先 | `[domain / IP]` |
| Port | `[443]` |
| 通信周期 | `[例: 60秒]` |
| 暗号化 | `[有 / 無 / 独自方式]` |

### 8.2 DNS

```text
[domain.example]
[subdomain.example]
```

### 8.3 HTTP / HTTPS

```http
[METHOD] /[path]
Host: [domain]
User-Agent: [UA]

[request / response summary]
```

### 8.4 C2 に関する所見

`[C2 サーバーと考えられる根拠、通信フォーマット、ビーコン動作等を記載]`

---

## 9. 永続化

確認された永続化手法:

- `[Run Key]`
- `[Scheduled Task]`
- `[Service]`
- `[Startup Folder]`
- `[その他]`

詳細:

`[対象パスや動作について記載]`

---

## 10. 認証情報・情報窃取

対象としている可能性がある情報:

- `[ブラウザ情報]`
- `[Cookie]`
- `[認証情報]`
- `[システム情報]`
- `[ファイル]`
- `[クリップボード]`

所見:

`[実際に確認された収集・送信動作を記載]`

---

## 11. MITRE ATT&CK マッピング

| Technique ID | Technique | Evidence |
|---|---|---|
| `[Txxxx]` | `[Technique Name]` | `[確認した挙動]` |
| `[Txxxx.xxx]` | `[Sub-technique Name]` | `[確認した挙動]` |

---

## 12. IOC（Indicators of Compromise）

### 12.1 File Hash

```text
SHA256: [hash]
SHA256: [hash]
```

### 12.2 Domain

```text
[domain.example]
```

### 12.3 IP Address

```text
[192.0.2.1]
```

### 12.4 URL

```text
https://[domain]/[path]
```

### 12.5 File / Directory

```text
[C:\path\file]
```

### 12.6 Registry

```text
[HKCU\...]
```

### 12.7 Mutex / Named Object

```text
[mutex-name]
```

---

## 13. 検知案

### 13.1 YARA

```yara
rule MALWARE_FAMILY_PLACEHOLDER
{
    meta:
        description = "Detection rule placeholder"
        author = "[Analyst]"
        date = "YYYY-MM-DD"

    strings:
        $s1 = "[特徴的な文字列]" ascii wide

    condition:
        $s1
}
```

### 13.2 Sigma / EDR

検知候補:

- `[特徴的なプロセス生成]`
- `[特徴的なコマンドライン]`
- `[永続化に使用するレジストリ変更]`
- `[特徴的なファイル生成]`
- `[特定ドメイン・IP への通信]`

### 13.3 ネットワーク検知

検知候補:

- `[C2 ドメイン]`
- `[URI パターン]`
- `[User-Agent]`
- `[DNS パターン]`
- `[通信周期]`

---

## 14. 推奨対応

### 緊急対応

- `[対象端末をネットワークから隔離]`
- `[関連 IOC を EDR / Firewall / Proxy / DNS でブロック]`
- `[関連するアカウントを調査]`

### 調査

- `[同一ハッシュの存在確認]`
- `[IOC による環境横断検索]`
- `[親子プロセス・コマンドラインの調査]`
- `[関連通信ログの確認]`
- `[感染起点の特定]`

### 復旧・再発防止

- `[感染端末の復旧または再イメージ]`
- `[漏えいした可能性のある認証情報を変更]`
- `[検知ルールを EDR/SIEM に追加]`
- `[侵入経路への対策を実施]`

---

## 15. 総合評価

### マルウェア分類

`[Downloader / Backdoor / RAT / Infostealer / Ransomware / Loader / その他]`

### 推定ファミリー

`[Family Name / Unknown]`

### 確信度

`[High / Medium / Low]`

### 最終判定

`[解析によって確認された動作、危険性、影響範囲を簡潔にまとめる]`

---

## 16. 解析上の制約

- `[検体が一部のみ取得できた]`
- `[C2 が停止しており完全な通信解析ができなかった]`
- `[特定条件下でのみ動作する可能性がある]`
- `[暗号化・難読化により未解析部分が残っている]`

---

## 17. 参考情報

- `[VirusTotal / MalwareBazaar 等の参照情報]`
- `[MITRE ATT&CK Technique]`
- `[関連する脅威情報レポート]`
- `[社内チケット / インシデント番号]`

---

## 18. 付録

### A. Screenshots

`[スクリーンショットと説明を記載]`

### B. ログ

```text
[Relevant log output]
```

### C. 追加 IOC

```text
[Additional indicators]
```

### D. 解析ファイル一覧

| ファイル | SHA-256 | 説明 |
|---|---|---|
| `[filename]` | `[hash]` | `[description]` |

---

**注意:** IOC は時間経過により無効化・再利用される場合があるため、単独ではなく、振る舞い・TTP・ログとの組み合わせで評価する。