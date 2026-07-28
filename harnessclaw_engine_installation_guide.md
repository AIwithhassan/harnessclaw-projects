# HarnessClaw Engine Installation Guide

This guide explains how to install every dependency and run HarnessClaw Engine on macOS, Linux, and Windows.

## What This Project Needs

Required dependencies:

- Git, to clone the repository.
- Go 1.26.1 or newer. The project declares `go 1.26.1` in `go.mod`.
- Node.js 20 LTS or newer. The runtime preparation script is `build/prepare-runtime.cjs` and uses only built-in Node modules.
- Internet access for `go mod download` and for downloading the `agent-browser` native runtime from GitHub.
- An LLM provider API key in `configs/config.yaml` or a copied local config file.

Recommended or optional dependencies:

- `make`, for the Unix-style shortcuts in `Makefile` on macOS/Linux.
- `ripgrep` (`rg`), used by the Grep tool at runtime.
- `golangci-lint`, for `make lint`.
- `goimports`, for `make fmt`.
- `govulncheck`, for `make vuln`.
- `zip` and `unzip`, only needed for runtime bundle creation or fallback extraction.

Default local ports:

- HTTP API: `http://localhost:8080/api/v1`
- Console API: `http://localhost:8090/console/v1`
- WebSocket: `ws://localhost:8081/v1/ws`

## macOS Setup

### 1. Install Homebrew

Skip this if `brew --version` already works.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Apple Silicon only: make sure Homebrew is on your shell path.

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Intel Mac only: make sure Homebrew is on your shell path.

```bash
eval "$(/usr/local/bin/brew shellenv)"
```

### 2. Install dependencies

```bash
brew update
brew install git go node make ripgrep zip unzip
```

Optional developer tools:

```bash
brew install golangci-lint
go install golang.org/x/tools/cmd/goimports@latest
go install golang.org/x/vuln/cmd/govulncheck@latest
```

### 3. Verify dependencies

```bash
git --version
go version
node --version
make --version
rg --version
```

## Linux Setup

Use the section for your distribution.

### Ubuntu or Debian

```bash
sudo apt update
sudo apt install -y git curl ca-certificates build-essential make ripgrep zip unzip
```

Install Node.js 20 LTS from NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

Install Go from the official tarball. Replace `amd64` with `arm64` on ARM machines.

```bash
curl -LO https://go.dev/dl/go1.26.1.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.1.linux-amd64.tar.gz
echo 'export PATH=/usr/local/go/bin:$HOME/go/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

Optional developer tools:

```bash
go install golang.org/x/tools/cmd/goimports@latest
go install golang.org/x/vuln/cmd/govulncheck@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

### Fedora

```bash
sudo dnf install -y git curl ca-certificates gcc make nodejs npm ripgrep zip unzip golang
```

If the packaged Go version is older than 1.26.1, install the official tarball instead:

```bash
curl -LO https://go.dev/dl/go1.26.1.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.1.linux-amd64.tar.gz
echo 'export PATH=/usr/local/go/bin:$HOME/go/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Arch Linux

```bash
sudo pacman -Syu --needed git go nodejs npm base-devel make ripgrep zip unzip
```

### Verify Linux dependencies

```bash
git --version
go version
node --version
make --version
rg --version
```

## Windows Setup

Use PowerShell as Administrator for installation commands, then use a normal PowerShell terminal for running the project.

### 1. Install dependencies with winget

```powershell
winget install --id Git.Git -e
winget install --id GoLang.Go -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id BurntSushi.ripgrep.MSVC -e
```

Optional developer tools:

```powershell
go install golang.org/x/tools/cmd/goimports@latest
go install golang.org/x/vuln/cmd/govulncheck@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

If `go`, `node`, or `git` is not recognized after installation, close and reopen PowerShell.

### 2. Verify Windows dependencies

```powershell
git --version
go version
node --version
rg --version
```

## Get The Source Code

Clone the repository if you do not already have it locally.

```bash
git clone <repository-url>
cd harnessclaw-engine
```

If you already have the repository, enter it instead.

macOS/Linux:

```bash
cd /path/to/harnessclaw-engine
```

Windows PowerShell:

```powershell
cd C:\path\to\harnessclaw-engine
```

## Install Go Dependencies

There is no `package.json` and no Python requirements file. Go modules are the only application dependencies.

macOS/Linux/Windows:

```bash
go env -w GOTOOLCHAIN=auto
go mod download
go mod verify
```

`GOTOOLCHAIN=auto` lets Go download the exact required Go toolchain when your installed Go supports toolchain auto-management.

## Configure API Credentials

The default config file is `configs/config.yaml`. It contains empty `api_key` fields. LLM calls will fail until at least one provider has a real key and `agent.primary` points to a usable endpoint.

Recommended local workflow: copy the default config and run with the copy, so you do not accidentally commit secrets.

macOS/Linux:

```bash
cp configs/config.yaml configs/config_self.yaml
nano configs/config_self.yaml
```

Windows PowerShell:

```powershell
Copy-Item configs\config.yaml configs\config_self.yaml
notepad configs\config_self.yaml
```

Edit these fields in your local config:

```yaml
llm:
  providers:
    anthropic:
      type: anthropic
      base_url: https://api.anthropic.com
      api_key: "YOUR_ANTHROPIC_API_KEY"
      endpoints:
        claude-sonnet-4-6:
          model: claude-sonnet-4-6
          max_tokens: 8192

agent:
  primary: anthropic:claude-sonnet-4-6
```

For an OpenAI-compatible provider, configure a provider with `type: openai`, its `base_url`, an `api_key`, and an endpoint model, then point `agent.primary` to `provider_name:endpoint_name`.

Example:

```yaml
llm:
  providers:
    openai-official:
      type: openai
      base_url: https://api.openai.com
      api_key: "YOUR_OPENAI_API_KEY"
      endpoints:
        gpt-5:
          model: gpt-5
          max_tokens: 8192

agent:
  primary: openai-official:gpt-5
```

`configs/config_self.yaml` is ignored by Git in this repository.

## Prepare The Native Runtime

HarnessClaw can use the browser agent tool. Local source runs need the `agent-browser` native binary prepared into `.runtime/bin` and exposed with `CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH`.

The runtime script downloads the locked `agent-browser` version from `runtime/agent-browser/VERSION`.

macOS/Linux:

```bash
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
export CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH="$(node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)"
```

Windows PowerShell:

```powershell
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
$env:CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH = (node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)
```

If GitHub rate limits downloads, set a token before preparing runtime.

macOS/Linux:

```bash
export GITHUB_TOKEN="YOUR_GITHUB_TOKEN"
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
```

Windows PowerShell:

```powershell
$env:GITHUB_TOKEN = "YOUR_GITHUB_TOKEN"
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
```

If you already have an `agent-browser` binary, use it directly.

macOS/Linux:

```bash
export AGENT_BROWSER_NATIVE_BINARY="/absolute/path/to/agent-browser"
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
export CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH="$(node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)"
```

Windows PowerShell:

```powershell
$env:AGENT_BROWSER_NATIVE_BINARY = "C:\absolute\path\to\agent-browser-win32-x64.exe"
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
$env:CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH = (node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)
```

## Run From Source

### macOS/Linux with make

Use this if you have `make`, `lsof`, Go, and Node installed. The `make run` target kills stale listeners on ports `8081` and `8090`, prepares the runtime, sets `CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH`, and starts the server.

```bash
make run CONFIG=./configs/config_self.yaml
```

If you are using the committed default config directly:

```bash
make run CONFIG=./configs/config.yaml
```

### macOS/Linux without make

```bash
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
export CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH="$(node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)"
go run ./cmd/server -config ./configs/config_self.yaml
```

### Windows PowerShell

The `Makefile` uses Unix shell commands, so use direct PowerShell commands on Windows.

```powershell
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
$env:CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH = (node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)
go run ./cmd/server -config ./configs/config_self.yaml
```

If you did not create `configs/config_self.yaml`, use:

```powershell
go run ./cmd/server -config ./configs/config.yaml
```

## Verify The Server Is Running

In a second terminal, call the health endpoint.

macOS/Linux:

```bash
curl http://localhost:8090/console/v1/health
```

Windows PowerShell:

```powershell
Invoke-WebRequest http://localhost:8090/console/v1/health
```

You can also list configured models:

macOS/Linux:

```bash
curl http://localhost:8090/api/v1/models
```

Windows PowerShell:

```powershell
Invoke-WebRequest http://localhost:8090/api/v1/models
```

## Build A Binary

### macOS/Linux with make

```bash
make build
```

The output is:

```text
dist/harnessclaw-engine
```

Run it:

```bash
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
export CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH="$(node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)"
./dist/harnessclaw-engine -config ./configs/config_self.yaml
```

### macOS/Linux without make

```bash
mkdir -p dist
go build -o dist/harnessclaw-engine ./cmd/server
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
export CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH="$(node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)"
./dist/harnessclaw-engine -config ./configs/config_self.yaml
```

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force dist
go build -o dist\harnessclaw-engine.exe .\cmd\server
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
$env:CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH = (node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)
.\dist\harnessclaw-engine.exe -config .\configs\config_self.yaml
```

## Build A Runtime Bundle

Runtime bundles include the engine binary and the `agent-browser` sidecar.

macOS/Linux current platform:

```bash
make runtime-bundle
```

macOS/Linux explicit platform and architecture:

```bash
make runtime-bundle PLATFORM=linux ARCH=x64
make runtime-bundle PLATFORM=linux ARCH=arm64
make runtime-bundle PLATFORM=darwin ARCH=x64
make runtime-bundle PLATFORM=darwin ARCH=arm64
make runtime-bundle PLATFORM=windows ARCH=x64
make runtime-bundle PLATFORM=windows ARCH=arm64
```

Windows PowerShell equivalent:

```powershell
node build/prepare-runtime.cjs --include-engine --archive-dir dist --platform windows --arch x64
```

Supported platform values are `darwin`, `linux`, and `windows`. Supported architecture values are `x64` and `arm64`.

## Run Tests

Unit tests:

macOS/Linux:

```bash
make test
```

All platforms:

```bash
go test ./... -v -race -count=1
```

Coverage:

macOS/Linux:

```bash
make test-cover
```

All platforms:

```bash
go test ./... -v -race -coverprofile=coverage.out
go tool cover -html=coverage.out -o coverage.html
```

Integration tests require real LLM credentials in your config or environment supported by the test.

```bash
go test -tags=integration ./cmd/server/ -v
go test -tags=integration ./internal/provider/bifrost/ -v
```

## Format, Lint, Tidy, And Security Checks

macOS/Linux with make:

```bash
make fmt
make tidy
make lint
make vuln
```

All platforms without make:

```bash
gofmt -s -w .
goimports -w .
go mod tidy
golangci-lint run ./...
govulncheck ./...
```

## Clean Build Artifacts

macOS/Linux:

```bash
make clean
rm -rf .runtime
```

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force dist -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force .runtime -ErrorAction SilentlyContinue
Remove-Item -Force coverage.out, coverage.html -ErrorAction SilentlyContinue
```

## Troubleshooting

### `go: go.mod requires go >= 1.26.1`

Install Go 1.26.1 or newer, or enable toolchain auto-management:

```bash
go env -w GOTOOLCHAIN=auto
```

### `node: command not found`

Install Node.js 20 LTS or newer and reopen your terminal.

### `agent-browser` download fails

Set `GITHUB_TOKEN`, then rerun runtime preparation:

```bash
node build/prepare-runtime.cjs --output-dir ".runtime/bin"
```

### Browser tool cannot find `agent-browser`

Set `CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH` before starting the server.

macOS/Linux:

```bash
export CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH="$(node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)"
```

Windows PowerShell:

```powershell
$env:CLAUDE_TOOLS_BROWSER_AGENT_BINARY_PATH = (node build/prepare-runtime.cjs --output-dir ".runtime/bin" --print-agent-browser-path)
```

### Port already in use

Default ports are `8080`, `8081`, and `8090`.

macOS/Linux:

```bash
lsof -iTCP:8080 -sTCP:LISTEN
lsof -iTCP:8081 -sTCP:LISTEN
lsof -iTCP:8090 -sTCP:LISTEN
kill <PID>
```

Windows PowerShell:

```powershell
netstat -ano | findstr :8080
netstat -ano | findstr :8081
netstat -ano | findstr :8090
taskkill /PID <PID> /F
```

Or change ports in your config:

```yaml
server:
  port: 8080
channels:
  websocket:
    port: 8081
console:
  port: 8090
```

### LLM calls fail with authentication errors

Check that your config contains a non-empty `api_key`, the provider `base_url` is correct, and `agent.primary` points to an existing `provider:endpoint`.

### `make run` fails on Windows

Use the PowerShell commands in this guide. The `Makefile` uses Unix shell commands such as `lsof` and is intended for macOS/Linux.
