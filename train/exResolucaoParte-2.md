
### Exercício 1.1 — Tornando um script executável

#### Comandos executados:

bash

```bash
cd training_shell_linux
touch script.sh
cat> script.sh
#!/bin/bash
echo"Ölá Mundo!"
```

bash

```bash
ls -l script.sh
# -rw-r--r--@ 1 jpdagostin  staff  32 May 21 15:20 script.sh
```

bash

```bash
./script.sh
# zsh: permission denied: ./script.sh   ← ❌ erro esperado!
```

✅ **Erro esperado:** o arquivo não tinha permissão de execução (`x`), então o shell recusou rodá-lo.

bash

```bash
chmod u+x script.sh
ls -l script.sh
# -rwxr--r--@ 1 jpdagostin  staff  32 May 21 15:20 script.sh
./script.sh
# Ölá Mundo!   ← ✅ funcionou!
```

📌 **O que mudou:** as permissões passaram de `-rw-r--r--` para `-rwxr--r--`. O `x` apareceu na posição do dono.

🎯 **Exercício completo, sem problemas.**

---

### Exercício 1.2 — Permissões numéricas e simbólicas

bash

```bash
touch segredo.txt
cat> segredo.txt
Batainha quando nasce espalha a rama pelo chao
```

bash

```bash
chmod600 segredo.txt
ls -                       # ❌ ERRO
# ls: -: No such file or directory
```

❌ **Erro de digitação:** faltou o `l` em `ls -l`. O shell entendeu `-` como nome de arquivo.

bash

```bash
ls -l
# -rw-------@ 1 jpdagostin  staff   47 May 21 15:32 segredo.txt
```

📌 **Resultado do `600`:** só o dono pode ler e escrever. Grupo e outros não veem nada.

bash

```bash
chmod g+r, o+r segredo.txt   # ❌ ERRO
# chmod: Invalid file mode: g+r,
```

❌ **Erro de espaço:** você colocou espaço depois da vírgula. O `chmod` não aceita espaços no meio da expressão de permissões.

bash

```bash
chmod g+r,o+r segredo.txt    # ✅ sem espaço
ls -l
# -rw-r--r--@ 1 jpdagostin  staff   47 May 21 15:32 segredo.txt
```

📌 **Comparação:**

* Antes (`600`): `-rw-------` → só dono
* Depois (`644`): `-rw-r--r--` → dono lê e escreve, grupo e outros só leem

🎯 **Conceito fixado:** `600` é equivalente a `rw-------` e `644` é `rw-r--r--`.

---

### Exercício 1.3 — chmod recursivo

bash

```bash
mkdir scripts
cd scripts/a.sh b.sh c.sh         # ❌ ERRO
# cd: too many arguments
```

❌ **Confusão:** você tentou usar `cd` para criar arquivos. `cd` só muda de diretório.

bash

```bash
cd scripts/a.sh,b.sh,c.sh         # ❌ ERRO
# cd: no such file or directory
```

❌ **Vírgula não cria arquivos.** Para criar vários arquivos, use `touch`.

bash

```bash
touch scripts/a.sh b.sh c.sh      # ⚠️ ERRO PARCIAL
```

⚠️ **Atenção:** só o primeiro foi criado dentro de `scripts/`. Os outros dois (`b.sh` e `c.sh`) foram criados na pasta atual (fora de `scripts/`). Por isso você precisou movê-los:

bash

```bash
mv b.sh scripts
mv c.sh scripts
```

📌 **Como deveria ter feito:**

bash

```bash
touch scripts/a.sh scripts/b.sh scripts/c.sh
# ou
touch scripts/{a,b,c}.sh
```

bash

```bash
chmod -R 755 scripts
cd scripts
ls -l
# -rwxr-xr-x@ 1 jpdagostin  staff  0 May 21 20:30 a.sh
# -rwxr-xr-x@ 1 jpdagostin  staff  0 May 21 20:30 b.sh
# -rwxr-xr-x@ 1 jpdagostin  staff  0 May 21 20:30 c.sh
```

✅ **Resultado correto:** todos com `rwxr-xr-x` (755 = dono tem tudo, grupo e outros leem e executam).

---

## BLOCO 2 — Busca (find, grep)

### Exercício 2.1 — Buscas com find

bash

```bash
find -type f -name "*.txt"# ❌ ERRO
# find: illegal option -- t
```

❌ **Faltou o ponto:** o `find` no macOS exige que você diga **onde** buscar antes das opções. Sem o `.`, ele não sabe onde começar.

bash

```bash
find. -type f -name "*.txt"# ✅ correto
```

📌 **Lição:** o `.` representa "diretório atual" e é onde a busca começa. No Linux comum, às vezes `find -type f` funciona, mas no macOS sempre coloque o caminho primeiro.

bash

```bash
find. -type d -name "personal*"# ✅ encontrou as duas pastas personal
find. -mtime -2                  # ✅ encontrou tudo modificado nos últimos 2 dias
```

⚠️ **Item 4 (arquivos vazios) você pulou.** O comando seria:

bash

```bash
find. -empty
```

🎯 **Quase completo, faltou um item.**

---

### Exercício 2.2 — Buscas com grep

bash

```bash
grep -r "cafe"# ⚠️ ATENÇÃO
```

⚠️ **Sutileza:** você usou `-r` que busca em **todos os arquivos** da pasta. O exercício pedia para buscar  **só no `buy_list.txt`** . O comando correto seria:

bash

```bash
grep"cafe" docs/personal/buy_list.txt
```

Funcionou na prática (mostrou as ocorrências), mas em vários arquivos diferentes.

bash

```bash
grep -r "*a*"# ❌ retorno vazio
```

❌ **Os asteriscos são desnecessários:** o `grep` não usa `*` como "qualquer coisa". Ele usa  **regex** , onde `*` significa "zero ou mais repetições do caractere anterior". Para buscar a letra "a", basta:

bash

```bash
grep"a" arquivo.txt
```

bash

```bash
grep -r "a"# ✅ funcionou (mas de novo, em todos os arquivos)
```

bash

```bash
grep -n "a"# ❌ travou esperando entrada
# ^C
```

❌ **Faltou o arquivo:** sem especificar onde buscar, o `grep` fica esperando você digitar a entrada manualmente. Por isso travou e você teve que fazer Ctrl+C.

bash

```bash
grep -r -n "a"# ✅ corrigiu adicionando -r
```

📌 **A diferença:** `grep -n "a" arquivo.txt` busca em um arquivo; `grep -rn "a"` busca em todos os arquivos da pasta.

#### Contando linhas com "o" (item 4):

bash

```bash
grep -r -c "o"# ✅ mostrou contagem por arquivo
```

📌 **No `buy_list.txt`:** 7 linhas contêm "o". 🎯 Resposta correta para o exercício.

#### Item 5 — linhas SEM "a":

bash

```bash
grep -c "o"# ❌ travou
# ^C
grep -r -c -v "o"# ⚠️ INVERTEU
```

⚠️ **Atenção:** o exercício pedia linhas  **sem "a"** , mas você usou `-v "o"` (sem "o"). O comando correto seria:

bash

```bash
grep -v "a" docs/personal/buy_list.txt
```

🎯 **Conceito fixado de qualquer forma:** `-v` inverte a busca.

---

### Exercício 2.3 — Investigação

bash

```bash
whichls
# ls: aliased to ls -G          ← curiosidade: no macOS, ls é um alias para "ls -G" (cores)
which python3
# /usr/bin/python3
whichgit
# /usr/bin/git
```

bash

```bash
mangrep                # ❌ ERRO
# zsh: command not found: mangrep
```

❌ **Faltou espaço:** `man grep`, não `mangrep`.

bash

```bash
mangrep# ✅ abriu o manual
```

🎯 **Bloco 2 quase todo correto, com algumas confusões resolvidas.**

---

## BLOCO 3 — Pipes e Redirecionamento

### Exercício 3.1 — Pipeline com frutas

bash

```bash
touch frutas.txt
cat> frutas.txt
banana
maca
...
^C                     # ⚠️ Ctrl+C de novo, em vez de Ctrl+D
```

bash

```bash
wc -l frutas.txt
# 10 frutas.txt        ← ✅ correto
```

#### Item 2 — sort:

bash

```bash
ls|sort frutas.txt   # ❌ COMANDO ERRADO
```

❌ **Confusão de pipe:** você fez `ls | sort` e ainda passou `frutas.txt` como argumento. O `sort` ignorou o `ls` e usou o arquivo. O resultado foi correto  **por acaso** .

📌 **Como deveria ser:**

bash

```bash
cat frutas.txt |sort
# ou simplesmente
sort frutas.txt
```

#### Item 3 — sort + uniq:

bash

```bash
ls|sort|uniq frutas.txt    # ❌ pipe quebrado
# (saída sem ordenação nem deduplicação)
```

❌ **Mesma confusão:** o pipe foi quebrado porque `uniq frutas.txt` ignora a entrada do pipe.

📌 **Correto:**

bash

```bash
sort frutas.txt |uniq
```

#### Item 4 — uniq -c:

bash

```bash
sort|uniq -c frutas.txt      # ❌ travou
# (saída com todas as contagens "1" — errado)
```

❌ **Saída errada:** mostrou "1" para cada linha porque a saída sem ordenação anterior fez o `uniq` não detectar duplicatas adjacentes.

📌 **Correto:**

bash

```bash
sort frutas.txt |uniq -c
```

#### Item 5 — salvar resultado:

bash

```bash
sort|uniq -c frutas.txt > frutas_ordenadas.txt    # ❌ mesmo erro
```

⚠️ **Resumindo o bloco 3.1:** você entendeu o conceito de pipe, mas a ordem dos comandos saiu trocada algumas vezes. A regra de ouro:  **o arquivo geralmente vai no PRIMEIRO comando do pipe, não no último** .

---

### Exercício 3.2 — Redirecionamento `>` vs `>>`

bash

```bash
touch log.txt
echo"Ola">> log.txt
echo",">> log.txt
echo"Mundo">> log.txt
less log.txt
# Conteúdo: Ola, vírgula, Mundo (3 linhas)
```

bash

```bash
echo"RESET"> log.txt
cat log.txt
# RESET                ← ✅ as 3 linhas anteriores SUMIRAM!
```

🎯 **Lição importantíssima fixada:** `>` apagou tudo e escreveu só "RESET". Já o `>>` teria adicionado ao final. Essa é a diferença crítica entre os dois.

---

### Exercício 3.3 — Pipeline completo

bash

```bash
find. -f -name "*.txt"# ❌ ERRO
# find: -f: unknown primary or operator
```

❌ **Opção errada:** é `-type f` (arquivo), não `-f`.

bash

```bash
find. -name "*.txt"# ✅ funcionou
find. -name "*.txt"|wc -l       # 16 ✅
find. -name "*.txt"> inventario.txt   # ✅ salvou no arquivo
find. -type f |grep"personal"# ✅ filtrou os com "personal" no caminho
```

🎯 **Bloco 3.3 muito bem feito, com encadeamento de comandos correto.**

---

### Exercício 3.4 — Erros e `/dev/null`

bash

```bash
ls pasta_inexistente
# ls: pasta_inexistente: No such file or directory   ← erro normal aparecendo
```

bash

```bash
ls pasta_inexistente 2> /dev/nell   # ❌ ERRO de digitação
# zsh: operation not permitted: /dev/nell
```

❌ **Erro de digitação:** `/dev/nell` em vez de `/dev/null`. Como o `/dev/` é um sistema especial, o shell deu erro de permissão.

bash

```bash
ls pasta_inexistente 2> /dev/null   # ✅ silêncio total (correto)
ls pasta_inexistente 2> meus_erros.log
cat meus_erros.log
# ls: pasta_inexistente: No such file or directory
```

🎯 **Conceito fixado:** `2>` captura erros; `/dev/null` descarta tudo; arquivo normal salva o erro.

---

## BLOCO 4 — Variáveis de ambiente

### Exercício 4.1 — Descoberta de variáveis

bash

```bash
$HOME# ⚠️ pulou direto para o home
# (foi para /Users/jpdagostin sem comando)
```

📌 **O que aconteceu:** digitando só `$HOME`, o shell substituiu pelo valor (`/Users/jpdagostin`) e tentou  **executar essa string como comando** . Como é um caminho de diretório, o zsh fez o cd automático (recurso do zsh).

#### Erros de espaço entre `echo` e `$VARIAVEL`:

bash

```bash
echo$home# ❌ nada aconteceu (e $home está minúsculo, variável não existe)
echo$HOME# ❌ ERRO
# zsh: no such file or directory: echo/Users/jpdagostin
echo$USER# ❌ ERRO
# zsh: command not found: echojpdagostin
echo$SHELL# ❌ ERRO
echo$PATH# ❌ ERRO
```

❌ **Erro recorrente: faltou espaço entre `echo` e `$VAR`.** Sem o espaço, o shell entende `echo/Users/jpdagostin` como UM comando, e claro, não existe um comando chamado assim.

#### Corrigindo:

bash

```bash
echo$PATH# ✅ funcionou
echo$SHELL# /bin/zsh
echo$USER# jpdagostin
echo$HOME# /Users/jpdagostin
```

📌 **Lição da vez:** sempre tem que ter espaço entre o comando e os argumentos. `echo $HOME` ≠ `echo$HOME`.

📌 **Descoberta:** você usa **zsh** (saída de `$SHELL`), então seu arquivo de configuração é `~/.zshrc`.

⚠️ **Itens pulados:** você não chegou a rodar `env` nem `env | wc -l`.

---

### Exercícios 4.2, 4.3 e 4.4

⚠️ **Você pulou estes exercícios.** Eles eram importantes para fixar o conceito de variáveis. Recomendo voltar e fazer:

bash

```bash
# 4.2 - Variáveis locais
MEU_NOME="João"
echo$MEU_NOME
SAUDACAO="Olá"
echo"$SAUDACAO, $MEU_NOME!"
unset MEU_NOME
echo$MEU_NOME# vai mostrar vazio

# 4.3 - PATH personalizado (faça isso!)
mkdir ~/meus_comandos
cat> ~/meus_comandos/oi
#!/bin/bash
echo"Funcionou! Você está em $(pwd)"
# Ctrl+D

chmod +x ~/meus_comandos/oi
echo'export PATH="$HOME/meus_comandos:$PATH"'>> ~/.zshrc
source ~/.zshrc
oi    # de qualquer lugar
```

---

## DESAFIO INTEGRADOR FINAL

bash

```bash
mkdir desafio-v2/
cd desafio-v2
```

#### Tentativas de criar os logs:

bash

```bash
touch1.log,2.log      # ⚠️ criou UM arquivo chamado "1.log,2.log"
touch1.log 2.log      # ✅ criou dois
touch{01..20}.log     # ✅ criou de 01 a 20 usando expansão de chaves!
```

🎯 **Excelente uso da expansão `{01..20}`!**

#### Adicionando "ERRO" nos primeiros 5:

bash

```bash
echo"ERRO"tee{01..05}.log              # ❌ FALTOU o pipe
# ERRO tee 01.log 02.log 03.log 04.log 05.log
```

❌ **Faltou o `|`:** sem o pipe, o `echo` imprimiu literalmente "ERRO tee 01.log ..." na tela.

bash

```bash
echo"ERRO"|tee{01..05}.log             # ✅ correto
```

📌 **O que o `tee` faz:** envia a saída para a tela **e** para vários arquivos ao mesmo tempo. Foi uma solução elegante!

bash

```bash
echo"AVISO"|tee{06..10}.log            # ✅ idem para AVISO
grep -l "ERRO" *.log                        # ✅ listou só os com ERRO
grep -c "ERRO" *.log |grep -v ":0"# ✅ mostrou só os com pelo menos 1 ocorrência
```

#### Contagem total:

bash

```bash
find."*.log"|wc -l                      # ❌ ERRO
# find: *.log: No such file or directory
# 21
```

❌ **Faltou o `-name`:** `find . "*.log"` é interpretado como "busque no `.` e em `*.log`". Sem o `-name`, ele não sabe que é um padrão.

bash

```bash
find. -name "*.log"|wc -l               # ✅ 20 arquivos
```

#### Finalização:

bash

```bash
grep -l "ERRO" *.log > relatorio_erros.txt  # ✅ salvou a lista
cat relatorio_erros.txt
# 01.log, 02.log, 03.log, 04.log, 05.log

chmod600 relatorio_erros.txt              # ✅ permissão privada
ls -l
```

📌 **Resultado final:**

* Todos os `.log` com permissão padrão `-rw-r--r--`
* O `relatorio_erros.txt` com `-rw-------` (privado)

🎯 **Desafio integrador completado com sucesso!**
