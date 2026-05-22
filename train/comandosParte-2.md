## Comandos avançados de Linux: permissões, pipes e variáveis

Vou explicar cada grupo com calma e depois te passar exercícios práticos para cada um.

---

## PARTE 1 — Permissões e busca

### `chmod` — Change Mode (permissões de arquivo)

Todo arquivo no Linux tem 3 grupos de permissões:  **dono (user)** , **grupo (group)** e  **outros (others)** . Cada grupo pode ter 3 permissões:  **leitura (r)** , **escrita (w)** e  **execução (x)** .

Quando você roda `ls -l`, vê algo assim:

```
-rwxr-xr-- 1 usuario usuario 1024 Mai 21 10:00 script.sh
```

Esse `-rwxr-xr--` se decompõe assim: o primeiro caractere indica o tipo (`-` arquivo, `d` diretório); depois `rwx` são as permissões do dono; `r-x` as do grupo; e `r--` as dos outros.

#### Modo simbólico (mais legível)

bash

```bash
chmod u+x script.sh        # adiciona execução para o dono (user)
chmod g+w arquivo.txt      # adiciona escrita para o grupo
chmod o-r arquivo.txt      # remove leitura para outros
chmod a+x script.sh        # a = all (todos)
chmod u+x,g-w arquivo.txt  # múltiplas mudanças
chmodu=rwx arquivo.txt    # define exatamente (não soma, sobrescreve)
```

Os símbolos: `u` = user (dono), `g` = group, `o` = others, `a` = all. Os operadores: `+` adiciona, `-` remove, `=` define exatamente.

#### Modo numérico (octal)

Cada permissão vira um número: `r=4`, `w=2`, `x=1`. Você soma os números de cada grupo:

bash

```bash
chmod755 script.sh    # dono=7(rwx), grupo=5(rx), outros=5(rx)
chmod644 arquivo.txt  # dono=6(rw), grupo=4(r), outros=4(r)
chmod700 secreto.txt  # só o dono pode tudo, mais ninguém vê
chmod777 publico.txt  # todo mundo pode tudo (perigoso!)
chmod -R 755 pasta/    # -R aplica recursivamente
```

Os mais comuns: `755` para scripts e pastas, `644` para arquivos comuns, `600` para arquivos privados.

---

### `chown` — Change Owner

Muda o dono e/ou grupo de um arquivo. Geralmente precisa de `sudo`.

bash

```bash
sudochown joao arquivo.txt              # muda só o dono
sudochown joao:devs arquivo.txt         # muda dono e grupo
sudochown :devs arquivo.txt             # muda só o grupo (note os ":")
sudochown -R joao:devs /var/www/site    # recursivo (pasta inteira)
```

Útil quando você copia arquivos como root e depois precisa devolver a posse pro usuário normal.

---

### `find` — Buscar arquivos

Procura arquivos pelo nome, tipo, tamanho, data de modificação e muito mais. É um dos comandos mais poderosos do Linux.

bash

```bash
find. -name "arquivo.txt"# busca pelo nome exato no diretório atual
find. -name "*.log"# todos os arquivos .log
find. -iname "*.PDF"# -iname ignora maiúsculas/minúsculas
find /home -type f -name "*.txt"# só arquivos (-type f)
find /home -type d -name "projeto*"# só diretórios (-type d)
find. -size +10M                    # arquivos maiores que 10MB
find. -size -1k                     # menores que 1KB
find. -mtime -7                     # modificados nos últimos 7 dias
find. -mtime +30                    # não modificados há mais de 30 dias
find. -empty                        # arquivos/pastas vazios
find. -user joao                    # arquivos do usuário joao
```

#### Executar ações com `find`

bash

```bash
find. -name "*.tmp" -delete                 # deleta todos os .tmp encontrados
find. -name "*.log" -exec rm{}\;# mesma coisa com -exec
find. -name "*.sh" -exec chmod +x {}\;# dá permissão de execução em todos .sh
```

O `{}` é substituído por cada arquivo encontrado e o `\;` finaliza o comando do `-exec`.

---

### `grep` — Global Regular Expression Print

Busca um padrão de texto dentro de arquivos. É o "Ctrl+F" do terminal, mas muito mais poderoso.

bash

```bash
grep"erro" log.txt                  # busca "erro" no arquivo
grep -i "erro" log.txt               # -i ignora maiúsculas/minúsculas
grep -n "erro" log.txt               # -n mostra o número da linha
grep -c "erro" log.txt               # -c conta quantas ocorrências
grep -v "erro" log.txt               # -v inverte: linhas SEM "erro"
grep -r "TODO" projeto/              # -r busca recursivamente em todas subpastas
grep -l "erro" *.log                 # -l só mostra os nomes dos arquivos
grep -A 2"erro" log.txt             # -A 2 mostra 2 linhas DEPOIS da ocorrência
grep -B 2"erro" log.txt             # -B 2 mostra 2 linhas ANTES
grep -C 2"erro" log.txt             # -C 2 mostra 2 antes e 2 depois (contexto)
grep -E "erro|aviso" log.txt         # -E permite regex (| = OU)
grep"^erro" log.txt                 # linhas que COMEÇAM com "erro"
grep"erro$" log.txt                 # linhas que TERMINAM com "erro"
```

Combinações muito comuns: `grep -rni "TODO" .` busca recursivamente, sem se importar com case, mostrando o número da linha.

---

### `which` — Onde está esse comando?

Mostra o caminho completo de um executável.

bash

```bash
which python3       # /usr/bin/python3
whichls# /usr/bin/ls
which code          # mostra o caminho do VS Code
which -a python     # mostra TODAS as ocorrências no PATH
```

Útil quando você quer saber qual versão do programa está sendo executada quando há várias instaladas.

---

### `man` — Manual

Mostra o manual de qualquer comando. É sua melhor amiga quando esquecer alguma opção.

bash

```bash
manls# manual do ls
manchmod# manual do chmod
manman# manual do próprio man (recursão!)
```

Dentro do `man`: navegue como no `less` (setas, espaço, `q` para sair, `/palavra` para buscar).

Para uma versão rápida e resumida: `comando --help` (ex: `ls --help`) costuma dar uma referência curta.

---

## PARTE 2 — Pipes e Redirecionamento

Esse é o conceito que torna o Linux poderoso de verdade: encadear comandos pequenos para resolver problemas complexos.

### `|` — Pipe (cano)

Pega a **saída** de um comando e usa como **entrada** do próximo.

bash

```bash
ls -l |grep".txt"# lista arquivos e filtra só os .txt
cat arquivo.txt |wc -l       # conta as linhas do arquivo
ls|sort# lista ordenado
ls|head -n 5# mostra só os 5 primeiros
```

Você pode encadear quantos quiser:

bash

```bash
cat dados.csv |grep"São Paulo"|wc -l
```

Esse comando: lê o arquivo `dados.csv`, filtra só as linhas com "São Paulo", e conta quantas linhas resultaram. Em uma linha você fez: ler + filtrar + contar.

Outro exemplo:

bash

```bash
ls -la |grep"^d"|wc -l    # conta quantos diretórios há na pasta atual
```

### `>` — Redirecionamento de saída (sobrescreve)

Joga a saída de um comando para dentro de um arquivo, **apagando** o conteúdo anterior.

bash

```bash
ls> lista.txt              # salva a saída do ls em lista.txt
echo"Olá"> saudacao.txt   # cria arquivo com "Olá"
cat a.txt b.txt > juntos.txt # junta os dois em juntos.txt
date> agora.txt            # salva a data/hora atual
```

⚠️ **Cuidado:** `>` apaga o arquivo se ele já existir.

### `>>` — Redirecionamento de saída (anexa)

Igual ao `>`, mas **adiciona** ao final do arquivo em vez de sobrescrever.

bash

```bash
echo"linha 1"> arquivo.txt   # cria com "linha 1"
echo"linha 2">> arquivo.txt  # adiciona "linha 2" no final
echo"linha 3">> arquivo.txt  # adiciona "linha 3" no final
date>> log_diario.txt         # acrescenta a data no log
```

Muito usado para logs e acumular informação ao longo do tempo.

### `<` — Redirecionamento de entrada

O contrário: usa o conteúdo de um arquivo como **entrada** de um comando.

bash

```bash
wc -l < arquivo.txt          # conta linhas usando arquivo como entrada
sort< nomes.txt             # ordena o conteúdo do arquivo
```

Esse é menos usado no dia a dia, porque a maioria dos comandos já aceita o nome do arquivo direto (`wc -l arquivo.txt`).

### `2>` — Redirecionamento de erros

Comandos têm duas saídas: **stdout** (saída normal) e **stderr** (erros). O `>` captura só stdout. Para erros, use `2>`:

bash

```bash
ls pasta_que_nao_existe 2> erros.log    # salva o erro no arquivo
ls /etc 2> /dev/null                    # descarta erros (manda para o "nada")
comando > saida.log 2>&1# junta saída e erros no mesmo arquivo
```

`/dev/null` é o "buraco negro" do Linux: tudo que você manda pra lá some.

### Exemplos práticos combinando tudo

bash

```bash
# Quantas vezes "erro" aparece nos logs?
grep"erro" *.log |wc -l

# Buscar TODOs no código e salvar num arquivo
grep -rn "TODO" projeto/ > pendencias.txt

# Listar arquivos por tamanho, do maior para o menor
ls -lS |head -n 10

# Encontrar arquivos grandes e salvar a lista
find. -size +100M > arquivos_grandes.txt

# Contar arquivos .py em um projeto
find. -name "*.py"|wc -l

# Ver as 5 últimas linhas de erro do log
grep"ERROR" sistema.log |tail -n 5
```

---

## PARTE 3 — Variáveis de ambiente

### O que são variáveis de ambiente?

São valores nomeados que ficam disponíveis para o shell e os programas. Por convenção, são escritas em MAIÚSCULAS.

Algumas comuns: `HOME` (sua pasta home), `USER` (seu nome de usuário), `PATH` (lista de pastas onde o sistema procura programas), `SHELL` (qual shell você usa).

### Vendo variáveis

bash

```bash
echo$HOME# mostra o caminho da home
echo$USER# seu usuário
echo$PATH# mostra todas as pastas do PATH
env# mostra todas as variáveis de ambiente
printenvUSER# mostra só uma variável
```

Note o `$` antes do nome: ele diz ao shell "use o **valor** da variável, não o nome".

### Criando variáveis locais (só na sessão atual)

bash

```bash
NOME="Maria"
echo$NOME# Maria
IDADE=30
echo"Tenho $IDADE anos"
```

⚠️ **Sem espaço em volta do `=`!** `NOME = "Maria"` dá erro.

Essas variáveis somem quando você fecha o terminal. E só existem no shell atual; programas filhos não as enxergam.

### Exportando variáveis (disponíveis para programas filhos)

bash

```bash
exportNOME="Maria"
echo$NOME
```

Com `export`, a variável passa a ser herdada por qualquer programa que você rodar a partir desse shell. É como dar a variável "permissão de circulação".

Para remover:

bash

```bash
unset NOME
```

### Variáveis permanentes — `.bashrc` e `.zshrc`

Para que uma variável exista toda vez que você abrir o terminal, coloque-a num arquivo de configuração da sua home:

* Se usa  **bash** : edite `~/.bashrc`
* Se usa **zsh** (Mac e muitas distros modernas): edite `~/.zshrc`

Para descobrir qual shell você usa:

bash

```bash
echo$SHELL
```

Adicione algo assim no final do arquivo:

bash

```bash
exportEDITOR="nano"
exportNOME="Maria"
exportMEU_PROJETO="$HOME/projetos/site"
```

Depois recarregue (sem precisar fechar o terminal):

bash

```bash
source ~/.zshrc          # ou ~/.bashrc
# ou usando o atalho:
. ~/.zshrc
```

### A variável `PATH`

`PATH` é uma lista de pastas separadas por `:` onde o shell procura programas. Quando você digita `python`, o shell percorre essa lista até encontrar um executável com esse nome.

bash

```bash
echo$PATH
# Saída exemplo:
# /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

#### Adicionando uma pasta ao PATH

Suponha que você criou scripts em `~/meus_scripts/` e quer poder rodá-los de qualquer lugar:

bash

```bash
exportPATH="$HOME/meus_scripts:$PATH"
```

Note três detalhes importantes: o `$PATH` no final mantém o que já existia (senão você perderia o acesso aos comandos padrão), o novo caminho vai no início para ter prioridade, e essa linha precisa ir no `.zshrc` ou `.bashrc` para ser permanente.

#### Exemplo prático

bash

```bash
mkdir ~/meus_scripts
cat> ~/meus_scripts/ola
#!/bin/bash
echo"Olá, mundo!"
# (Ctrl+D para finalizar)

chmod +x ~/meus_scripts/ola
echo'export PATH="$HOME/meus_scripts:$PATH"'>> ~/.zshrc
source ~/.zshrc

ola   # agora pode rodar de qualquer lugar!
```
