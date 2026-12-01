# ---------- Etapa 1: compilar con el SDK de .NET Core 3.1 ----------
FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
WORKDIR /src
COPY webapi.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

# ---------- Etapa 2: ejecutar la API ----------
FROM mcr.microsoft.com/dotnet/aspnet:3.1
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:5000
EXPOSE 5000
ENTRYPOINT ["dotnet", "webapi.dll"]
