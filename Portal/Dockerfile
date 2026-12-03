# ASP.NET Core (.NET 10 LTS)。ビルドは SDK イメージ、実行は ASP.NET ランタイムイメージの 2 段階。
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY src/Neof5WebSite/ .
RUN dotnet publish -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0
LABEL maintainer="WATARU MAEDA <w.maeda@neogenia.co.jp>"

EXPOSE 80

WORKDIR /app
COPY --from=build /out .

ARG gmail_addr=neogenia.dev@gmail.com
ARG gmail_passwd

ENV ASPNETCORE_ENVIRONMENT=Production \
    ASPNETCORE_URLS=http://+:80 \
    GMAIL_ADDR=$gmail_addr \
    GMAIL_PASSWD=$gmail_passwd

ENTRYPOINT ["dotnet", "Neof5WebSite.dll"]
