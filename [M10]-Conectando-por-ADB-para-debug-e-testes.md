Olá parceiro de software Elgin e Bematech,


Você conhece o ADB Android? A sigla significa Android Debug Bridge. Ele é uma poderosa ferramenta para desenvolvedores Android que permite (dentre outras coisas), instalar apps e coletar o logcats para depuração. Você pode descobrir mais sobre essa ferramenta diretamente no portal [Developers Android](https://developer.android.com/studio/command-line/adb?hl=pt-br).  

Nesta documentação iremos mostrar como se conectar ao Mini PDV Android M10 utilizando o ADB.

### Pré Setup:
1. Caso você já tenha um pacote ADB na sua máquina, pode utilizar o já existe ou baixe o nosso pacote de exemplo nesse link:
[ADB.zip](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/files/12704253/ADB.zip)


2. No M10, garanta que já ativou o modo desenvolvedor, tocando 7 vezes em cima da versão de firmware do equipamento:  

O caminho completo é Menu > Configurar > Sobre o telefone > Número da versão.
<br></br>
<br></br>

3. Remova a tampa protetora da porta de debug:
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/909b46f7-fad6-45f5-811f-1ec6dd936402)
<br></br>
<br></br>

4. Conecte a extremidade serial do cabo dedicado de debug na porta de debug do M10 (fotos abaixo). *IMPORTANTE:* Garanta que a parte com as conexões metálicas do cabo esteja virada para a placa e parte plástica virada para o outro lado (fotos abaixo).
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/281be2c8-5a3e-4f27-8e61-8ee703537041)
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/c99039ff-9eb7-4735-9dd0-1b8afef17f2a)
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/d4c86ebf-26c4-45f3-80cd-de139146fd78)
<br></br>
<br></br>

5. Conecte a porta USB ao seu computador. O M10 vai ser reconhecido como dispositivo externo:  
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/33adc9c3-d2d2-478f-8f22-33d50e896f5f)
<br></br>
<br></br>

### Configurando a comunicação ADB

6. Abra o prompt de comando do Windows e navegue até a pasta onde está localizado o seu pacote ADB.
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/75fb74b3-d650-4397-8367-85bf918c47e4)


(Dica Elgin Ninja Developer by Felipe Moreira: Abra a pasta do explorador de arquivos, clique na barra de endereços e digite "cmd". O prompt vai abrir instantâneamente, direto naquele diretório.)  
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/1640659d-d6bc-4bc5-91a9-f3d7bdcb81c6)
<br></br>
<br></br>
7. Confirme se o M10 foi reconhecido utilizando o comando "adb devices". O resultado esperado é que o número de série do M10 seja reconhecido. Deste modo:  
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/72d3231d-1919-4721-b3d7-3295a9d5dea9)
<br></br>
<br></br>

8. Se o passo anterior retornou o número de série, parabéns. Seu M10 está conectado via ADB e pronto para receber os comandos nativos do Android. Se o número de série não foi exibido, tente revisar os passos anteriores para garantir que todos foram executados. Nossa equipe de Integração Tecnológica está aqui para ajudar.  

### Usando o ADB

9. Como teste, vamos fazer a instalação do AppExperience Elgin e a coleta do logcat desse app logo na sequência. Baixe o apk nesse link [Elgin_AppExperience_Java.apk](https://github.com/ElginDeveloperCommunity/PDV_Android_Elgin/blob/master/Exemplos/App_eXperience_Java/Elgin_AppExperience_Java.apk) e copie ele para o mesmo diretório onde está o seu pacote ADB:  
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/91b1cb52-e4f0-44f4-96d7-d4e4aa5b9c05)
<br></br>
<br></br>

10. Para instalar o app, basta utilizar o comando "adb install [nome_do_apk]". Neste caso, o comando será "adb install Elgin_AppExperience_Java.apk". Após alguns segundos, será retornado o status de sucesso ou erro na instalação:  
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/bc8e93ba-87fc-40ad-85dd-51bde4c3a66c)
<br></br>
<br></br>

O ícone do app aparecerá no menu do Android, como de costume:  
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/37739227-deb2-4627-b876-9464a60dab3b)
<br></br>
<br></br>

11. Como segundo teste, vamos extrair o logcat desse do AppExperience. Execute o comando "adb logcat | findstr com.elgin.elginexperience > logcat-AppXpElgin.txt". Caso deseje o logcat completo do M10, execute o comando "adb logcat > logcat-m10.txt". Em seguida, abra o app no seu M10.
<br></br>
De acordo com o comando que você executou, será salvo um arquivo ".txt" com o logcat dentro do diretório onde está o seu pacote ADB:
<br></br>
![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/78883867/fcb2d4e2-0167-4642-bd40-9848245c6a93)
<br></br>
<br></br>

Caso tenha qualquer problema nesse processo, mande uma mensagem para nossa [equipe de homologação](https://elgin.com.br/automacao/developers/suporte-tecnico) e vamos te ajudar no que precisar.
<br></br>

Abraço e até a próxima!  
Comunidade de Desenvolvedores Elgin