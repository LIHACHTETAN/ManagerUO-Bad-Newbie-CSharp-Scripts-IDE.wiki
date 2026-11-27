[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Troubleshooting

[Game sessions and reconnection](EN-Sessions-and-Reconnect) · [Error numbers and troubleshooting](EN-Errors)

## The file won't run

Save it as `.csx`, run Validate and fix the Roslyn diagnostic. The code runs from top to bottom; class `Program` is not needed.

## No hints

Open the file as a C# script in C# Scripts IDE. Roslyn supplies completions and validation in Manager’s offline editor as well.

## Stop waiting for the operation to complete

Use `WaitAsync` and pass `Cancellation` to asynchronous operations. An arbitrary blocking third-party call is not required to support cancellation.

## Manager and standalone client are different

Check the selected profile, session and installation directories. Do not mix executable files of different assemblies. [Composition](EN-Installation)
