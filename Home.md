## NodeMCU - ESP8266 - Acender Lâmpada com Palmas e MQTT

Larissa Navarro, Barbara Mota Resende e Willian Franca Costa


### Objetivo
O projeto tem o objetivo de trazer comodidade com ênfase as pessoas que possuem mobilidade reduzida. A proposta foi desenvolver um projeto em que acendesse a lâmpada com palmas e com um dispositivo móvel com o auxílio do protocolo MQTT.
![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/foto1.jpeg)

### Metodologia
1. Montamos um esquema elétrico, para conectar a lâmpada com a rede elétrica e o módulo relé fazendo o papel de interruptor;
![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/foto2.jpeg)

2. Utilizamos o arduino uno somente para alimentar o módulo relé e o sensor de som, devido o arduino ser 5v e a NodeMCU ser 3v;

3. Ajustamos a sensibilidade do sensor de som com o auxílio de uma chave de fenda, rode ao sentido anti-horário até o led do sensor apagar, em seguida, bata uma palma e verifique se o led acende com o barulho, se sim, pronto, já está configurado;

4. Simulação da montagem - Protoboard:
![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/protoboard.png)

5. Simulação da montagem - Esquemático:
![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/esquematico.png)

6. [Simulação no TinkerCAD com Sensor de Aproximação](https://www.tinkercad.com/things/an6L1agjQni-projeto-arduino/editel?sharecode=rR72lpfUJwGPeOaz0PvzAcrz9bTcgyxpMjJjAKXTaWI)
![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/tinkercad.jpeg)

7. Fluxograma:

![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/fluxograma_arduino.png)


### Lista de Materiais

1 - Arduino Uno R3;<br/>
2 - NodeMCU ESP8266;<br/>
3 - Módulo Relé;<br/>
4 - Sensor de Som (KY - 038);<br/>
5 - Jumpers macho-macho - macho-fêmea;<br/>
6 - Soquete para lâmpada;<br/>
7 - Lâmpada 110w;<br/>
8 - Fio de cobre;<br/>

Valor médio gasto: R$ 200,00<br/>

### [Código](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/Projeto_lampada.ino)

### Resultados

O projeto consiste em ligar a lâmpada com a palma da mão com o auxílio de um sensor de som (KY – 038) em consonância com o módulo relé que substitui o interruptor e transmite energia à lâmpada e também através de um dispositivo móvel, que foi possível através da utilização do protocolo MQTT, utilizamos o CloudMQTT para criar uma instância e mandar a mensagem “on” ao broker. A programação foi pensada de uma forma que, se ligarmos a lâmpada com a palma da mão, podemos desligar com o dispositivo e vise e versa.
O principal problema foi na configuração do sensor de som, que por padrão, assim que conectado ao Arduino via cabo USB na máquina, já vem ativado e muito sensível, ou seja, só pelo fato de respirar, um som é detectável, a lâmpada não apagava de forma nenhuma. Para configurá-lo é necessário rodar no sentido anti-horário o ajuste de sensibilidade, até o LED do sensor apagar, logo, se houver algum barulho (semelhante a de uma palma) e acender, o sensor está configurado corretamente.

### Conclusão

O objetivo proposto foi alcançado com sucesso. A vantagem de utilizá-lo é a comodidade, não é necessário levantar-se do sofá ou da mesa de jantar para ligar o interruptor por exemplo, isso foi pensado em ênfase para pessoas com mobilidade reduzida.
Porém, podemos ver que possui uma desvantagem, por exemplo, numa festa de aniversário, esse tipo de sistema se torna inviável, dependendo da situação, acreditamos para melhorias do escopo seria trocar o sensor de som por um sensor de aproximação, logo, não teria esse tipo de desconforto e traria benefícios da mesma forma.
Não foi possível fazer uma simulação no Tinkercad com o sensor de som, devido não ter o sensor na biblioteca deles, então, na simulação foi utilizado um sensor de aproximação.

### [Youtube](https://youtu.be/AsnAcQ-Gx_c)

### Fonte

1.[FilipeFlop](https://www.filipeflop.com/blog/sensor-de-som-acender-luz-palmas/)<br/>
2.[CloudMQTT Documentação](https://www.cloudmqtt.com/docs/index.html)<br/>
3.[ESP8266 com MQTT controlando lâmpada ligada em outro ESP - Infortrônica para Zumbis](https://www.youtube.com/watch?v=oX4ttJEULmA&t=511s)<br/>
4.[Ligando lampada através da internet com esp32 e mqtt - TI Trocando Idéias](https://www.youtube.com/watch?v=BsDtD-NvtLU&t=762s)<br/>



























***
