Wiki do *lexml-parser-projeto-lei*.  

## Mensagem da comunidade externa

Estamos procurando gente interessada em testar e avaliar o `lexml-parser-projeto-lei`. Metas sugeridas:

1. **Guia de instalacao** (para *dummies*!).

2. Consolidar com testes e **Guia de testes**, como por exemplo a primeira amostra em https://github.com/laurocesar/lexml-parser-microtest

3. (trabalho da comunidade externa) Levantamento das iniciativas similares e comparativo 

-----

## Guia de instalação
Guia para *dummies*. Mesmo não sabendo nada de Java e Scala, a comunidade externa pode instalar, testar, etc. para se capacitar a opiniar e eventualmente até oferecer dicas de melhora nos algoritmos. Scala é simples e amigável: desde que seja possível rodar e testar amigavelmente.

### Introdução geral
Apesar de ser um projeto Scala e o [site Scala sugerir outra coisa](https://scala-lang.org/download/), a compilação deste projeto deve ser feita com o Apache Maven, conforme [Scala-lang/tutorials/scala-with-maven](https://docs.scala-lang.org/tutorials/scala-with-maven.html).

### Ambiente Debian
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
    mvn install -nsu

Pode-se rodar teste básico com 

    mvn test

Resta agora saber **como roda (?)** o projeto, e se tem algum exemplo real e ver os resultados.
.....

### Ambiente Windows
...