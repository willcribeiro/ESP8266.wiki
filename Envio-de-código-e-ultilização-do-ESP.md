##  **Introdução** 
Este tutorial têm como objetivo exemplificar a utilização e a programação da placa ESP com o Micropython. 

## **Arquivos base**

* Inicialmente, instale a ferramenta [AMPY](https://learn.adafruit.com/micropython-basics-load-files-and-run-code/install-ampy) , que será bastânte utilizado.
* Instale a IDE de sua preferência, neste tutorial irei utilizar a IDE [Visual Code](https://code.visualstudio.com/), visto que a mesma tem um ótimo suporte integrado ao terminal, ao qual iremos utilizar para o envio do código a placa.

## **Piscar um LED**

Inicialmente, será necessário criar um novo arquivo no VIsual Code ( a partir de agora, irei me referir ao programa apenas por Code), ao salvar o arquivo salve  com a extensão **.py** . Como exemplo inicial,  iremos fazer um LED piscar, utilizando o ESP. Como materiais será necessário um **ESP, uma protoboard, 2 jumps, 1 led e um resistor**

Monte o circuito como exemplificado na imagem a baixo. Repare que no exemplo, está sendo utilizada a porta D0 do ESP, que é equivalente a pinagem 16.  

Figura

A pinagem marcada no ESP é um pouca diferente da que deve ser setada no programa. A imagem abaixo mostra a pinagem no ESP e a equivalência para o programa.

<a href="https://ibb.co/m0jNok"><img src="https://preview.ibb.co/bM28Tk/esp8266_node_mcu_pinout.png" alt="esp8266_node_mcu_pinout" border="0"></a>

Copie o [codigo de exemplo](https://github.com/willcribeiro/ESP8266/blob/master/TesteBlink.py) no arquivo do Code e salve o arquivo no local de sua preferência. Não esqueça de salvar com a extensão  `.py `.

Abra o terminal no Code e acesse o local onde está salvo seu código.  Conecte o ESP ao computador pelo cabo e execute o seguinte comando via terminal, lembrando de substituir a parte em negrito por, respectivamente,  a porta USB que seu ESP está conectada e o nome que você deu ao arquivo.

`ampy -p /dev/tty**USB0**  run** NomeDoArquivo.py**`

Feito isso, você acaba de enviar o código que você escreveu para o ESP, se não houve nenhum erro de montagem ou no código, o seu LED deverá estar piscando.





