
Guia para *dummies*. Mesmo não sabendo nada de Java e Scala, a comunidade externa pode instalar, testar, etc. para se capacitar a opiniar e eventualmente até oferecer dicas de melhora nos algoritmos. Scala é simples e amigável: desde que seja possível rodar e testar amigavelmente.

* [Guia para Linux/Debian](#ambiente-debian)
* [Guia para MS-Windows](#ambiente-windows)

## Introdução geral
Apesar de ser um projeto Scala e o [site Scala sugerir outra coisa](https://scala-lang.org/download/), a compilação deste projeto deve ser feita com o Apache Maven, conforme [Scala-lang/tutorials/scala-with-maven](https://docs.scala-lang.org/tutorials/scala-with-maven.html).

## Ambiente Debian
Instalações em Linux do tipo Debian (UBUNTU e cia). Resumo:

1. Conferir versão e/ou instalar um bom Java.
2. (?precisa? aparentemente não!) Instalar o Scala, ou seja, sb
3. Conferir versão e/ou instalar o Maven 
4. Rodar a instalacao do repositório do projeto
5. Testar
6. Usar

A instalação mais recomendada de Java (e livre de Oracle),
```sh
  # java -version  # se desconfia que já instalou, basta conferir
  sudo  apt install openjdk-8-jdk
  java -version  # openjdk version "1.8.0_212"
```

Instalação do Maven:
```sh
   # mvn --version  # se desconfia que já instalou, basta conferir
   sudo apt install maven
   mvn --version  # Apache Maven 3.6.0
```
O projeto pode ser clonado localmente, que é a forma ideal de instalar, testar, alterar, etc.

    cd ~/sandbox  # ou qualquer pasta destino para o projeto
    git clone https://github.com/lexml/lexml-parser-projeto-lei.git
 
Em seguida o fazer o *maven build* do projeto,
     
    cd lexml-parser-projeto-lei
    mvn package
    # ou mvn install -nsu

Pode-se rodar teste básico com 

    mvn test

Por fim, rodando! Para saber qual arquivo rodar, consulte

    ls  -lh target/lexml-parser*.jar

serão listados talvez 3 arquivos, o maior é o correto, por exemplo, `lexml-parser-projeto-lei-1.10.14-SNAPSHOT-onejar.jar`, onde `1.10.14-SNAPSHOT-onejar`  é a versão. A sintaxe  geral (qualquer valor de versão) para se executar o programa é

    java -jar target/lexml-parser-projeto-lei-{VERSAO}-onejar.jar [args....]

onde os argumentos dependem da tarefa que deseja desempenhar. No [[Guia rápido]] esses argumentos são melhor descritos.

## Ambiente Windows
...