Visualizando o conteudo do pacote sem extrai-lo
<pre>$ tar -tf filename.tar.gz</pre>

Descompactando pacotes tar.xz
<pre>$ sudo apt-get install xz-utils 
$ tar -Jxf archivo.tar.xz</pre>

Listando arquivo em full path
<pre>$ ls | sed s,^,$(pwd)/,</pre>

Imprime somente as linhas com uma determinada string
<pre>$ sed -n '/dia/p'</pre>

Replacing a string on the 5th line of multiple text files
<pre>$ sed -i '5s/.*/ Good Morning /' file{1..4}.txt</pre>

Listando arquivos de hoje
<pre>$ ls -al | grep -v '^d' | grep `date +%Y-%m-%d`
$ ls -al --time-style=+%D | grep `date +%D`</pre>

Listando arquivos e seu tamanho
<pre>$ ls -Ssh1</pre>

Exibe arquivos maiores que 50M com seu respectivo tamanho e localização
<pre>$ find -size +50M -print0 | xargs -0 ls -Ssh1</pre>

Encontra links quebrados
<pre>$ find . -type l -print | perl -nle '-e || print'</pre>

Encontra arquivos e diretórios vazios
<pre>$ find . -empty</pre>

Encontra diretorios por permissao
<pre>$ find -type d -not -perm 775 -o -type f -not -perm 664</pre>

Listando arquivos por data 'time'
<pre>$ ls -t</pre>

Listando arquivo mais antigo
<pre>$ ls -t | tail -1</pre>

Pega somente arquivos
<pre>$ ls -lt | grep '^-' | awk '{print $8}' | tail -1</pre>

Listando arquivo recem modificado
<pre>$ ls -Alt | head -2
$ ls -Alt | head -2 | awk 'END {print $8}'</pre>

Encontrando o diretório mais recentemente modificado
<pre>$ ls -d --sort=time */ | head -n 1
$ ls -lrt | awk '/^d/ { f=$NF }; END{ print f }'</pre>

Eliminando linhas em branco
<pre>$ sed '/^$/d' file.txt > new_file.txt
$ awk 'NF>0' file.txt > new_file.txt</pre>

Suppressing an error message
<pre>$ ls 2>/dev/null</pre>

Removendo as extensões
<pre>$ ls *.war | sed 's/\.war//' | sed 's/[.]*$/\//'</pre>

Mover arquivos exceto um (1)
<pre>$ shopt -s extglob
$ mv !(fileOne) ~/path/newFolder</pre>

Renomeando varios arquivos com espaço
<pre>$ for f in *\ *; do mv "$f" "${f// /_}"; done</pre>

Adicionando caractere em posição específica do texto
<pre>$ sed 's/.\{8\}/&;/' arquivo.txt</pre>

Opens a TCP connection to port 42 of host.example.com, using port 31337 as the source port, with a timeout of 5 seconds
<pre>$ nc -p 31337 -w 5 host.example.com 42</pre>