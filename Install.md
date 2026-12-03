
# Инструкция по установке и запуску

## Системные требования

- .NET 10 SDK

Все команды выполняются из корневой папки проекта.

## Восстановление зависимостей

```bash
dotnet restore ConsoleApp1/ConsoleApp1.slnx
```

## Компиляция приложения

```bash
dotnet build ConsoleApp1/ConsoleApp1/ConsoleApp1.csproj -c Release
```

## Запуск приложения

```bash
dotnet run --project ConsoleApp1/ConsoleApp1 -c Release
```

## Запуск модульных тестов

Для модульного тестирования используется xUnit.

```bash
dotnet test ConsoleApp1/ConsoleApp1.slnx
```

## Создание автономного приложения

Для запуска приложения на Windows x64 без установленной
среды .NET необходимо выполнить команду:

```bash
dotnet publish ConsoleApp1/ConsoleApp1/ConsoleApp1.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

Готовое приложение находится в папке:

`ConsoleApp1/ConsoleApp1/bin/Release/net10.0/win-x64/publish/`

Для запуска необходимо открыть файл `ConsoleApp1.exe`.

Файл `data.txt` должен находиться рядом с исполняемым файлом.

Для запуска готового автономного приложения установка
.NET 10 SDK не требуется.
