# htop-multi

Monitor de sistema multi-host via SSH no terminal, com interface TUI (`curses`) inspirada no `htop` e suporte híbrido para **Linux** e **macOS**.

Zero dependências externas — usa apenas a biblioteca padrão do Python 3.

## Recursos

- **Descoberta automática via `~/.ssh/config`**: lê seus hosts SSH configurados (ignorando entradas `User git` e deduplicando aliases do mesmo IP por padrão) + `localhost`.
- **Coleta paralela e assíncrona**: consulta todos os hosts em paralelo em uma thread em segundo plano, mantendo a navegação fluida e sem travamentos.
- **Suporte híbrido (Linux + macOS)**: coleta OS, arquitetura, CPU, núcleos, % de uso, RAM, disco `/`, temperatura, load average, uptime e top processos.
- **Acesso rápido**: abra o `htop` remoto (com fallback para `top`) ou um shell `ssh` direto no host selecionado.
- **Ordenação persistente**: reordene os hosts como preferir e a ordem fica salva automaticamente em `~/.config/htop-multi/order.json`.
- **Modo CLI (`--once`)**: imprime uma tabela resumida no terminal e sai.

## Instalação

```bash
git clone git@github.com:notNilton/htop-multi.git
cd htop-multi
mkdir -p ~/.local/bin
ln -sf "$(pwd)/htop-multi" ~/.local/bin/htop-multi
```

Certifique-se de que `~/.local/bin` está no seu `PATH`.

## Uso

### Modo interativo (TUI)

```bash
htop-multi
```

Opções:
- `-i, --interval <seg>`: intervalo de atualização em segundos (padrão: `5`)
- `-a, --all`: exibe todos os aliases do `~/.ssh/config` sem deduplicar por IP
- `--once`: exibe a tabela uma única vez e sai
- `htop-multi host1 host2`: monitora apenas os hosts informados

### Atalhos no modo interativo

| Tecla | Ação |
| --- | --- |
| `↑` / `↓` ou `k` / `j` | Navegar entre os hosts |
| `Enter` ou `h` | Abrir `htop` (ou `top`) no host selecionado |
| `s` | Abrir shell `ssh` no host selecionado |
| `K` / `J`, `Shift+↑` / `Shift+↓`, `[` / `]` | Mover host para cima/baixo (salva automaticamente) |
| `r` | Atualizar agora |
| `a` | Alternar entre hosts únicos e todos os aliases |
| `q` | Sair |

## Licença

MIT
