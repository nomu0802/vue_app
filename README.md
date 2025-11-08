# Vue.js Docker環境

Vue 3 + Vite + Dockerの開発環境です。

## 使い方

### 1. Docker環境の起動

```bash
docker-compose up -d
```

### 2. ブラウザでアクセス

[http://localhost:5173](http://localhost:5173)

### 3. 停止

```bash
docker-compose down
```

## コマンド

### 依存関係のインストール
```bash
docker-compose exec vue-app npm install
```

### ビルド
```bash
docker-compose exec vue-app npm run build
```

### コンテナのログ確認
```bash
docker-compose logs -f vue-app
```

## 構成

- Vue 3
- Vite
- Node.js 20 (Alpine)
- Docker / Docker Compose
