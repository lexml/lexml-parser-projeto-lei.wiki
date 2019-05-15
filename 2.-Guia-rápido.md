((EM CONSTRUÇÃO, AJUDE! BASTA EDITAR))

-----

No [[Guia de instalação]] foi explicado como executar o programa via terminal:

     java -jar target/lexml-parser-projeto-lei-{VERSAO}-onejar.jar [args....]

onde `{VERSAO}` é a versão desejada e `[args....]`, opcional, os argumentos. Podemos dizer que `java -jar target/lexml-parser-projeto-lei-{VERSAO}-onejar.jar` é o *lexparser*, e detalhar melhor os argumentos, distinguindo argumentos principais de *options*:

     lexparser [parse|dumpProfiles|parseArticulacao] [options]

* comando [**parse**](#usando-o-comando-parse)
* comando [**dumpProfiles**](#usando-o-comando-dumpprofiles)
* comando [**parseArticulacao**](#usando-o-comando-parseArticulacao)

## Usando o comando *parse*
No terminal teremos

  lexparser parse  [options]

opção | sintaxe extendida | Descrição
------|-------------------|----------------
 -m &lt;value&gt; | --mime-type | tipo MIME do arquivo de entrada, ex.: text/plain (default), application/vnd.openxmlformats-officedocument.wordprocessingml.document, ... 
  -i &lt;value&gt; | --input  | arquivo de entrada. Se omitido, será usado a entrada padrão
  -o &lt;value&gt; | --output|   arquivo de saída. Se omitido, será usado a saída padrão
&nbsp; |  --write-errors-to-file &lt;value&gt; | gravar erros em arquivo de saída. Se omitido, será usado a saída de erro padrão
&nbsp; | --info   |  Mostra os parâmetros usados no parse e sai sem executar o parse
  -t &lt;value&gt; | --tipo-norma | tipo de norma, na sintaxe usada na URN do LexML, eg. 'lei'
  -a &lt;value&gt; | --autoridade| autoridade, na sintaxe usada na URN do LexML, eg. 'federal'
  -l &lt;value&gt; | --localidade | localidade, na sintaxe usada na URN do LexML, eg. 'br'
  -n &lt;núm. norma&gt; | --numero |  identificação da norma pelo seu número
&nbsp;| --complemento &lt;value&gt;|  complemento, dado pelo valor do complemento do número da norma
&nbsp;| --ano &lt;value&gt;    |  ano da publicação da norma (quando o mês e dia são desconhecidos)
&nbsp;|  --data &lt;value&gt;    |  data completa da publicação da norma (AAAA-MM-DD)
&nbsp;|  --data-evento &lt;value&gt; | data do evento que marca a versão da norma (AAAA-MM-DD)
&nbsp;|  --tipo-evento &lt;value&gt; |  tipo do evento que marca a versão da norma, eg. 'leitura'
&nbsp;| --timestamp-evento &lt;value&gt;|data e horário do evento que marca a versão da norma (AAAA-MM-DDtHH:MM)
&nbsp;|  --prof-regex-local-data regex%regex%...|  expressões regulares, separadas pelo caracter '%', que são usada para identificar a expressão do local e data antes da assinatura
&nbsp;|   --prof-regex-justificativa regex%regex%...| expressões regulares, separadas pelo caracter '%', que são usada para identificar o início da seção de Justificativa
&nbsp;|  --prof-regex-anexos regex%regex%... | expressões regulares, separadas pelo caracter '%', que são usada para identificar o início da seção de Anexos
&nbsp;|  --prof-regex-legislacao-citada regex%regex%... | expressões regulares, separadas pelo caracter '%', que são usada para identificar o início da seção de Legislação Citada
&nbsp;|  --prof-regex-assinatura regex%regex%...| expressões regulares, separadas pelo caracter '%', que são usada para identificar o iníco da assinatura
&nbsp;|  --prof-regex-epigrafe regex%regex%...| expressões regulares, separadas pelo caracter '%', que são usada para identificar a epígrafe
&nbsp;|  --prof-regex-pos-epigrafe regex%regex%...| expressões regulares, separadas pelo caracter '%', que são usada para identificar o texto entre a epígrafe e a ementa
&nbsp;|  --prof-regex-preambulo regex%regex%...| expressões regulares, separadas pelo caracter '%', que são usada para identificar o pré-âmbulo
&nbsp;|   --prof-epigrafe-obrigatoria| a epígrafe precisa estar presente
&nbsp;|  --prof-epigrafe-opcional | a epígrafe não precisa estar presente
&nbsp;|  --prof-pre-epigrafe-permitida | é permitido texto entre a epígrafe e a ementa
&nbsp;|  --prof-epigrafe-nao-permitida | não é permitido texto entre a epígrafe e a ementa
&nbsp;|  --prof-epigrafe-head &lt;value&gt; |texto que precede o número na epígrafe
&nbsp;|  --prof-epigrafe-tail &lt;value&gt; | texto que segue o número na epígrafe
&nbsp;|   --linker &lt;value&gt; |caminho para o executável do linker. Se omitido o linker não será usado

## Usando o comando *dumpProfiles*
Mostra os perfis de normas presentes no parser

...

## Usando o comando *parseArticulacao*
Faz o parse só da articulacao. 
A entrada deve ser um documento xml com apenas parágrafos XHTML abaixo do elemento raiz

opção | sintaxe extendida | Descrição
------|-------------------|----------------
-i|  &lt;value&gt; | --input   |   arquivo de entrada. Se omitido, será usado a entrada padrão
-o |&lt;value&gt; | --output    |  arquivo de saída. Se omitido, será usado a saída padrão
&nbsp; |--linker &lt;value&gt;      |   caminho para o executável do linker. Se omitido o linker não será usado
