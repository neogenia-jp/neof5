# ASP.NET Core 1.1 (csproj 形式)。SDK 1.1.x は MCR の公式イメージを使用する。
FROM mcr.microsoft.com/dotnet/core/sdk:1.1

MAINTAINER WATARU MAEDA <w.maeda@neogenia.co.jp>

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
