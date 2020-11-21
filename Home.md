## NodeMCU - ESP8266 - Acender Lâmpada com Palmas e MQTT

Larissa Navarro, Barbara Mota Resende e Willian Franca Costa


### Objetivo:
O projeto tem o objetivo de trazer comodidade com ênfase as pessoas que possuem mobilidade reduzida. A proposta foi desenvolver um projeto em que acendesse a lâmpada com palmas e com um dispositivo móvel com o auxílio do protocolo MQTT.
![](https://github.com/lalanavarro/NodeMCU-ESP8266---Acender-lampada-com-palmas-e-MQTT/blob/main/foto1.jpeg)

### Metodologia:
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
### Lista de Materiais:
1 - Arduino Uno R3;<br/>
2 - NodeMCU ESP8266;<br/>
3 - Módulo Relé;<br/>
4 - Sensor de Som (KY - 038);<br/>
5 - Jumpers macho-macho - macho-fêmea;<br/>
6 - Soquete para lâmpada;<br/>
7 - Lâmpada 110w;<br/>
8 - Fio de cobre;<br/>

Valor médio gasto: R$ 200,00<br/>

### Código:

#include <ESP8266WiFi.h>
#include <PubSubClient.h>
 
const char* ssid = "******"; //nome do wifi
const char* password =  "*******"; //senha do wifi
const char* mqttServer = "hairdresser.cloudmqtt.com"; //disponibilizado pelo CloudMQTT
const int mqttPort =  15501; //disponibilizado pelo CloudMQTT
const char* mqttUser = "lcflwrnr"; //disponibilizado pelo CloudMQTT
const char* mqttPassword = "TsfavFov39nP"; //disponibilizado pelo CloudMQTT
const char* mqttTopicSub ="lampada";   //O tópico você pode escolher o que colocar.

#define psom    5 //sensor de som
#define prele    4 //módulo relé
boolean rele = HIGH;

WiFiClient espClient;
PubSubClient client(espClient);

 
 
void setup() {
 
  Serial.begin(115200);
  pinMode(psom, INPUT); //Coloca o pino do sensor de som como entrada
  pinMode(prele, OUTPUT); //Coloca o pino do módulo relé como saída
  digitalWrite(prele, rele);
  
  WiFi.begin(ssid, password);
 
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    #ifdef DEBUG
    Serial.println("Conectando ao WiFi..");
    #endif
  }
  #ifdef DEBUG
  Serial.println("Conectado na rede WiFi");
  #endif
 
  client.setServer(mqttServer, mqttPort);
  client.setCallback(callback);
 
  while (!client.connected()) {
    #ifdef DEBUG
    Serial.println("Conectando ao Broker MQTT...");
    #endif
 
    if (client.connect("ESP32Client", mqttUser, mqttPassword )) {
      #ifdef DEBUG
      Serial.println("Conectado");  
      #endif
 
    } else {
      #ifdef DEBUG 
      Serial.print("falha estado  ");
      Serial.print(client.state());
      #endif
      delay(2000);
 
    }
  }

  //subscreve no tópico
  client.subscribe(mqttTopicSub);
 
}
 
void callback(char* topic, byte* payload, unsigned int length) {

  //armazena msg recebida em uma sring
  payload[length] = '\0';
  String strMSG = String((char*)payload);

  #ifdef DEBUG
  Serial.print("Mensagem chegou do tópico: ");
  Serial.println(topic);
  Serial.print("Mensagem:");
  Serial.print(strMSG);
  Serial.println();
  Serial.println("-----------------------");
  #endif

  //aciona saída conforme msg recebida 
  if (strMSG == "on"){ 
     rele = !rele; //muda o estado do relé
     digitalWrite(prele, rele);   //coloca como saída
  }
  
}

//função pra reconectar ao servido MQTT
void reconect() {
  //Enquanto estiver desconectado
  while (!client.connected()) {
    #ifdef DEBUG
    Serial.print("Tentando conectar ao servidor MQTT");
    #endif
     
    bool conectado = strlen(mqttUser) > 0 ?
                     client.connect("ESP32Client", mqttUser, mqttPassword) :
                     client.connect("ESP32Client");

    if(conectado) {
      #ifdef DEBUG
      Serial.println("Conectado!");
      #endif
      //subscreve no tópico
      client.subscribe(mqttTopicSub, 1); //nivel de qualidade: QoS 1
    } else {
      #ifdef DEBUG
      Serial.println("Falha durante a conexão.Code: ");
      Serial.println( String(client.state()).c_str());
      Serial.println("Tentando novamente em 10 s");
      #endif
      //Aguarda 10 segundos 
      delay(10000);
    }
  }
}
 
void loop() { //principal
  int s = digitalRead(psom); //Verifica se a saida do sensor esta ativa
   if(s){ // Se houver captura de som
    rele = !rele; //muda o estado do relé, se estiver acessa devido ao mqtt, com a palma da mão ele apaga, vice e versa.
    digitalWrite(prele, rele); // Manda o valor da variavel para o rele
    delay(1000); // 
   }
  if (!client.connected()) {
    reconect();
  }
  client.loop();
}

###Resultados

O projeto consiste em ligar a lâmpada com a palma da mão com o auxílio de um sensor de som (KY – 038) em consonância com o módulo relé que substitui o interruptor e transmite energia à lâmpada e também através de um dispositivo móvel, que foi possível através da utilização do protocolo MQTT, utilizamos o CloudMQTT para criar uma instância e mandar a mensagem “on” ao broker. A programação foi pensada de uma forma que, se ligarmos a lâmpada com a palma da mão, podemos desligar com o dispositivo e vise e versa.
O principal problema foi na configuração do sensor de som, que por padrão, assim que conectado ao Arduino via cabo USB na máquina, já vem ativado e muito sensível, ou seja, só pelo fato de respirar, um som é detectável, a lâmpada não apagava de forma nenhuma. Para configurá-lo é necessário rodar no sentido anti-horário o ajuste de sensibilidade, até o LED do sensor apagar, logo, se houver algum barulho (semelhante a de uma palma) e acender, o sensor está configurado corretamente.

###Conclusão

O objetivo proposto foi alcançado com sucesso. A vantagem de utilizá-lo é a comodidade, não é necessário levantar-se do sofá ou da mesa de jantar para ligar o interruptor por exemplo, isso foi pensado em ênfase para pessoas com mobilidade reduzida.
Porém, podemos ver que possui uma desvantagem, por exemplo, numa festa de aniversário, esse tipo de sistema se torna inviável, dependendo da situação, acreditamos para melhorias do escopo seria trocar o sensor de som por um sensor de aproximação, logo, não teria esse tipo de desconforto e traria benefícios da mesma forma.
Não foi possível fazer uma simulação no Tinkercad com o sensor de som, devido não ter o sensor na biblioteca deles, então, na simulação foi utilizado um sensor de aproximação.

[Youtube](https://youtu.be/AsnAcQ-Gx_c)

### Fonte:

1 - [FilipeFlop](https://www.filipeflop.com/blog/sensor-de-som-acender-luz-palmas/)
2 - [CloudMQTT Documentação](https://www.cloudmqtt.com/docs/index.html)
3 - [ESP8266 com MQTT controlando lâmpada ligada em outro ESP - Infortrônica para Zumbis](https://www.youtube.com/watch?v=oX4ttJEULmA&t=511s)
4 - [Ligando lampada através da internet com esp32 e mqtt - TI Trocando Idéias](https://www.youtube.com/watch?v=BsDtD-NvtLU&t=762s)


























