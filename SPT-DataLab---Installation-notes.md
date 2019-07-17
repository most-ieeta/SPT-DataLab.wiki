**This page contains instructions on how to install SPT-DataLab and will be updated as new libraries are necessary or the project structure changes.**

- **IMPORTANT**! The Maven project SPT_DataLab contains various modules, including the app module, wich contains the ui and interpolation methods to run via command line. It must be compiled with:
mvn clean:clean resources:resources compiler:compile jar:jar install:install -DskipTest:true

After building the project, if there are still errors (such app module not finding a dependency) try the following:
* io module has a subproject called io-common. Directly clean and build this module, and clean and build io module, then app module
* directly clean and build app module

Poderá depois também ser necessário fazer clean and build do moulo da app (para gerar todos os jars corretamente)
TODO -> (Rever pom do parent de modo a que estas correçoes nao sejam necessárias de se fazer manualmente)

- o projeto precisa de ser executado num JDK de 32 bits e com os DLL's na pasta bin dentro do diretorio do JDK usado
- Os dll's da libraria em C++ sao colocados em C:\Program Files (x86)\Java\jdk1.8.0_144\bin (ou outro jdk de 32 bits)
-------------------------------Isto é um relatório ordenado do trabalho feito, os pontos em baixo indicam o que foi feito
mais recentemente ---------------------------------------------------------------

-> Ao executar projeto pelo .jar dentro da pasta target no modulo App: colocar todos os dll's na pasta target.
Para ficar mais organizado, pode-se criar uma pasta com todos os dll's de modo a ficar mais organizado, mas deve-se
entrar na linha de comandos para chamar o .jar.

---->Instalar livraria McKenney
necessário primeiro instalar python 2.7 e pip: https://www.python.org/downloads/release/python-2716/
Documentaçao para instalar:
https://pypi.org/project/pyspatiotemporalgeom/
Download:
https://bitbucket.org/marmcke/pyspatiotemporalgeom/downloads/
Necessário instalar versão mais recente da livraria mckeney, poderá nao funcionar com pip. Solução:
Download da biblioteca mais recente e colocar dentro do diretório de instalação do python em: Lib\site-packages
pip install geomet (livraria que facilita a conversão do output do McKenney para wkt)