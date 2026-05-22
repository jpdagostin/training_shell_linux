
### Exercício 1 — Preparando o ambiente

bash

```bash
mkdir training_shell_linux
```

✅ **Funcionou.** Você só criou o diretório direto, sem usar `cd ~` antes. Como você já estava em `line-command`, a pasta foi criada lá dentro. Funcionou na prática, mas o ideal era ter ido para a home primeiro.

⚠️ **Observação:** você não chegou a rodar `pwd` para confirmar onde estava.

---

### Exercício 2 — Criando estrutura de pastas

#### Tentativas:

bash

```bash
mkdir -p docs/works/personal       # ✅ funcionou, mas criou FORA de training_shell_linux
mkdir -p images/2025/2026          # ❌ ERRO DE LÓGICA: criou 2026 DENTRO de 2025
mkdir /training_shell_linux/backup # ❌ ERRO
```

**Erro 1:**

```
mkdir: /training_shell_linux: No such file or directory
```

👉 **O que aconteceu:** Você usou `/training_shell_linux` com a barra inicial, o que aponta para a raiz do sistema (`/`). Como essa pasta não existe na raiz, deu erro.

bash

```bash
mkdir -p /training_shell_linux/backup
```

**Erro 2:**

```
mkdir: /training_shell_linux: Read-only file system
```

👉 **O que aconteceu:** Tentou de novo com `-p`, mas o sistema de arquivos da raiz é só leitura. Você não tem permissão para criar pastas em `/`.

#### Solução que você encontrou:

bash

```bash
mkdir -p training_shell_linux/backup   # ✅ sem a barra inicial!
mv docs/ training_shell_linux/         # ✅ moveu para o lugar certo
mv images/ training_shell_linux/       # ✅ idem
```

📌 **Lição aprendida:** `/pasta` (com barra) = caminho absoluto a partir da raiz. `pasta` (sem barra) = caminho relativo a partir de onde você está.

📌 **Erro de estrutura:** você criou `images/2025/2026` (uma pasta dentro da outra), mas o exercício pedia `images/2025` e `images/2026` como pastas irmãs. O correto seria:

bash

```bash
mkdir -p images/2025 images/2026
```

---

### Exercício 3 — Criando arquivos vazios

bash

```bash
cd training_shell_linux/docs
touch relatorio.txt sheets.txt email.txt   # ✅ criou os 3 de uma vez
```

#### Tentativas de mover para `works/`:

bash

```bash
mv email.txt /works/   # ❌ ERRO
```

**Erro:**

```
mv: rename email.txt to /works/: No such file or directory
```

👉 **Mesma confusão de antes:** a barra inicial aponta para a raiz do sistema. `/works` não existe lá.

bash

```bash
mv email.txt /works    # ❌ ERRO
```

**Erro:**

```
mv: fastcopy: open() failed (to): /works: Read-only file system
```

👉 **Sistema de arquivos da raiz é só leitura.**

#### Solução:

bash

```bash
mv email.txt works      # ✅ caminho relativo
mv sheets.txt works     # ✅
mv relatorio.txt works  # ✅
```

📌 **Dica:** poderia ter feito tudo num só comando:

bash

```bash
mv email.txt sheets.txt relatorio.txt works/
```

#### Confusão com a pasta `personal`:

bash

```bash
mv personal docs          # ❌
mv works/ docs/           # ❌ inverteu tudo!
mv docs/ works/           # ❌ desfez o erro anterior, mas bagunçou de novo
mv personal/ docs/        # ❌
cd..# ❌ erro de digitação
```

**Erro de digitação:**

```
zsh: command not found: cd..
```

👉 **Faltou espaço** entre `cd` e `..`. O shell entendeu `cd..` como um único comando que não existe.

#### Investigação inteligente que você fez:

bash

```bash
find. -name personal -type d
# Saída: ./docs/works/personal
```

👉 **Excelente uso do `find`!** Você descobriu que a pasta `personal` estava aninhada em `docs/works/`, não solta como você imaginava. Isso aconteceu por causa do erro do Exercício 2 (`mkdir -p docs/works/personal` criou tudo aninhado).

#### Correção final:

bash

```bash
mv docs/works/personal docs/   # ✅ moveu personal para o lugar certo
```

📌 **Você renomeou:** `lista_compras.txt` → `buy_list.txt` e `email.txt` ficou com nome em inglês também. Sem problema, só foi escolha sua.

---

### Exercício 4 — Colocando conteúdo no arquivo

bash

```bash
cat> docs/personal/buy_list.txt
arroz
feijao
leitei         # ⚠️ digitou "leitei" em vez de "leite" (typo, mas não é erro do comando)
pao
cafe
ovos
banana
maca
queijo
manteiga
biscoito
chocolate
^C              # ⚠️ você saiu com Ctrl+C em vez de Ctrl+D
```

📌 **Observação:** `Ctrl+C` cancela o comando; `Ctrl+D` finaliza a entrada de forma limpa. Nesse caso ambos funcionaram porque o conteúdo já tinha sido salvo, mas o jeito correto é `Ctrl+D`.

bash

```bash
cat docs/personal/buy_list.txt   # ✅ conteúdo conferido
```

---

### Exercício 5 — Visualizando de jeitos diferentes

bash

```bash
head -n 3 docs/personal/buy_list.txt   # ✅ primeiras 3 linhas
tail -n 5 docs/personal/buy_list.txt   # ✅ últimas 5 linhas
cat -n docs/personal/buy_list.txt      # ✅ numerado
less docs/personal/buy_list.txt        # ✅ (no fim do exercício)
```

🎯 **Tudo certo aqui, sem erros.**

---

### Exercício 6 — Cópias

bash

```bash
cp docs/personal/buy_list.txt backup                    # ✅
cp docs/personal/buy_list.txt backup/old_buy_list.txt   # ✅
cp -r docs/ backup                                       # ✅ copiou pasta inteira
cd backup
ls# ✅ confirmou o conteúdo
```

🎯 **Perfeito, todos os comandos funcionaram de primeira.**

---

### Exercício 7 — Movendo e renomeando

bash

```bash
mv docs/works/email.txt docs/works/email_important.txt   # ✅ renomeou
mv images/2025 images/antigas_2025                       # ✅ renomeou pasta
```

⚠️ **Você pulou:** o item 2 pedia para mover `planilha.txt` (no seu caso `sheets.txt`) para `imagens/2026/`. Como sua estrutura de imagens estava errada (`2026` ficou dentro de `2025`), você acabou renomeando a `2025` inteira e não chegou a fazer o mover.

---

### Exercício 8 — Removendo

bash

```bash
touch lixo.txt
rm - r lixo.txt        # ❌ ERRO
```

**Erro:**

```
rm: -: No such file or directory
rm: r: No such file or directory
```

👉 **Faltou colar `-r`:** você digitou `- r` com espaço, então o shell entendeu `-` e `r` como dois arquivos diferentes para deletar. O correto é `-r` colado.

#### Correções:

bash

```bash
rm -r lixo.txt          # ✅ funcionou (mas -r aqui era desnecessário, é só arquivo)
touch lixo.txt
rm -i lixo.txt          # ✅ pediu confirmação
remove lixo.txt? yes# ✅ você confirmou
rm -r images/antigas_2025   # ✅ removeu a pasta
```

📌 **Detalhe interessante:** quando você apertou Enter sem responder ao `rm -i lixo.txt?`, ele cancelou (não removeu). Só removeu quando você respondeu `yes`. Isso é exatamente o comportamento esperado do `-i`.

---

### Exercício 10 — Desafio final

#### Tentativas:

bash

```bash
mkdir desafio                       # ✅
mkdir desafio/projeto/src/          # ❌ ERRO
```

**Erro:**

```
mkdir: desafio/projeto: No such file or directory
```

👉 **Faltou o `-p`:** sem ele, `mkdir` não cria pastas intermediárias.

#### Correção:

bash

```bash
mkdir -p desafio/projeto/src/    # ✅
mkdir -p desafio/projeto/docs/   # ✅
touch desafio/src/main.py        # ❌ ERRO (caminho errado)
```

**Erro:**

```
touch: desafio/src/main.py: No such file or directory
```

👉 **Você esqueceu o `projeto/` no meio do caminho.** O certo seria `desafio/projeto/src/main.py`.

#### Solução:

bash

```bash
cd desafio/projeto/src
touch main.py utils.py config.py    # ✅ (em 3 comandos separados, mas funcionou)
cd..
cd..# ❌ mesmo erro de espaço de antes!
cd..
```

bash

```bash
cp desafio/projeto/src/main.py docs/main_backup.py    # ⚠️ ATENÇÃO
```

📌 **Erro de destino:** o exercício pedia para copiar para `projeto/docs/main_backup.py` (dentro do desafio), mas você copiou para `docs/main_backup.py` da raiz do treino. Por isso o `main_backup.py` apareceu fora do `desafio/` no seu `ls -R` final.

bash

```bash
mv desafio/projeto/src/utils.py desafio/projeto/src/helpers.py   # ✅ renomeou
cat> desafio/projeto/src/config.py
TODO: comecar projeto
^C                                 # ⚠️ Ctrl+C cancelou
cat> desafio/projeto/src/config.py
TODO; Comecao projeto              # ⚠️ digitou ";" em vez de ":" e errou a palavra
```

⚠️ **Você não finalizou com `Ctrl+D` nem mostrou `cat -n` do `config.py`** como o exercício pedia (mostrar conteúdo numerado).

---

### Resumo dos erros mais comuns que você cometeu

A partir do que apareceu nesse treino, alguns padrões merecem atenção: **o uso da barra inicial `/`** que aponta para a raiz do sistema e quase sempre é o que você não quer; **o esquecimento do `-p`** no `mkdir` quando precisa criar caminhos aninhados; **a falta de espaço entre comandos e argumentos** (`cd..` e `rm - r`); **caminhos relativos errados** quando você esquecia em que pasta estava; e o uso de **`Ctrl+C` em vez de `Ctrl+D`** para finalizar o `cat >`.

### Pontos positivos que você demonstrou

Você usou o `find` muito bem para se localizar quando perdeu uma pasta — isso é avançado e mostra raciocínio investigativo. Também soube usar `cp -r` corretamente sem hesitar, e entendeu rapidinho quando o `rm -i` precisava de confirmação. Os exercícios 5 e 6 saíram limpos do
