# ネオ富豪ポータルサイト

## Docker環境

簡単な使い方

```
docker build -t neof5portal --build-arg gmail_addr='xxx@gmail.com' --build-arg gmail_passwd='xxxxxxxx' .
docker run -d -p 5000:80 neof5portal
```

これでWebブラウザにて `http://localhost:5000/` にアクセスするとトップページが表示されます。

GMailアドレスおよびパスワードは、Dockerfileの引数です。メール送信機能を使用しない場合は引数を省略しても問題ありません。

```
docker build -t neof5portal .
```

### ASP.NET Core

バージョン: .NET 10 (LTS) / ASP.NET Core 10.0 (csproj)

### 説明

Dockerfileは2段階ビルドです。`mcr.microsoft.com/dotnet/sdk:10.0` で `dotnet publish` を行い、
成果物を `mcr.microsoft.com/dotnet/aspnet:10.0` にコピーして `/app` から起動します。

ソースツリーをマウントして手動でdotnetを起動する場合は以下のようにします。

```
cd Portal
docker run -p 5000:5000 -v $(pwd)/src/Neof5WebSite:/mnt -w /mnt -e ASPNETCORE_URLS=http://+:5000 -ti mcr.microsoft.com/dotnet/sdk:10.0 bash
# ここからはコンテナ内で実行する
dotnet run      # パッケージリストア、ビルド、実行
```

### バインディングアドレス変更

Dockerfileでは環境変数 `ASPNETCORE_URLS=http://+:80` を設定しています。
バインディングアドレスは `hosting.json` の `urls` にも設定がありますが、`ASPNETCORE_URLS` が設定されている場合はそちらが優先されます。

例えば `http://*:8080` にバインディングしたい場合、

1. 環境変数を設定する

  Dockerfileにて以下のように設定する
  ```
  ENV ASPNETCORE_URLS=http://+:8080
  ```
  または、dotnetコマンドを手動で実行している場合は環境変数を渡して実行する
  ```
  ASPNETCORE_URLS=http://+:8080 dotnet run
  ```

2. 環境変数をクリアし、hosting.json を変更する

  hosting.json の `urls` を変更し、Dockerfileにて `ASPNETCORE_URLS` の設定をやめ、コンテナをビルドしなおす。
  (なお `mcr.microsoft.com/dotnet/aspnet` イメージは `ASPNETCORE_HTTP_PORTS=8080` を設定しているため、それも併せて解除すること)

  ※注意
  `http://localhost:5000` のように localhost にバインディングした場合は、他のホストからアクセスできないため、Dockerコンテナとしての機能を果たさなくなります。
