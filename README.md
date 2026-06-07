# nextjs-docker

Next.js と PostgreSQL を Docker Compose で動かすサンプルアプリです。

## Docker構成

本アプリは Docker Compose を利用し、以下の2つのコンテナで構成されています。

### nextjs

- イメージ: `node:20-alpine`
- Next.jsアプリケーションを実行するコンテナ
- ポート3000で起動

### db

- イメージ: `postgres:16-alpine`
- PostgreSQLデータベースを実行するコンテナ
- Prismaから接続される

## 環境構築

### 1. リポジトリをクローン

```bash
git clone https://github.com/MASASHIGE-Y/nextjs-docker.git
cd nextjs-docker
```

### 2. dockerブランチへ切り替え

```bash
git switch docker
```

### 3. Dockerコンテナを起動

```bash
docker-compose up
```

### 4. Prismaのマイグレーションを実行

別ターミナルを開いて実行します。

```bash
docker-compose exec nextjs npx prisma migrate dev
```

### 5. Seedデータを投入

```bash
docker-compose exec nextjs npx prisma db seed
```

### 6. 動作確認

ブラウザで以下のURLへアクセスしてください。

```text
http://localhost:3000/api/users
```

以下のようなレスポンスが表示されれば成功です。

```json
{
  "users": [
    {
      "id": 1,
      "email": "alice@prisma.io",
      "name": "Alice"
    },
    {
      "id": 2,
      "email": "bob@prisma.io",
      "name": "Bob"
    }
  ]
}
```

## 使用技術

- Next.js 16
- TypeScript
- Prisma
- PostgreSQL
- Docker Compose
