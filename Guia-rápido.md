((EM CONSTRUÇÃO, AJUDE! BASTA EDITAR))

-----

No [[Guia de instalação]] foi explicado como executar o programa via terminal:

  java -jar target/lexml-parser-projeto-lei-{VERSAO}-onejar.jar [args....]

onde `{VERSAO}` é a versão desejada e `[args....]`, opcional, os argumentos. Podemos dizer que `java -jar target/lexml-parser-projeto-lei-{VERSAO}-onejar.jar` é o *lexparser*, e detalhar melhor os argumentos, distinguindo argumentos principais de *options*:

    lexparser [parse|dumpProfiles|parseArticulacao] [options]

* comando **parse**
* comando **dumpProfiles**
* ...

## Usando o comando *parse*
No terminal teremos

  lexparser parse  [options]

opção | sintaxe extendida | Descrição
------|-------------------|----------------
 -m | --mime-type &lt;value&gt; | tipo MIME do arquivo de entrada, ex.: text/plain (default), application/vnd.openxmlformats-officedocument.wordprocessingml.document, ... 
  -i | --input &lt;value&gt;  | arquivo de entrada. Se omitido, será usado a entrada padrão
  -o | --output &lt;value&gt;|   arquivo de saída. Se omitido, será usado a saída padrão
&nbsp; |  --write-errors-to-file &lt;value&gt; | gravar erros em arquivo de saída. Se omitido, será usado a saída de erro padrão
&nbsp; | --info   |  Mostra os parâmetros usados no parse e sai sem executar o parse
  -t | --tipo-norma &lt;value&gt; | tipo de norma, na sintaxe usada na URN do LexML, eg. 'lei'
  -a | --autoridade &lt;value&gt;| autoridade, na sintaxe usada na URN do LexML, eg. 'federal'
  -l | --localidade &lt;value&gt;| localidade, na sintaxe usada na URN do LexML, eg. 'br'
  -n | --numero número da norma| identificação
                           


