Para uma melhor performance do seu aplicativo com os novos equipamentos, você precisará recompilar a aplicação com a nova biblioteca, e adicionar apenas 2 dependências, conforme mostraremos abaixo.

1 - Para compatibilizar o seu aplicativo com os novos dispositivos Android (linha POS GO),Baixe a nova biblioteca [clicando aqui!][(https://drive.google.com/file/d/1tQkUJL6PsQ5eOXpIBmbqb-CdMK0qBAVg/view?usp=sharing)](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/tree/master/Bibliotecas)

2 - No seu código, abra o arquivo 'Build.gradle' 

3 - Adicione as dependências abaixo (No exemplo abaixo, utilizamos a linguagem Java)

`implementation("io.reactivex.rxjava2:rxandroid:2.0.1")`

`implementation("io.reactivex.rxjava2:rxjava:2.1.8")`

![image](https://github.com/ElginDeveloperCommunity/PDV_Android_M8_M10/assets/19579349/ca3f054f-c0e3-49e3-a9e0-8255e9784667)

"Atenção! Caso queira deixar o aplicativo compatível também com os modelos M8/M10, não remova a biblioteca "minipdvm8", apenas adicione a nova conforme fizemos no print acima."