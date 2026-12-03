# microsoft/dotnet:1.0.3-sdk-projectjson は Docker Hub から削除されたため、
# ubuntu:14.04 に project.json 対応の最後の SDK 系列 (1.0.0-preview2) を直接インストールしている。
# (.NET Core 1.0 の ubuntu 版ランタイムは 14.04 / ICU 52 向けにビルドされているため 14.04 を使う)
FROM ubuntu:14.04

MAINTAINER WATARU MAEDA <w.maeda@neogenia.co.jp>

# .NET Core 1.x が必要とするライブラリ
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl libc6 libcurl3 libgcc1 libgssapi-krb5-2 libicu52 \
        liblttng-ust0 libssl1.0.0 libstdc++6 libunwind8 libuuid1 zlib1g \
    && rm -rf /var/lib/apt/lists/*

ENV DOTNET_SDK_VERSION=1.0.0-preview2-003156 \
    DOTNET_RUNTIME_VERSION=1.0.3 \
    DOTNET_SKIP_FIRST_TIME_EXPERIENCE=true \
    DOTNET_CLI_TELEMETRY_OPTOUT=1

# SDK (project.json 対応) と共有ランタイム 1.0.3 を /usr/share/dotnet に展開
RUN mkdir -p /usr/share/dotnet \
    && curl -fsSL -o /tmp/dotnet-sdk.tar.gz \
        https://dotnetcli.blob.core.windows.net/dotnet/preview/Binaries/$DOTNET_SDK_VERSION/dotnet-dev-ubuntu-x64.$DOTNET_SDK_VERSION.tar.gz \
    && tar -zxf /tmp/dotnet-sdk.tar.gz -C /usr/share/dotnet \
    && curl -fsSL -o /tmp/dotnet-runtime.tar.gz \
        https://dotnetcli.blob.core.windows.net/dotnet/Runtime/$DOTNET_RUNTIME_VERSION/dotnet-ubuntu-x64.$DOTNET_RUNTIME_VERSION.tar.gz \
    && tar -zxf /tmp/dotnet-runtime.tar.gz -C /usr/share/dotnet \
    && rm /tmp/dotnet-sdk.tar.gz /tmp/dotnet-runtime.tar.gz \
    && ln -s /usr/share/dotnet/dotnet /usr/bin/dotnet

EXPOSE 80

ADD src/Neof5WebSite/ /root/app
WORKDIR /root/app
RUN dotnet restore && dotnet build

ARG gmail_addr=neogenia.dev@gmail.com
ARG gmail_passwd

ENV ASPNETCORE_ENVIRONMENT=Production \
    server.urls=http://*:80 \
    GMAIL_ADDR=$gmail_addr \
    GMAIL_PASSWD=$gmail_passwd

CMD dotnet run
