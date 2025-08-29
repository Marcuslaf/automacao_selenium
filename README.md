# Automação de Download de Planilha de Produtos




Este projeto Python automatiza o processo de navegação em um site específico, interação com elementos da página (como botões de "carregar mais" e download de planilhas) e, finalmente, o salvamento de um arquivo Excel em um local predefinido no sistema. Ele é útil para automatizar a coleta de dados de sites que disponibilizam informações em formato de planilha.




## Funcionalidades

- **Navegação Automatizada**: Abre o navegador Chrome e navega até a URL `https://precos-de-produtos.netlify.app/`.
- **Rolagem de Página**: Rola a página para baixo e para cima para garantir que todos os elementos sejam carregados.
- **Interação com Botões**: Clica no botão "Carregar Mais" (`loadMoreButton`) para exibir mais produtos e no botão de download da planilha (`btn btn-primary btn-custom`).
- **Download Automatizado**: Simula a digitação do caminho para salvar o arquivo Excel (`precos-produtos-atualizados.xlsx`) e pressiona Enter para iniciar o download.




## Tecnologias Utilizadas

- **Python**: Linguagem de programação principal utilizada no desenvolvimento do script.
- **Selenium**: Biblioteca para automação de navegadores web.
- **`pyautogui`**: Biblioteca para automação de GUI, utilizada para simular entradas de teclado.
- **Google Chrome**: Navegador web utilizado para a automação.




## Como Usar

Para utilizar este projeto, siga os passos abaixo:

1.  **Pré-requisitos**:
    -   Certifique-se de ter o Python instalado em sua máquina.
    -   Você precisará do navegador Google Chrome instalado, pois o script utiliza o ChromeDriver.

2.  **Instale as dependências**:

    Abra seu terminal ou prompt de comando e execute os seguintes comandos para instalar as bibliotecas necessárias:

    ```bash
    pip install selenium pyautogui
    ```

3.  **Configuração do ChromeDriver**:

    -   Baixe o ChromeDriver compatível com a versão do seu Google Chrome. Você pode encontrá-lo em [https://chromedriver.chromium.org/downloads](https://chromedriver.chromium.org/downloads).
    -   Coloque o executável do ChromeDriver (`chromedriver.exe` no Windows ou `chromedriver` no Linux/macOS) em um local acessível pelo PATH do seu sistema, ou especifique o caminho completo para ele no script `app.py` (ex: `webdriver.Chrome('/caminho/para/chromedriver')`).

4.  **Ajuste o Caminho de Download**:

    No arquivo `app.py`, localize a linha que utiliza `pyautogui.write()`:

    ```python
    pyautogui.write(r'C:\Users\marcu\Documents\precos-produtos-atualizados.xlsx')
    ```

    Altere `C:\Users\marcu\Documents\precos-produtos-atualizados.xlsx` para o caminho completo onde você deseja que a planilha seja salva em seu computador. Certifique-se de usar barras duplas (`\\`) ou prefixar a string com `r` (raw string) para evitar problemas com caracteres de escape.

5.  **Execute o script**:

    Com todas as dependências instaladas e o caminho de download ajustado, execute o script a partir do seu terminal:

    ```bash
    python app.py
    ```

    O script abrirá uma janela do Chrome, navegará até o site, realizará as interações e tentará baixar a planilha. Ao final, ele aguardará que você pressione Enter no terminal para fechar o programa.




## Estrutura de Arquivos

```
. \
├── app.py
└── (chromedriver - dependendo da configuração)
└── (precos-produtos-atualizados.xlsx - gerado após a execução)
```




## Resolução de Problemas

- **ChromeDriver não encontrado**: Verifique se o ChromeDriver está na mesma pasta do script, em um local acessível pelo PATH do sistema, ou se o caminho no script está correto.
- **Problemas com `pyautogui`**: Em alguns sistemas operacionais (especialmente Linux), `pyautogui` pode exigir a instalação de algumas dependências adicionais (ex: `sudo apt-get install python3-tk python3-dev`).
- **Elemento não encontrado**: Se o layout do site `https://precos-de-produtos.netlify.app/` mudar, os seletores `By.XPATH` podem precisar ser atualizados no `app.py`.




## Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests para melhorias, correção de bugs ou novas funcionalidades.
