## EmbarcaTech | Sistemas Embarcados com Raspberry Pi Pico

Repositório com os exercícios e projetos práticos que desenvolvi durante a residência tecnológica EmbarcaTech, cobrindo da linguagem C básica até firmware para Raspberry Pi Pico W com Wi-Fi, MQTT, display OLED e matriz de LEDs.

<img src="docs/visao-geral.png" alt="Trilha de aprendizagem do repositório EmbarcaTech" width="820">

### Conteúdo

| Pasta ou arquivo | Assunto |
|---|---|
| `03-sec.c` a `12-func.c` | Fundamentos de C: condicionais, `switch`, laços, vetores e funções |
| `main.c`, `estado_mqtt.c`, `configura_geral.h` | Firmware para Pico W: Wi-Fi no núcleo 1, publicação MQTT e status no OLED no núcleo 0 |
| `NeoControlLab.c`, `numeros_neopixel.c`, `efeito_curva_ar.c` | Matriz de LEDs NeoPixel com interrupção por botão, sorteio de números e efeitos visuais |
| `M2/` | Atividades do módulo 2 |
| `M3/U6/` | Estudos de TinyML e coleta de dados de áudio com Edge Impulse (keyword spotting), DMA e temporizadores |

### Tecnologias

C · Raspberry Pi Pico SDK · CMake · Wi-Fi (CYW43) · MQTT (lwIP) · I2C (SSD1306) · PIO (NeoPixel) · GPIO, interrupções e PWM

### Execução

Exercícios em C para computador:

```bash
gcc 05-if.c -o exemplo
./exemplo
```

Firmware para Pico W (requer Pico SDK, toolchain ARM e CMake):

```bash
mkdir build && cd build
cmake ..
make
```

Antes de compilar, preencha `WIFI_SSID`, `WIFI_PASS` e `MQTT_BROKER_IP` em `configura_geral.h`. Os módulos de apoio `WIFI_/` e `OLED_/` referenciados no `CMakeLists.txt` fazem parte do material da residência e devem estar na raiz do projeto.

### Contexto

Residência tecnológica EmbarcaTech (IFMA / Softex), formação prática em software embarcado e microcontroladores.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
