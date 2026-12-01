FROM mcr.microsoft.com/dotnet/sdk:7.0

WORKDIR /app

COPY . .

RUN dotnet publish -c Release -o /app

WORKDIR /app

ENTRYPOINT ["dotnet", "Worker.dll"]