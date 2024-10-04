# Teste o Modo Kiosk

Para testar o Modo Kiosk, siga os seguintes passos:

1. é necessário que o Firmware do seu M10 esteja atualizado para o suporte ao Modo Kiosk. Clique [aqui](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/wiki/Modo-Kiosk#atualizar-firmware-com-suporte-ao-modo-kiosk) e siga o passo a passo de atualização do firmware.

2. Agora que você atualizou o firmware do seu M10, você já está apto para testar o Modo Kiosk com o nosso [AppExperience](https://play.google.com/store/apps/details?id=com.elgin.flutter_m8). Clique [aqui](https://play.google.com/store/apps/details?id=com.elgin.flutter_m8) e baixe da playstore no seu M10. 

3. Com o aplicativo instalado, agora é hora de ver o *Modo Kiosk* funcionando! Abra o AppExperience e selecione a opção `Modo Kiosk`. Agora ao clicar nas opções você já poderá ver os efeitos das funções descritas na nossa [documentação](https://elgindevelopercommunity.github.io/group__ma7.html).

4. Agora você já está pronto para `<>codar</>`!
Com a nossa [documentação](https://elgindevelopercommunity.github.io/group__ma7.html) e com o [aplicativo exemplo AppExperience](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/tree/master/Exemplos/App_eXperience_Flutter) para você usar como referência do uso das funções, você já pode aplicar no seu projeto essa nova funcionalidade.

## Atualizar Firmware com suporte ao Modo Kiosk

Para que seja possível utilizar o Modo Kiosk no M10 é requisito ter a versão de firmware do M10 1.1.0 ou maior.

Para atualizar siga um dos seguintes 2 métodos:

### Método 1

1. Anote o Número de Série do seu M10 que está na etiqueta na parte inferior do equipamento.
<br>
<img src='https://user-images.githubusercontent.com/78883867/215883989-0fb2afd3-2041-4dd8-877e-da15f535b6be.jpg' width='500px' />
<br>
<br>

2. Em seguida, entre em contato com a Equipe de Suporte Elgin por meio do [grupo de WhatsApp](https://chat.whatsapp.com/Dx3ktBdDPL8DfdkVNk0Ogl) e envie o Número de Série do seu M10, a equipe irá fazer a atualização a distância e te avisar quando estiver pronto.


3. Vá para o tópico [Documentação Modo Kiosk](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/wiki/Modo-Kiosk#documenta%C3%A7%C3%A3o-modo-kiosk) e comece a usar o Modo Kiosk no M10 nos seus projetos.

Qualquer dúvida, mande uma mensagem para a [Equipe de Homologação](https://elgin.com.br/automacao/developers/suporte-tecnico) e vamos te ajudar!


### Método 2

1. Faça o download [desse arquivo do firmware do M10](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/blob/master/Firmware/B2381_A1_ELGIN_V1.1.0_20221229-OTA.zip) na pasta `Downloads` do seu M10.
2. Desligue o M10 e depois o ligue pressionando o botão **power** e **vol+** para acessar o boot do aparelho
3. Usando apenas o botão **vol+** navegue até a opção **[Recovery]** e entre nessa opção com o botão **vol-**
<img src='https://user-images.githubusercontent.com/78883867/215530256-ea66158f-ad15-4a72-b114-60370260bfd4.jpg' width='300px' />

4. Com os botões **vol+** e **vol-** navegue até a opção `_apply update from SD card_` e entre nesta opção com o botão **power** e aguarde até que a próxima página seja carregada
<img src='https://user-images.githubusercontent.com/78883867/215531014-2c0fabdb-d6fb-47d6-8400-1c6401714339.jpg' width='300px' height='450px' />

5. Va até o diretório ` >> media >> 0 >> Download` e selecione o arquivo que baixamos no primeiro passo.
<img src='https://user-images.githubusercontent.com/78883867/215531208-e14fbe7c-2e0d-474b-a2b5-38773a378d68.jpg' width='300px' height='450px' />

6. Aguarde o processo terminar...
<img src='https://user-images.githubusercontent.com/78883867/215533852-2fcd0461-674e-445e-9f9f-0fea9fa9b153.jpg' width='300px' height='450px' />

7. Depois disso, navegue até a opção **[Reboot system now]** e aguarde o M10 reiniciar.
<img src='https://user-images.githubusercontent.com/78883867/215533583-3cdf0fd7-e9cb-4b9e-ae08-317daaf271ad.jpg' width='300px' height='450px' />

# Documentação Modo Kiosk
Acesse a documentação [aqui](https://elgindevelopercommunity.github.io/group__ma7.html).

Antes de usar as funções para habilitar o modo kiosk, na interface do M10 aparecem a barra de navegação na direita e a barra de status na parte superior.
<br>
<img src='https://user-images.githubusercontent.com/78883867/215575957-e79e862f-e2d2-4219-8de0-c10b8e9a8ec9.jpg' width='600px' />

Após chamar as funções descritas na [documentação](https://elgindevelopercommunity.github.io/group__ma7.html), desabilitando a barra de navegação e a barra de status o M10 terá a seguinte aparência:
<br>
<img src='https://user-images.githubusercontent.com/78883867/215576202-6fea40cd-ef9a-4098-bfdf-d364b7b54a17.jpg' width='600px' />


# Exemplo Modo Kiosk

Abaixo está o arquivo zipado que contém o apk para que você possa instalar no seu M10 e já testar essas novas funcionalidades! Único requisito é ter atualizado o firmware conforme explicado acima.<br>
[APK Exemplo-M10-Modo-Kiosk.zip](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/files/10522393/Exemplo-M10-Modo-Kiosk.zip)

A seguir também o código fonte desse exemplo para que você possa usar de referência para implementar essa funcionalidade no seu projeto:<br>
[Fonte Exemplo-M10-Modo-Kiosk.zip](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/files/10522385/Exemplo-M10-Modo-Kiosk.zip)
