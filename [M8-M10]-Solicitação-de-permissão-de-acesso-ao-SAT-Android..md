Olá parceiro de software Elgin e Bematech,


Nesta documentação, iremos mostrar como ajustar a questão dos aplicativos Android nos MiniPDVs M8 e M10 solicitarem permissão para os equipamentos SMART SAT Elgin, s@tGo Bematech (focos desse tutorial) ou qualquer outro dispositivo conectado nas portas USB.

Basicamente, basta fazer o seguinte:

1. No arquivo "manifest.xml" da aplicação, adicione um par de elementos ```<intent-filter>``` e ```<meta-data>``` para o intent android.hardware.usb.action.USB_DEVICE_ATTACHED na sua atividade principal, similar a imagem:  
![M8M10_Manifest](https://user-images.githubusercontent.com/78883867/121723386-d455fe80-cabc-11eb-9009-6000d0108b2a.jpg)

O elemento <meta-data> aponta para um arquivo de recurso XML externo que declara informações de identificação sobre o dispositivo que você quer detectar.
<br><br/>

2. Crie um arquivo de recursos na pasta xml do projeto com as informações referentes ao dispositivo, similar a imagem:  
![M8M10_xml](https://user-images.githubusercontent.com/78883867/121723432-e172ed80-cabc-11eb-9daf-728ec08ad91c.jpg)

  
  
Os dados da imagem acima servem para identificação do SmartSAT, por exemplo.
<br><br/>
Caso queira saber mais sobre o assunto, sugerimos a leitura da documentação oficial do Android, disponível [aqui](https://developer.android.com/guide/topics/connectivity/usb/host). Qualquer dúvida, é só nos chamar!
<br><br/>
<br><br/>

Abraço,  
Comunidade de Desenvolvedores Elgin




