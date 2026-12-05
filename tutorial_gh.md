# Tutorial: configurar o `gh` (GitHub CLI) com git por SSH

Registro de como o Arkon configurou o `gh` nesta máquina (`/home/marcosata`), em 05/12/2026.

Resultado final:

- `gh` em `~/.local/bin/gh`, versão **2.106.1**
- Conta autenticada: **mtraja** (token guardado no keyring)
- Protocolo do git: **ssh** (clone/push continuam por SSH, sem credencial do `gh`)
- Escopos: `repo`, `read:org`, `gist`, `workflow`

---

## 1. Verificar o estado antes de mexer

```bash
command -v gh                     # ~/.local/bin/gh
gh --version                      # gh version 2.106.1
gh auth status                    # "You are not logged into any GitHub hosts"
env | grep -iE '^(GH_TOKEN|GITHUB_TOKEN)='   # vazio: nenhum token no ambiente
ls -la ~/.config/gh               # não existia: nenhuma config anterior
```

Com isso ficou claro: o `gh` estava instalado, mas sem login — e não havia token em variável de ambiente para reaproveitar.

## 2. Autenticar sem quebrar o SSH que já funcionava

O `gh` sempre acessa a API por HTTPS com token; o que ele configura é qual protocolo o **git** usa. Como o SSH já estava pronto para clone/push, a escolha foi:

- `--git-protocol ssh` → o `gh` não mexe na credencial do git
- `--skip-ssh-key` → não tenta subir uma chave nova no GitHub (a sua já existe)

Fluxo por device code (não precisa de browser na máquina; o código é digitado no seu navegador):

```bash
gh auth login --hostname github.com --git-protocol ssh --web --skip-ssh-key
```

O comando imprime algo assim:

```
! Failed to copy one-time code to clipboard
  No clipboard utilities available. Please install xsel, xclip, wl-clipboard ...
! First copy your one-time code: 3399-2E2B
Open this URL to continue in your web browser: https://github.com/login/device
```

Depois é só: abrir <https://github.com/login/device>, digitar o código e autorizar. O processo termina sozinho:

```
✓ Authentication complete.
- gh config set -h github.com git_protocol ssh
✓ Configured git protocol
✓ Logged in as mtraja
```

> Observação: o aviso do clipboard é inofensivo — só significa que não há `xsel`/`xclip`/`wl-clipboard` instalado para copiar o código automaticamente.

### Automação (como foi executado aqui)

Como não há TTY interativo, o Enter final foi passado por pipe e o comando rodou em background com timeout, para capturar o código e repassá-lo:

```bash
timeout 900 bash -c 'printf "\n" | gh auth login --hostname github.com --git-protocol ssh --web --skip-ssh-key' \
  > /tmp/opencode/gh-login.log 2>&1 &
sleep 4; cat /tmp/opencode/gh-login.log     # mostra o device code
```

## 3. Conferir que funcionou

```bash
gh auth status
# ✓ Logged in to github.com account mtraja (keyring)
#   - Git operations protocol: ssh
#   - Token scopes: 'gist', 'read:org', 'repo'

gh config get git_protocol --host github.com   # ssh  (config por host, é a que vale)
gh api user --jq .login                        # mtraja
gh repo list --limit 5                         # leitura de repositórios OK
```

Atenção: `gh config get git_protocol` **sem** `--host` pode devolver `https` (valor global padrão). O que o login grava é a configuração do host `github.com`, e é ela que o `gh` usa — por isso o teste correto é com `--host github.com`.

## 4. Adicionar o escopo `workflow`

O login inicial trouxe `repo`, `read:org` e `gist`. Para ver/disparar GitHub Actions (`gh workflow run`, `gh run view`) falta o `workflow`. O jeito mais simples é um refresh com device code, que reconfirma a conta:

```bash
gh auth refresh -h github.com -s workflow
# mesmo fluxo: código + https://github.com/login/device
```

O comando pede confirmação de "minimum scopes" — basta Enter. Ao final:

```
✓ Authentication complete.
Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

Automação usada aqui:

```bash
timeout 900 bash -c 'printf "\n" | gh auth refresh -h github.com -s workflow' \
  > /tmp/opencode/gh-refresh.log 2>&1 &
sleep 4; cat /tmp/opencode/gh-refresh.log
```

## 5. Alternativa sem device code (token pessoal)

Se preferir não passar pelo navegador:

```bash
echo "ghp_xxxxxxxx" | gh auth login --with-token --hostname github.com
gh config set -h github.com git_protocol ssh
```

O token (classic) precisa dos escopos `repo`, `read:org` e `workflow`. Para fine-grained, conceda acesso aos repositórios e às permissões de Actions/Checks/PRs equivalentes.

## 6. (Opcional) Garantir que o git use SSH sempre

Se algum clone ainda insistir em HTTPS:

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

## 7. Resumo dos comandos

```bash
# estado
gh auth status
gh config get git_protocol --host github.com

# login inicial com SSH
gh auth login --hostname github.com --git-protocol ssh --web --skip-ssh-key

# escopo de Actions
gh auth refresh -h github.com -s workflow

# validação
gh api user --jq .login
gh repo list --limit 5
gh pr view <n> -R <owner>/<repo>
```

## 8. Como isso se liga ao Orca

- O cadastro de projeto no Orca é por caminho local, não por URL. Clone primeiro, depois registre:

  ```bash
  git clone git@github.com:mtraja/gerax.git ~/dev/gerax
  orca repo add --path ~/dev/gerax
  ```

- Com o `gh` autenticado, o Orca passa a ler PRs, issues e checks desses repositórios sem configuração extra.
