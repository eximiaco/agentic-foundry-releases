# Agentic Foundry — Releases

Releases públicas do ecossistema Agentic Foundry (binário `af-setup` e demais artefatos).

## Instalação em uma linha

### Linux e macOS

```sh
curl -fsSL https://raw.githubusercontent.com/eximiaco/agentic-foundry-releases/main/install.sh | sh
```

Requisitos: POSIX `sh`, `curl`, `awk`, um utilitário de sha256 (`shasum` ou `sha256sum`) e `tput` (opcional).
Builds disponíveis: `linux-x64`, `darwin-x64` e `darwin-arm64` (não há build `linux-arm64`).

### Windows (PowerShell 5.1+ / PowerShell 7+)

```powershell
irm https://raw.githubusercontent.com/eximiaco/agentic-foundry-releases/main/install.ps1 | iex
```

Requisitos: Windows 10/11. Em Windows ARM64 é usado o build x64 (roda via emulação).

## Como funciona

Os scripts de bootstrap são apenas uma camada fina de download: detectam a plataforma, baixam o
`af-setup` da última release pública, verificam o sha256 contra o `SHA256SUMS` da mesma release e
executam o fluxo completo de bootstrap. Toda a lógica de instalação vive no binário `af-setup`.
Nenhum passo exige privilégios administrativos e o processo é idempotente.
