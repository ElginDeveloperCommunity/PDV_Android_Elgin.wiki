# Documentação da Biblioteca E1_Display M11

## Visão Geral

A biblioteca `E1_Display` da Elgin é utilizada para controlar displays externos em dispositivos Android, especialmente o modelo M11. Esta biblioteca permite exibir textos, imagens, QR codes e controlar configurações do display.

## Configuração Inicial

### Importação
```java
import com.elgin.e1.Display.E1_Display;
```

### Inicialização
```java
E1_Display.init(this, E1_Display.DisplayDevices.M11);
```

**Parâmetros:**
- `Context`: Contexto da aplicação (geralmente `this` na Activity)
- `DisplayDevices`: Modelo do display (ex: `E1_Display.DisplayDevices.M11`)

### Permissões Necessárias
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

## Métodos Disponíveis

### 1. SetModoInvertido()
Inverte as cores do display (preto/branco).

```java
int retorno = E1_Display.SetModoInvertido(1);
```

**Parâmetros:**
- `int modo`:
  - `1` = Ativar modo invertido
  - `0` = Desativar modo invertido

**Retorno:**
- `int`: Código de retorno da operação

**Exemplo:**
```java
public void invertDisplay(View view) {
    int resultado = E1_Display.SetModoInvertido(1);
    if (resultado == 0) {
        Toast.makeText(this, "Display invertido com sucesso", Toast.LENGTH_SHORT).show();
    }
}
```

---

### 2. ApresentaImagemDisplay() - Por Caminho
Exibe uma imagem no display através do caminho do arquivo.

```java
int retorno = E1_Display.ApresentaImagemDisplay("/storage/emulated/0/Download/image.png");
```

**Parâmetros:**
- `String caminho`: Caminho completo para o arquivo de imagem

**Retorno:**
- `int`: Código de retorno da operação

**Exemplo:**
```java
public void showImageFromPath(View view) {
    String imagePath = "/storage/emulated/0/Download/logo.png";
    int resultado = E1_Display.ApresentaImagemDisplay(imagePath);

    Log.i("Display", "Resultado exibição imagem: " + resultado);
}
```

---

### 3. ApresentaImagemDisplay() - Por Bitmap
Exibe uma imagem no display através de um objeto Bitmap.

```java
E1_Display.ApresentaImagemDisplay(bitmap);
```

**Parâmetros:**
- `Bitmap bitmap`: Objeto Bitmap da imagem

**Exemplo:**
```java
public void showImageFromBitmap(View view) {
    Bitmap bitmap = getBitmapFromAssets("logo.png");
    if (bitmap != null) {
        E1_Display.ApresentaImagemDisplay(bitmap);
        Log.i("Display", "Imagem exibida via Bitmap");
    }
}

// Método auxiliar para criar Bitmap redimensionado
public Bitmap getBitmap(String path) {
    File image = new File(Environment.getExternalStorageDirectory(), path);
    Bitmap originalBitmap = BitmapFactory.decodeFile(image.getPath());

    if (originalBitmap != null) {
        // Redimensiona para 320x240 (resolução do display M11)
        return Bitmap.createScaledBitmap(originalBitmap, 320, 240, true);
    }
    return null;
}
```

---

### 4. ApresentaQrCode()
Gera e exibe um QR Code no display.

```java
int retorno = E1_Display.ApresentaQrCode(dados, tamanho, posX, posY);
```

**Parâmetros:**
- `String dados`: Dados a serem codificados no QR Code
- `int tamanho`: Tamanho do QR Code em pixels
- `int posX`: Posição X no display
- `int posY`: Posição Y no display

**Retorno:**
- `int`: Código de retorno da operação

**Exemplo:**
```java
public void showQRCode(View view) {
    String dados = "https://www.elgin.com.br";
    int resultado = E1_Display.ApresentaQrCode(dados, 150, 0, 0);

    Log.i("Display", "QR Code gerado: " + resultado);
}

// Exemplo com dados mais complexos
public void showNFCeQRCode(View view) {
    String nfceData = "35141146377222003730599000004630001158179941";
    int resultado = E1_Display.ApresentaQrCode(nfceData, 200, 10, 10);

    if (resultado == 0) {
        Toast.makeText(this, "QR Code NFCe exibido", Toast.LENGTH_SHORT).show();
    }
}
```

---

### 5. ApresentaTexto()
Exibe texto no display com posicionamento.

```java
E1_Display.ApresentaTexto(texto, tamanho, posY, posX);
```

**Parâmetros:**
- `String texto`: Texto a ser exibido
- `int tamanho`: Tamanho da fonte
- `int posY`: Posição Y no display (vertical)
- `int posX`: Posição X no display (horizontal)

**Exemplo:**
```java
public void showText(View view) {
    String texto = "BEM-VINDO";
    E1_Display.ApresentaTexto(texto, 12, 1, 1);

    Log.i("Display", "Texto exibido no display");
}

// Exemplo com diferentes posições
public void showPositionedText(View view) {
    // Título no topo
    E1_Display.ApresentaTexto("PEDIDO #123", 14, 0, 10);
}
```

---

### 6. CarregaImagemDisplay() - Por Bitmap
Carrega uma imagem colorida no display M11 via Bitmap. Diferente de `ApresentaImagemDisplay`, este método suporta imagens coloridas e é ideal para definir uma **imagem estática padrão** (ex: logo da empresa).

> ⚠️ **Atenção:** Imagens coloridas levam entre 30 segundos e 1 minuto para carregar. Use este método apenas para imagens que permanecerão estáticas por longos períodos, como uma tela de boas-vindas ou logo institucional.

```java
int retorno = E1_Display.CarregaImagemDisplay(bitmap);
```

**Parâmetros:**
- `Bitmap bitmap`: Objeto Bitmap da imagem colorida

**Retorno:**
- `int`: Código de retorno da operação (`0` = sucesso)

**Exemplo:**
```java
public void carregarLogoColorido(View view) {
    Bitmap logo = BitmapFactory.decodeResource(getResources(), R.drawable.logo_empresa);

    if (logo != null) {
        // Redimensionar para o display M11 (320x240)
        Bitmap logoRedimensionado = Bitmap.createScaledBitmap(logo, 320, 240, true);

        int resultado = E1_Display.CarregaImagemDisplay(logoRedimensionado);

        if (resultado == 0) {
            Log.i("Display", "Logo colorido carregado com sucesso");
        } else {
            Log.e("Display", "Erro ao carregar logo: " + resultado);
        }
    }
}
```

---

### 7. CarregaImagemDisplay() - Por Caminho
Carrega uma imagem colorida no display M11 via caminho do arquivo.

> ⚠️ **Atenção:** Assim como a sobrecarga por Bitmap, o carregamento de imagens coloridas pode levar entre 30 segundos e 1 minuto. Planeje a UX da aplicação para não bloquear o fluxo do usuário durante esse período.

```java
int retorno = E1_Display.CarregaImagemDisplay(fileName);
```

**Parâmetros:**
- `String fileName`: Caminho completo para o arquivo de imagem

**Retorno:**
- `int`: Código de retorno da operação (`0` = sucesso)

**Exemplo:**
```java
public void carregarLogoDoArquivo(View view) {
    String caminho = "/storage/emulated/0/Download/logo_empresa.png";

    int resultado = E1_Display.CarregaImagemDisplay(caminho);

    if (resultado == 0) {
        Log.i("Display", "Imagem colorida carregada com sucesso");
    } else {
        Log.e("Display", "Erro ao carregar imagem: " + resultado);
    }
}
```

---

### Comparativo: `ApresentaImagemDisplay` vs `CarregaImagemDisplay`

| Característica | `ApresentaImagemDisplay` | `CarregaImagemDisplay` |
|---|---|---|
| Tipo de imagem | Preto e branco | Colorida |
| Velocidade | Instantânea | 30s a 1 minuto |
| Uso ideal | Conteúdo dinâmico (QR, textos) | Logo / imagem estática padrão |
| Sobrecargas | `Bitmap`, `String` | `Bitmap`, `String` |

---

## Exemplos Práticos

### Exemplo Completo - Activity com Display
```java
public class DisplayActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_display);

        // Inicializar o display
        E1_Display.init(this, E1_Display.DisplayDevices.M11);
    }

    public void exibirQRCodePagamento(View view) {
        String pixCode = "00020126580014BR.GOV.BCB.PIX0136123e4567-e12b-12d1-a456-426614174000";
        E1_Display.ApresentaQrCode(pixCode, 180, 20, 20);
    }

    public void limparDisplay(View view) {
        // Exibir uma imagem vazia ou texto vazio para "limpar"
        E1_Display.ApresentaTexto("", 1, 0, 0);
    }
}
```

---

### Exemplo - Tela de Boas-vindas Colorida

O caso de uso principal do `CarregaImagemDisplay` é exibir um logo colorido durante a inicialização do app, enquanto o operador ainda não iniciou uma operação:

```java
public class DisplayActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_display);

        E1_Display.init(this, E1_Display.DisplayDevices.M11);

        // Carrega o logo colorido em background para não travar a UI
        // O carregamento pode levar até 1 minuto
        new Thread(() -> {
            String caminhoLogo = "/storage/emulated/0/Download/logo_empresa.png";
            int resultado = E1_Display.CarregaImagemDisplay(caminhoLogo);

            runOnUiThread(() -> {
                if (resultado == 0) {
                    Log.i("Display", "Logo colorido exibido no display");
                } else {
                    Log.e("Display", "Falha ao carregar logo colorido: " + resultado);
                    // Fallback: exibe texto simples (instantâneo)
                    E1_Display.ApresentaTexto("BEM-VINDO", 14, 1, 1);
                }
            });
        }).start();
    }
}
```

---

### Exemplo - Gerenciamento de Arquivos de Imagem
```java
public class ImageHelper {

    public static Bitmap loadAndResizeImage(String fileName) {
        String path = Environment.getExternalStorageDirectory() + "/Download/" + fileName;
        File imageFile = new File(path);

        if (!imageFile.exists()) {
            Log.e("ImageHelper", "Arquivo não encontrado: " + path);
            return null;
        }

        Bitmap original = BitmapFactory.decodeFile(path);
        if (original != null) {
            // Redimensionar para o display M11 (320x240)
            return Bitmap.createScaledBitmap(original, 320, 240, true);
        }

        return null;
    }

    public static void showImageOnDisplay(String fileName) {
        Bitmap bitmap = loadAndResizeImage(fileName);
        if (bitmap != null) {
            E1_Display.ApresentaImagemDisplay(bitmap);
        }
    }
}
```

---

## Dicas e Boas Práticas

### 1. Inicialização
Sempre inicialize o display no método `onCreate()` da Activity principal.

### 2. Tratamento de Erro
```java
int resultado = E1_Display.ApresentaQrCode(dados, 150, 0, 0);
if (resultado != 0) {
    Log.e("Display", "Erro ao exibir QR Code: " + resultado);
    // Implementar fallback ou notificar usuário
}
```

### 3. Redimensionamento de Imagens
Sempre redimensione imagens para 320x240 pixels para melhor performance.

### 4. Imagens Coloridas em Background
Execute `CarregaImagemDisplay` sempre em uma thread separada para não bloquear a UI:
```java
new Thread(() -> {
    int resultado = E1_Display.CarregaImagemDisplay(caminho);
    // tratar resultado na UI thread se necessário
}).start();
```

### 5. Permissões
Verifique as permissões antes de acessar arquivos externos:
```java
if (ContextCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE)
    != PackageManager.PERMISSION_GRANTED) {
    ActivityCompat.requestPermissions(this,
        new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE}, 0);
}
```

---

## Suporte

Para suporte técnico e atualizações da biblioteca, consulte a documentação oficial da Elgin ou entre em contato com o suporte técnico.
