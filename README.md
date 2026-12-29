# Home Server Docker Compose

クラウドサービスに頼らず、写真・ファイル・バックアップ・LLMをすべて自宅で完結させるDockerコンテナ構成。
プライバシーを守りながら、Google フォト・Dropbox・ChatGPT 相当の環境を月額ゼロで運用できる。
MacBook は自宅LANに繋ぐだけで Time Machine バックアップが自動で走り、何もしなくても常に最新の状態を保てる。

## サービス一覧

| サービス | ポート | 説明 |
| --- | --- | --- |
| Samba | 1139, 1445 | ファイル共有 |
| Time Machine | (host) | macOS バックアップ |
| Immich | 2283 | 写真・動画管理 |
| Nextcloud | 8080 | ファイルストレージ・ドキュメント管理 |
| Ollama + Open WebUI | 3000 | ローカルLLM |
| Netdata | 19999 | システム監視 |
| Pi-hole | 8888 (host) | DNS広告ブロック |

Docker で公開しているポート(1139, 1445, 2283, 8080, 3000, 19999)は、`.env` の `SERVER_IP`(サーバーの LAN の IPv4 アドレス)だけで待ち受ける。IPv6 では公開しない。Docker が公開したポートには ufw の制限が効かないため、この方法で絞っている。そのため、サーバー自身からも `localhost` ではなく `http://<SERVER_IP>:<ポート>` でつなぐ。host ネットワークで動くもの(Time Machine の 445、Pi-hole の 53・8888)は、ufw で LAN のアドレス範囲からだけ許可する。

## ディレクトリ構成

```text
docker/
├── docker-compose.yml
├── .env.example        # .env のひな形（.env 自体は gitignore対象）
├── timemachine-conf/    # Time Machine ユーザーごとの設定（gitignore対象、各自作成）
└── nextcloud-custom/   # Nextcloud カスタムDockerfile
    ├── Dockerfile
    ├── upload-limit.ini
    └── hooks/
```

## セットアップ

### 1. 環境変数の設定

`.env.example` を `.env` にコピーし、値を自分の環境に合わせて書き換える。`.env` は git の管理外。

```bash
cp .env.example .env
```

`SERVER_IP`(サーバーの LAN の IPv4 アドレス)は必須。Docker の公開ポートはこのアドレスだけで待ち受け、未設定だと `docker compose` がエラーで止まる。IP が変わったときは、ここだけ変えれば全サービスに反映される。

### 2. マウントポイントの準備

```bash
sudo mkdir -p /mnt/nas/share
sudo mkdir -p /mnt/nas/timemachine
sudo mkdir -p /mnt/nas/photos
sudo mkdir -p /mnt/nas/documents
```

### 3. 起動

```bash
docker compose up -d
```

### 4. 停止

```bash
docker compose down
```

### 5. アップデート（全サービス一括更新）

イメージの更新を取得し、すべてのコンテナを作り直す。

```bash
docker compose pull && docker compose build --pull && docker compose up -d --force-recreate
```

- `pull` — 最新イメージをレジストリから取得
- `build --pull` — カスタムDockerfile（Nextcloud）を、ビルド元の `nextcloud:latest` を取り直してから再ビルド（`docker compose pull` だけではビルド元は更新されない）
- `--force-recreate` — イメージに変更がないコンテナも含めて強制的に作り直す

Immich はメジャーバージョンのタグ(`v4` など)に固定しているため、この手順では同じメジャーの中でしか上がらない。次のメジャーに上げるときは、後述の Immich の節を参照。

使わなくなった古いイメージはまとめて削除できる。

```bash
docker image prune -f
```

## 各サービスの詳細

### Samba

**メリット:** WindowsやmacOS・Linuxから標準のファイル共有プロトコルでNASにアクセスできる。OSの標準機能で繋がるためクライアントに追加ソフト不要。

- ホストの `/mnt/nas/share` を共有
- ポートを 1139/1445 にオフセット（標準の 139/445 から変更）
- イメージは `ghcr.io/servercontainers/samba` の smbd だけの版（`smbd-only-latest`）。ユーザーと共有の設定は環境変数で渡す
- 読み取り専用で共有する。書き込みは samba の設定（`read only = yes`）と `:ro` マウントの両方で止めている。書き込めるようにするには両方を外す
- アカウントの UID は `.env` の `SAMBA_UID`（省略時 1000）。共有フォルダの持ち主の UID に合わせる（持ち主だけが読めるファイルも読めるように）

### Time Machine

**メリット:** macOS 標準のバックアップ機能をNASに向けられる。Bonjour により自宅LANに繋ぐだけで MacBook が自動でバックアップを開始するため、操作不要で常に最新の状態を保てる。専用アプライアンス不要で差分バックアップが自動化される。

- ホストネットワーク使用（Bonjour/mDNS で自動検出）
- バックアップサイズ上限: 2TB
- 複数Mac対応: `EXTERNAL_CONF` でユーザーごとの設定ファイル（`timemachine-conf/*.conf`）を読み込む方式。各ファイルで `TM_USERNAME` / `PASSWORD` / `TM_GROUPNAME` / `SHARE_NAME` / `SHARE_PATH`（`/opt/timemachine/<ユーザー名>`）/ `TM_UID` を指定する。パスワード等の実値は `.env` の変数（`${TM_USER}` など）を参照する形にしており、confファイル自体は秘密情報を含まないが、ユーザー名などが個人を特定しうるため `timemachine-conf/.gitignore` で git 管理対象外にしている
- Macを追加する場合: `timemachine-conf/` に新しい `.conf` ファイルを作り、`.env` に対応する `TM_USER*`/`TM_PASS*` を追加、`docker-compose.yml` の `timemachine` サービスの `environment` にもその変数を渡してから `docker compose up -d timemachine` で再作成する

### Immich

**メリット:** Google フォトのような写真・動画管理をクラウドに頼らず自前で運用できる。顔認識・地図表示・アルバム共有などの機能を手元のデータで使える。

- PostgreSQL 19 (VectorChord) + Valkey (Redis 互換) 構成
- 機械学習による顔認識・物体検出あり
- server と machine-learning のイメージはメジャーバージョン(`v4`)に固定している。次のメジャーに上げるときは、リリースノートの移行手順を読んでから両方のタグを一緒に変える
- Postgres のメジャー版を上げるときは、一度イメージのタグの末尾に `-upgrade` を付けて起動する。起動時にデータが変換され、元のデータはボリューム内の `<旧版>.bak` に残る。問題がなければ `-upgrade` を外す

### Nextcloud

**メリット:** Dropboxや Google Drive の代替としてファイル同期・共有を自己ホストできる。外部サービスにデータを預けずに済むためプライバシーを確保できる。

- カスタムDockerfileでビルド（`./nextcloud-custom`）
- アップロードサイズ制限を解除済み
- バックグラウンドジョブは `nextcloud-cron` コンテナが5分ごとに実行
- Nextcloud 本体（`/var/www/html`）は名前付きボリューム `nextcloud-html` に置き、web と cron の両方から同じものを使う。アプリストアから入れたアプリ（`custom_apps`）もここに入るので、`docker compose down` しても消えない
- occ や cron が作るリンク（通知メールなど）の URL は `http://<SERVER_IP>:8080`（`OVERWRITECLIURL`）

### Ollama + Open WebUI

**メリット:** LLMをローカルで動かせるためAPIコスト・通信遅延がゼロになり、入力した内容が外部に送信されない。Open WebUI で ChatGPT ライクなUIが手軽に使える。

- GPU未使用のCPU推論構成
- Open WebUI: `http://<SERVER_IP>:3000`
- CORS はこの URL だけを許している(`CORS_ALLOW_ORIGIN`)。別の名前(ホスト名など)で開くときは、`docker-compose.yml` の `CORS_ALLOW_ORIGIN` に `;` 区切りで足す

### Netdata

**メリット:** CPU・メモリ・ディスク・ネットワークをリアルタイムで可視化できる。異常の兆候を早期に検知でき、Dockerコンテナ単位の使用量も一目で把握できる。

- ホストの `/proc`, `/sys` をマウントしてシステム全体を監視
- ダッシュボード: `http://<SERVER_IP>:19999`

### Pi-hole

**メリット:** LAN全体の広告・トラッキングドメインをDNSレベルでブロックできる。各デバイスに設定不要で、スマートTV等のブラウザレスな機器にも効果がある。

- ホストネットワーク使用（DNS port 53 を直接リッスン）
- 管理UI: `http://<SERVER_IP>:8888/admin`
