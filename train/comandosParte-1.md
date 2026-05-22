
### `pwd` — Print Working Directory

Mostra o caminho completo (absoluto) do diretório onde você está agora. Útil quando você se perde na navegação.

bash

```bash
pwd
# Saída: /home/usuario/projetos
```

Não tem muitas opções relevantes no dia a dia. É um comando simples e direto.

---

### `cd` — Change Directory

Muda o diretório atual. É o comando que você mais vai usar para navegar.

bash

```bash
cd /home/usuario/documentos    # caminho absoluto (começa com /)
cd documentos                  # caminho relativo (a partir de onde você está)
cd..# sobe um nível (vai para o diretório pai)
cd../..# sobe dois níveis
cd ~                           # vai para seu diretório home (/home/seu_usuario)
cd# sem argumento, também vai para o home
cd -                           # volta para o diretório anterior (último onde você esteve)
cd /                           # vai para a raiz do sistema
```

Dica: `~` é um atalho para sua pasta pessoal e `.` representa o diretório atual.

---

### `ls` — List

Lista o conteúdo de um diretório (arquivos e pastas).

bash

```bash
ls# lista o diretório atual
ls /etc               # lista um diretório específico
ls -l                 # formato longo: mostra permissões, dono, tamanho, data
ls -a                 # mostra arquivos ocultos (que começam com .)
ls -la                # combina os dois acima (muito comum)
ls -lh                # tamanhos legíveis (KB, MB, GB) em vez de bytes
ls -lt                # ordena por data de modificação (mais recente primeiro)
ls -lS                # ordena por tamanho
ls -R                 # lista recursivamente (entra nas subpastas)
ls *.txt              # lista só arquivos .txt (usando wildcard)
```

Exemplo de saída com `ls -lh`:

```
-rw-r--r-- 1 usuario usuario 2.5K Mai 20 14:30 relatorio.txt
drwxr-xr-x 2 usuario usuario 4.0K Mai 19 10:15 imagens
```

O `d` no começo indica diretório, `-` indica arquivo comum.

---

### `mkdir` — Make Directory

Cria diretórios novos.

bash

```bash
mkdir projeto                       # cria a pasta "projeto"
mkdir pasta1 pasta2 pasta3          # cria várias de uma vez
mkdir -p docs/2026/maio/relatorios  # -p cria toda a hierarquia se não existir
mkdir -v nova_pasta                 # -v (verbose) mostra o que foi criado
```

A opção `-p` é muito útil. Sem ela, se você tentar criar `docs/2026/maio` e `docs/2026` não existir, o comando dá erro.

---

### `rm` — Remove

Remove arquivos e diretórios. **Cuidado: no Linux, o `rm` não manda para uma lixeira, ele apaga de verdade.**

bash

```bash
rm arquivo.txt              # remove um arquivo
rm arq1.txt arq2.txt        # remove vários
rm -i arquivo.txt           # -i (interactive) pede confirmação antes
rm -f arquivo.txt           # -f (force) remove sem perguntar, mesmo se protegido
rm -r pasta/                # -r (recursive) remove pasta e tudo dentro dela
rm -rf pasta/               # remove a pasta recursivamente e à força
rm *.log                    # remove todos os arquivos .log do diretório
```

**Aviso importante:** `rm -rf /` ou `rm -rf /*` pode destruir seu sistema. Sempre verifique o caminho antes de usar `-rf`.

---

### `cp` — Copy

Copia arquivos e diretórios.

bash

```bash
cp original.txt copia.txt              # copia um arquivo
cp arquivo.txt /tmp/                   # copia para outro diretório
cp arq1.txt arq2.txt pasta_destino/    # copia vários para uma pasta
cp -r pasta_origem/ pasta_destino/     # -r copia pasta com todo o conteúdo
cp -i arquivo.txt copia.txt            # -i pergunta antes de sobrescrever
cp -v arquivo.txt copia.txt            # -v mostra o que está sendo copiado
cp -p arquivo.txt copia.txt            # -p preserva permissões e datas
cp -u origem.txt destino.txt           # -u só copia se o original for mais novo
```

Sintaxe geral: `cp [opções] origem destino`

---

### `mv` — Move

Move ou renomeia arquivos e diretórios. É o mesmo comando para as duas coisas.

bash

```bash
mv velho.txt novo.txt              # renomeia um arquivo
mv arquivo.txt /tmp/               # move um arquivo para outra pasta
mv arquivo.txt /tmp/renomeado.txt  # move e renomeia ao mesmo tempo
mv pasta1/ pasta2/                 # renomeia ou move uma pasta
mv -i arquivo.txt destino.txt      # -i pergunta antes de sobrescrever
mv -v arq.txt /tmp/                # -v mostra o que está sendo movido
mv *.txt pasta_destino/            # move todos os .txt para a pasta
```

Diferente de `cp`, não precisa de `-r` para mover pastas.

---

### `touch`

Cria arquivos vazios. Também atualiza a data de modificação de arquivos que já existem.

bash

```bash
touch arquivo.txt                  # cria um arquivo vazio (se não existir)
touch arq1.txt arq2.txt arq3.txt   # cria vários arquivos vazios
touch existente.txt                # se já existe, só atualiza data/hora
touch -t 202601011200 arquivo.txt  # define data específica (AAAAMMDDhhmm)
```

Muito usado para criar arquivos rapidamente antes de editar.

---

### `cat` — Concatenate

Exibe o conteúdo de arquivos na tela. Apesar do nome significar "concatenar", o uso mais comum é só ver o conteúdo.

bash

```bash
cat arquivo.txt                  # mostra todo o conteúdo
cat arq1.txt arq2.txt            # mostra os dois em sequência
cat -n arquivo.txt               # numera as linhas
cat -b arquivo.txt               # numera só linhas não vazias
cat arq1.txt arq2.txt > juntos.txt  # junta dois arquivos em um terceiro
cat>> arquivo.txt               # adiciona texto ao final (Ctrl+D para sair)
```

**Cuidado:** `cat` joga tudo na tela de uma vez. Para arquivos grandes, use `less` ou `head`/`tail`.

---

### `less`

Mostra o conteúdo de um arquivo página por página. É ideal para arquivos grandes.

bash

```bash
less arquivo.txt
```

Comandos dentro do `less`:

* `Espaço` ou `f`: avança uma página
* `b`: volta uma página
* `↑` `↓`: navega linha por linha
* `g`: vai para o início
* `G`: vai para o final
* `/palavra`: busca por "palavra" (use `n` para próxima ocorrência, `N` para anterior)
* `q`: sai

É muito mais leve que abrir o arquivo num editor.

---

### `head`

Mostra o início de um arquivo. Por padrão, as primeiras 10 linhas.

bash

```bash
head arquivo.txt              # primeiras 10 linhas
head -n 20 arquivo.txt        # primeiras 20 linhas
head -n 5 arquivo.txt         # primeiras 5 linhas
head -c 100 arquivo.txt       # primeiros 100 caracteres (bytes)
head arq1.txt arq2.txt        # mostra o início de cada um
```

---

### `tail`

Mostra o final de um arquivo. Por padrão, as últimas 10 linhas. Muito usado para acompanhar logs.

bash

```bash
tail arquivo.txt              # últimas 10 linhas
tail -n 50 arquivo.txt        # últimas 50 linhas
tail -f log.txt               # -f (follow) acompanha em tempo real
tail -F log.txt               # -F também segue mesmo se o arquivo for recriado
tail -n +5 arquivo.txt        # da linha 5 até o final
```

A opção `-f` é excelente para monitorar logs enquanto algo está rodando. Para sair, `Ctrl+C`.
