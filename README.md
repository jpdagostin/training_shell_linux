# 🐧 Linux Shell Training

> Repositório de estudos práticos de linha de comando Linux — do básico ao intermediário, com exercícios, desafios e scripts reais.

![Shell](https://img.shields.io/badge/Shell-Bash%20%2F%20Zsh-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20progresso-blue?style=flat-square)
![Nível](https://img.shields.io/badge/N%C3%ADvel-Básico%20→%20Intermediário-orange?style=flat-square)

---

## Sobre

Este repositório documenta minha jornada de aprendizado em linha de comando Linux. O material cobre navegação, manipulação de arquivos, permissões, busca com `grep`/`find`, encadeamento com pipes, redirecionamento e variáveis de ambiente — tudo com exercícios práticos e desafios baseados em cenários reais.

---

## Habilidades desenvolvidas

- Navegação e manipulação de arquivos e diretórios
- Controle de permissões com `chmod` e `chown`
- Busca eficiente com `find` e `grep` (incluindo regex)
- Encadeamento de comandos com pipes (`|`)
- Redirecionamento de saída (`>`, `>>`, `2>`, `/dev/null`)
- Variáveis de ambiente, `export` e configuração de `.zshrc`/`.bashrc`
- Escrita de scripts `.sh` básicos
- Análise de arquivos de log reais

---

## Estrutura do repositório

```
training_shell_linux/
│
├── README.md
│
└── train/
    ├── 📄 comandosParte-1.md        # Teoria: navegação e arquivos
    ├── 📄 comandosParte-2.md        # Teoria: permissões, grep, pipes e variáveis
    ├── 📄 exResolucaoParte-1.md     # Exercícios resolvidos — parte 1
    ├── 📄 exResolucaoParte-2.md     # Exercícios resolvidos — parte 2
    │
    ├── 📁 scripts/                  # Scripts bash de prática (a.sh, b.sh, c.sh)
    ├── 📁 backup/                   # Dados para praticar cp, mv, rm
    ├── 📁 docs/                     # Arquivos para busca e redirecionamento
    │
    ├── 📁 desafio/                  # Desafio 1: estrutura de projeto real
    │   └── projeto/src/             # main.py, config.py, helpers.py
    │
    └── 📁 desafio-v2/               # Desafio 2: análise de logs (01–20.log)
        └── relatorio_erros.txt      # Saída gerada pelo desafio
```

---

## Conteúdo

### Parte 1 — Navegação e Arquivos

| Comando | Descrição |
|---------|-----------|
| `pwd` | Exibe o caminho absoluto do diretório atual |
| `cd` | Navega entre diretórios (absoluto, relativo, `~`, `-`) |
| `ls` | Lista arquivos (`-l`, `-a`, `-lh`, `-lt`, `-R`) |
| `mkdir` | Cria diretórios simples ou hierarquia com `-p` |
| `rm` | Remove arquivos e pastas (`-r`, `-f`, `-i`) |
| `cp` | Copia arquivos e diretórios (`-r`, `-p`, `-u`) |
| `mv` | Move ou renomeia arquivos e diretórios |
| `touch` | Cria arquivos vazios ou atualiza timestamp |
| `cat` | Exibe conteúdo de arquivos, concatena e redireciona |
| `less` | Navega arquivos grandes página a página |
| `head` / `tail` | Visualiza início/fim de arquivos (`tail -f` para logs ao vivo) |

### Parte 2 — Permissões, Busca, Pipes e Variáveis

| Comando / Conceito | Descrição |
|--------------------|-----------|
| `chmod` | Altera permissões em modo simbólico (`u+x`) e octal (`755`) |
| `chown` | Transfere posse de arquivos para outro usuário/grupo |
| `find` | Busca arquivos por nome, tipo, tamanho, data e executa ações |
| `grep` | Pesquisa padrão de texto com suporte a regex (`-r`, `-n`, `-i`, `-E`) |
| `which` | Localiza o executável de um comando no `PATH` |
| `man` | Manual completo de qualquer comando |
| `\|` (pipe) | Encadeia a saída de um comando na entrada do próximo |
| `>` / `>>` | Redireciona saída para arquivo (sobrescreve / anexa) |
| `2>` / `2>&1` | Redireciona erros; une stderr ao stdout |
| Variáveis | `$HOME`, `$PATH`, `export`, `unset`, configuração persistente |

---

## Desafios

### Desafio 1 — Projeto real (`train/desafio/`)

Simulação de um projeto Python com estrutura `src/`. O objetivo é operar completamente pelo terminal: navegar, ler, copiar e reorganizar arquivos sem usar nenhum editor visual.

### Desafio 2 — Análise de logs (`train/desafio-v2/`)

20 arquivos de log (`01.log` – `20.log`) simulando um sistema em produção. Exercícios envolvem:

- Filtrar linhas de erro com `grep`
- Contar ocorrências com `wc -l`
- Encadear múltiplos comandos com pipes
- Gerar relatórios com redirecionamento (`>>`)
- Localizar arquivos por critério com `find`

---

## Exemplos de uso — combinações reais

```bash
# Monitorar erros de um serviço em tempo real
tail -f app.log | grep "ERROR"

# Contar arquivos .py em um projeto
find . -name "*.py" | wc -l

# Buscar TODOs no código com número de linha
grep -rn "TODO" .

# Listar arquivos do maior para o menor
ls -lhS | head -n 10

# Consolidar todos os erros dos logs em um relatório
grep -i "erro" *.log >> relatorio_erros.txt

# Dar permissão de execução em todos os scripts do projeto
find . -name "*.sh" -exec chmod +x {} \;

# Remover arquivos de log com mais de 30 dias
find . -name "*.log" -mtime +30 -delete

# Contar quantos diretórios existem na pasta atual
ls -la | grep "^d" | wc -l
```

---

## Progresso

- [x] Parte 1 — Navegação e arquivos
- [x] Parte 2 — Permissões, grep, pipes e variáveis
- [x] Desafio 1 — Projeto real
- [x] Desafio 2 — Análise de logs
- [ ] Parte 3 — Shell scripting (loops, condicionais, funções)
- [ ] Parte 4 — Processos, jobs e sinais (`ps`, `kill`, `&`, `nohup`)

---

## Por que aprender shell?

Dominar a linha de comando é uma habilidade fundamental para qualquer engenheiro — permite automatizar tarefas repetitivas, depurar sistemas em produção, trabalhar com servidores remotos via SSH e entender como o sistema operacional realmente funciona por baixo das abstrações.

---

*Estudo contínuo — João Pedro Dagostin*
