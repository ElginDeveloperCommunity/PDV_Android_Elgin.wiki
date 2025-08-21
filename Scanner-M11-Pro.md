# Exemplo de Uso do Scanner Elgin E1

``` java
import com.elgin.e1.Scanner.Scanner;

Scanner.OnScanListener scanListener = new Scanner.OnScanListener() {
    @Override
    public void onScanResult(String result) {
        // Aqui você recebe o resultado do scanner
        Log.i("RETORNO LISTENER SCANNER: ", result);
    }
};

// Inicialização do scanner com os objetos necessários
Scanner.init(this, scanListener);

// Inicia o scanner
Scanner.iniciaScanner();
```

## Explicação

-   **Scanner.OnScanListener**: Interface para capturar o resultado da
    leitura do código de barras.\
-   **onScanResult(String result)**: Método chamado quando um código é
    lido.\
-   **Scanner.init(this, scanListener)**: Inicializa o scanner passando
    o contexto e o listener.\
-   **Scanner.iniciaScanner()**: Inicia efetivamente o processo de
    leitura do scanner.
