## EmbarcaTech | Sistemas Embarcados com Raspberry Pi Pico

**Exercícios e projetos práticos da residência tecnológica em software embarcado**

`C` · `Raspberry Pi Pico W` · `Pico SDK` · `CMake` · `Wi-Fi e MQTT` · `PIO (NeoPixel)` · `TinyML`

[Conteúdo](#conteúdo) · [Compilação](#compilação-e-execução) · [Projetos relacionados](#projetos-relacionados)

<img src="docs/visao-geral.png" alt="Trilha de aprendizagem do repositório EmbarcaTech" width="820">

Repositório com os exercícios e projetos que desenvolvi durante a residência tecnológica EmbarcaTech, organizados como uma trilha: fundamentos da linguagem C, periféricos do Raspberry Pi Pico, conectividade com Wi-Fi e MQTT e uma introdução a TinyML.

**Residência tecnológica EmbarcaTech · Isabel Conceição Sousa**

### Sumário

- [Objetivo](#objetivo)
- [Tecnologias](#tecnologias)
- [Conteúdo](#conteúdo)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Compilação e execução](#compilação-e-execução)
- [Hardware e pinagem](#hardware-e-pinagem)
- [Projetos relacionados](#projetos-relacionados)
- [Segurança](#segurança)

### Objetivo

- consolidar os fundamentos de C usados em microcontroladores;
- praticar GPIO, interrupções, PWM e PIO no RP2040;
- conectar o Pico W à rede e publicar mensagens por MQTT;
- coletar dados de sensores para aplicações de aprendizado de máquina embarcado.

### Tecnologias

| Tecnologia | Uso |
|---|---|
| C | Linguagem de todos os exercícios |
| Raspberry Pi Pico SDK | GPIO, interrupções, PWM, PIO, DMA, temporizadores e multicore |
| CMake | Sistema de compilação dos firmwares |
| CYW43 e lwIP | Wi-Fi e MQTT no Pico W |
| SSD1306 (I2C) | Display OLED |
| Edge Impulse | Referência para coleta de dados e TinyML |

### Conteúdo

| Etapa | Arquivos | Assunto |
|---|---|---|
| 1. Fundamentos de C | `03-sec.c` a `12-func.c` | Condicionais, `switch`, laços, vetores e funções |
| 2. Periféricos | `NeoControlLab.c`, `numeros_neopixel.c`, `efeito_curva_ar.c`, `testes_cores.c` | Matriz NeoPixel com interrupção por botão e efeitos visuais |
| 3. Conectividade | `main.c`, `main_auxiliar.c`, `estado_mqtt.c`, `configura_geral.h` | Wi-Fi no núcleo 1; MQTT, OLED e LED RGB no núcleo 0 |
| 4. Módulo 2 | `M2/` | Atividades do módulo 2 |
| 5. TinyML | `M3/U6/` | Pinagem, coleta de áudio do microfone, DMA e temporizadores, com referência ao Edge Impulse (keyword spotting) |

### Estrutura de pastas

```
EmbarcaTech/
├── 03-sec.c ... 12-func.c     # Fundamentos de C
├── NeoControlLab.c            # Matriz NeoPixel
├── numeros_neopixel.c/.h
├── efeito_curva_ar.c/.h
├── testes_cores.c/.h
├── main.c                     # Firmware com Wi-Fi e MQTT
├── main_auxiliar.c
├── estado_mqtt.c/.h
├── configura_geral.h          # Pinos, rede e broker
├── M2/                        # Módulo 2
├── M3/U6/                     # TinyML e coleta de dados
├── docs/visao-geral.png
└── CMakeLists.txt
```

### Compilação e execução

**Exercícios de C no computador**

```bash
gcc 05-if.c -o exemplo
./exemplo
```

**Firmware para o Pico W**

Requer o Raspberry Pi Pico SDK (a extensão **Raspberry Pi Pico** do VS Code instala SDK, toolchain ARM e CMake). Preencha `WIFI_SSID`, `WIFI_PASS` e `MQTT_BROKER_IP` em `configura_geral.h`. Os módulos de apoio `WIFI_/` e `OLED_/`, do material da residência, devem estar na raiz.

```bash
mkdir build && cd build
cmake ..
make
```

Para gravar: segure **BOOTSEL**, conecte o cabo USB, solte o botão e copie o `.uf2` gerado para a unidade **RPI-RP2**.

### Hardware e pinagem

Pinos usados nos firmwares (os mesmos componentes da placa BitDogLab):

| Componente | Pinos |
|---|---|
| Botão A / Botão B | GPIO 5 / GPIO 6 |
| LED RGB | Vermelho 13 · Verde 11 · Azul 12 (TinyML) ou Vermelho 12 · Verde 11 · Azul 13 (MQTT) |
| Display OLED | SDA 14 · SCL 15 |
| Microfone | GPIO 28 (ADC 2) |

### Projetos relacionados

Versões organizadas e documentadas de projetos desta trilha:

- [NeoControlLab](https://github.com/Isabel828/tarefa7): dado eletrônico na matriz NeoPixel.
- [Pico W com MQTT e OLED](https://github.com/Isabel828/Unidade-2--tarefa3): firmware dual-core com Wi-Fi e MQTT.
- [Chave Eletrônica RFID](https://github.com/Isabel828/chave-eletronica-rfid): controle de acesso com cartão.

### Segurança

As credenciais de rede em `configura_geral.h` são apenas modelos. Preencha os valores reais somente na sua cópia local.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
