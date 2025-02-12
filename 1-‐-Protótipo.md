Nesta wiki deve ser explicado como foi feito o processo de montagem do protótipo, com imagens mostrando o protótipo final.

# Integrantes
* Ágata Brazão
* Juan Veiga

# Imagem do Protótipo
<img src="https://github.com/biankavm/DevTitans-HandsOnFinal-Infravermelho/blob/main/Imagens/Imagens%20Projeto/Prototipo_final.jpeg" alt="Visão final do protótipo" width="500">


# Montagem
Baseamos a montagem da seguinte forma:

**Módulo Receptor Infravermelho KY-022:**
* 4 jumper macho-macho
* 1 resistor 330Ω

**Módulo Emissor Infravermelho KY-005:**
* 3 jumper macho-macho

**Inicialmente**, foram definidos os pinos:
* Receptor: GPIO2 
* Emissor: GPIO4

Porém, o GPIO2 conflita em prioridade com botão de BOOT. Também, ao integrar o receiver.ino com o sender.ino, o emissor estava conflitando com o receptor na inicialização, não permitindo a captura.

**Pinos definidos:**
* Receptor: GPIO15 
* Emissor: GPIO18

Dessa forma, o código funcionou como esperado.


# Firmware: smartInfrared.ino
## Configurações
* Arduino-ide_nightly-20241212_Linux_64bit
* IRremote 4.4.1

# Experimentos

Tentamos replicar o projeto [Projeto emissor/receptor infravermelho – Arduino by Fabricio Risseto](http://www.fabriciorissetto.com/blog/arduino-emissor-receptor/) para iniciarmos de uma forma mais consistente. Porém, náo foi possível concluir ao enfrentarmos problemas de versionamento. Ao tentar executar o código, obtivemos problemas desde a compilação. Foi identificado que a versão da biblioteca era bem antiga e, mesmo após os [ajustes para a versão mais atual](https://github.com/Arduino-IRremote/Arduino-IRremote#converting-your-2x-program-to-the-4x-version) e conseguir compilar, tivemos problemas na execução. 

O funcionamento correto da biblioteca depende bastante da versão usada do Arduino IDE. Como no site do projeto de Fabricio não há indicação da versão do Arduino IDE, decidimos desistir da replicação. Em vez disso, estudamos a lógica que ele utilizou para iniciarmos o nosso firmware.

## Outros projetos que nos baseamos
* [Wokwi - IR-Remote](https://wokwi.com/projects/378054245329576961)

