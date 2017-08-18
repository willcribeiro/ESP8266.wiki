# **Introdução**
Este tutorial apresenta como _flashar_ o ESP8266 com Micropython, para poder programar a placa ESP utilizando a linguagem Python.

# **Arquivos base**
* Inicialmente, instale o [Python](http://www.python.org.br) em seu computador para poder executar alguns dos códigos que usaremos neste tutorial. (Obs.: Não esqueça que adicionar ao Path na instalação )
* Fazer o download da ferramenta [Esptool](https://github.com/themadinventor/esptool/)
* Fazer o download do .bin  do firmware [MicroPython](http://micropython.org/download#esp8266), recomendo baixar a versão do firmware mais estável se está começando agora com o MicroPython. Para usuários mais experientes e que gostariam de companhar de perto as novas atualizações e testar os novos recursos, sinta-se livre para utilizar a versão de compilações diárias.

# **Instalação**
Baixe o Esptool para uma pasta e faça a extração do arquivo. Após a extração, abra a pasta onde foi extraído o Esptool por meio do terminal (Ver imagem de exemplo de como acessar pasta pelo terminal).

*Colocar imagem*

Dentro da pasta por meio do terminal, iremos deletar o firmware que possa está no ESP,  para podermos colocar o MicroPython. Insira o seguinte trecho no terminal: 

_python esptool.py --port **/dev/ttyUSB0** erase_flash_

Substitua a parte destacada em negrito pela porta USB onde está conectado o ESP, como ilustrado na imagem a seguir.

**Imagem**

Obs.: Para visualizar a porta onde está conectado o ESP utilize de ferramentas como o gerenciamento de dispositivos do Windows

Feito isso, extraia o arquivo MicroPython que você baixou,  para a mesma pasta do esptool, onde o .bin foi extraído. No terminal, execute um dos comandos a seguir( Lembre-se de substituir a parte em negrito pela sua porta USB onde o ESP está conectado e substitua a segunda parte destacado pelo nome da sua versão que foi baixado) Segue imagem ilustrando o procedimento.

_python esptool.py --port **/dev/ttyUSB0** --baud 460800 write_flash --flash_size=detect 0 **esp8266-20161017-v1.8.5.bin**_ 
ou
_python esptool.py --port **/dev/ttyUSB0** --baud 460800 write_flash --flash_size=detect -fm dio 0 **esp8266-20161017-v1.8.5.bin**_

**Imagem**
Pronto, se conseguiu executar todos os códigos sem erros até agora, então tudo indica que seu ESP já esteja flashado com o MicroPython. Para testar se está funcionando perfeitamente, siga para a Wiki onde ensino como conectar-se ao ESP e executar códigos nele. 

Qualquer Duvida sobre este tutorial, entre em contato que tentarei sanar suas duvidas :) 

# **Referias **
* Tutorial Base : http://docs.micropython.org/en/latest/esp8266/esp8266/tutorial/intro.html
* Esptool : https://github.com/themadinventor/esptool/
* MicroPython : http://micropython.org/download#esp8266
* Python : http://www.python.org.br

