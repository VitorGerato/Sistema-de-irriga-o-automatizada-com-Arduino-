README – Sistema de Irrigação Automatizada com Arduino Uno

DESCRIÇÃO

Este projeto consiste em um sistema de irrigação automatizada desenvolvido com Arduino Uno. 
Após a montagem física do circuito, o código pode ser carregado na placa para realizar o 
monitoramento da umidade do solo e o acionamento automático da irrigação conforme os parâmetros configurados.

--------------------------------------------------------------------------------------------------------------

REQUISITOS

Antes de iniciar, certifique-se de possuir:

- Arduino IDE instalada;
- Cabo USB compatível com o Arduino Uno;
- Driver CH340 instalado (caso necessário);
- Circuito completamente montado e conectado.

--------------------------------------------------------------------------------------------------------------

BIBLIOTECAS NECESSÁRIAS

Antes de compilar o código, instale as seguintes bibliotecas pela Arduino IDE:

- Adafruit GFX Library
- Adafruit SSD1306

Para instalar:

1. Abra a Arduino IDE;
2. Acesse Sketch > Incluir Biblioteca > Gerenciar Bibliotecas;
3. Pesquise pelo nome da biblioteca;
4. Clique em Instalar.

--------------------------------------------------------------------------------------------------------------

CARREGANDO O CÓDIGO NA PLACA

1. Abrir o Projeto
- Abra a Arduino IDE;
- Crie um novo Sketch ou abra o arquivo .ino do projeto;
- Copie e cole o código fonte completo no editor.

2. Selecionar a Placa
Acesse: Ferramentas > Placa > Arduino AVR Boards > Arduino Uno

3. Selecionar a Porta COM
- Conecte o Arduino ao computador via USB;
- Acesse Ferramentas > Porta;
- Selecione a porta correspondente ao Arduino conectado.

4. Compilar o Código
- Clique no botão "Verificar";
- Aguarde a conclusão da compilação.

5. Gravar na Placa
- Clique no botão "Carregar";
- Aguarde o envio do programa para a placa.

Quando a mensagem abaixo aparecer, o envio terá sido concluído:

Upload concluído.

--------------------------------------------------------------------------------------------------------------

INICIALIZAÇÃO DO SISTEMA

Após a gravação:
1. Mantenha o Arduino energizado;
2. O display OLED exibirá a mensagem de inicialização;
3. O sistema iniciará automaticamente o monitoramento da umidade do solo;
4. Os valores de umidade poderão ser acompanhados pelo display;
5. O funcionamento poderá ser verificado também pelo Monitor Serial da Arduino IDE.

--------------------------------------------------------------------------------------------------------------

OBSERVAÇÕES

- Caso o display não seja encontrado durante a inicialização, o sistema permanecerá em estado de erro até que o problema seja corrigido;
- Recomenda-se verificar a calibração do sensor de umidade antes da utilização definitiva;
- Alterações nos parâmetros de calibração podem ser realizadas diretamente no código, nas variáveis valorSeco e valorMolhado.

--------------------------------------------------------------------------------------------------------------

AUTORES
- Vitor Gerato
- Guilherme Marson Crepaldi
- Alberto Simão Levy Campos

ORIENTADOR
- Prof. Alex Roberto Zacharias

INSTITUIÇÃO
Centro Universitário Einstein de Limeira – UniEinstein

CURSO
Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)

ANO
2026
