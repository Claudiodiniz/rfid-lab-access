#  rfid-lab-access

> Fechadura eletrônica com **dupla autorização RFID** para controle de acesso a laboratórios acadêmicos.

Protótipo desenvolvido para a disciplina de **Circuitos Digitais** da **UFMA**. O sistema usa um **ESP32** e um leitor **RFID MFRC522** para validar os identificadores (UIDs) de duas tags, um cartão e um chaveiro. A decisão de travar ou liberar passa por uma **porta lógica NAND (CI 74HC00)**, que acende os LEDs de estado. Quando as duas tags são reconhecidas, um **servo motor** abre a trava.

![Visão geral do protótipo](imagens/visao-geral.png)

**[Abrir a simulação 3D interativa](https://simulacao-rfid.vercel.app/)**

---

##  Sumário

- [Como funciona](#como-funciona)
- [Lógica digital](#lógica-digital)
- [Componentes](#componentes)
- [Ligações](#ligações)
- [Fotos da montagem](#fotos-da-montagem)
- [Simulação 3D](#simulação-3d)
- [Como executar](#como-executar)
- [Cadastrando suas tags](#cadastrando-suas-tags)
- [Ajustes](#ajustes)
- [Solução de problemas](#solução-de-problemas)

---

##  Como funciona

O acesso só é liberado quando **as duas credenciais** são apresentadas dentro de uma janela de tempo:

| Fator | Credencial | Sinal |
|:---:|---|:---:|
| **A** | Cartão RFID | `D21` |
| **B** | Chaveiro RFID | `D22` |

1. **Estado inicial:** A = 0 e B = 0. O **LED vermelho** fica aceso (travado).
2. Ao passar a **primeira tag** válida, o buzzer dá um bipe curto e começa uma **janela de 10 s**.
3. Ao passar a **segunda tag** dentro da janela, A = B = 1:
   - o **LED vermelho apaga** e o **LED de liberado acende**;
   - o buzzer dá **dois bipes**;
   - o **servo gira 90°** e mantém a trava aberta por **3 s**;
   - o servo volta a 0° e o sistema é zerado.
4. Se a janela de 10 s expirar, ou se for lida uma **tag não cadastrada**, o buzzer dá um **bipe longo** e o sistema volta ao estado inicial.

```mermaid
stateDiagram-v2
    [*] --> Travado
    Travado --> AguardandoSegunda: tag válida (A ou B)
    AguardandoSegunda --> Liberado: outra tag válida
    AguardandoSegunda --> Travado: 10 s sem a outra tag
    Travado --> Travado: tag não cadastrada
    AguardandoSegunda --> Travado: tag não cadastrada
    Liberado --> Travado: após 3 s
```

---

##  Lógica digital

O ESP32 apenas informa os fatores **A** e **B** ao CI **74HC00**. Quem decide o estado dos LEDs é a lógica combinacional:

- **Porta 1** (pinos 1, 2 → 3): `Y1 = NAND(A, B)`, que vai para o **LED vermelho** (travado)
- **Porta 2** (pinos 4, 5 → 6): as duas entradas recebem `Y1`, então `Y2 = NAND(Y1, Y1) = NOT Y1 = A AND B`, que vai para o **LED de liberado**

| A (cartão) | B (chaveiro) | NAND (pino 3) · vermelho | AND (pino 6) · liberado |
|:---:|:---:|:---:|:---:|
| 0 | 0 | **1** 🔴 | 0 |
| 0 | 1 | **1** 🔴 | 0 |
| 1 | 0 | **1** 🔴 | 0 |
| 1 | 1 | 0 | **1** 🟢 |

> A NAND é uma porta universal: com ela sozinha dá para montar NOT, AND, OR e qualquer outra função lógica. Aqui, duas NANDs formam um par **NAND + AND**.

---

##  Componentes

| Qtd | Componente | Função |
|:---:|---|---|
| 1 | ESP32 DevKit (ESP32 Dev Module) | Microcontrolador |
| 1 | Módulo RFID **MFRC522** (13,56 MHz) | Leitura das tags |
| 1 | Cartão RFID + 1 chaveiro RFID | Credenciais A e B |
| 1 | CI **74HC00** (4 portas NAND) | Lógica de decisão |
| 1 | Micro servo **SG90** | Atuador da trava |
| 1 | Buzzer ativo | Feedback sonoro |
| 2 | LEDs (vermelho e verde) | Estado travado/liberado |
| 2 | Resistores de 330 Ω | Limitação de corrente dos LEDs |
| 1 | Fonte para protoboard **MB102** | Alimentação 5 V do servo |
| 1 | Protoboard + jumpers | Montagem |

---

##  Ligações

### MFRC522 → ESP32 (SPI)

| MFRC522 | ESP32 |
|---|---|
| SDA (SS) | `D5` |
| SCK | `D18` |
| MOSI | `D23` |
| MISO | `D19` |
| RST | `D13` |
| 3.3V | `3V3` |
| GND | `GND` |
| IRQ | sem ligação |

>  Alimente o MFRC522 com **3,3 V**. 5 V pode danificar o módulo.

### 74HC00

| Pino | Ligação |
|---|---|
| 1 (entrada A) | `D21`, fator cartão |
| 2 (entrada B) | `D22`, fator chaveiro |
| 3 (saída NAND) | LED vermelho **e** pinos 4 e 5 |
| 6 (saída AND) | LED de liberado |
| 14 (VCC) | `3V3` |
| 7 (GND) | `GND` |
| 9, 10, 12, 13 | `GND` (entradas das portas sem uso) |

### Demais componentes

| Componente | Ligação |
|---|---|
| LEDs | perna longa na saída do CI, perna curta → resistor 330 Ω → `GND` |
| Buzzer ativo | `+` → `D2`, `−` → `GND` do ESP32 |
| Servo SG90 | laranja (sinal) → `D25`, vermelho → **5 V da MB102**, marrom → `GND` |

>  O servo é alimentado pela fonte MB102 para não sobrecarregar o regulador do ESP32. O **GND precisa ser comum** entre a MB102 e o ESP32.

---

##  Fotos da montagem

<table>
  <tr>
    <td align="center"><img src="imagens/montagem-completa.png" width="260" alt="Montagem completa"><br><sub>Montagem completa</sub></td>
    <td align="center"><img src="imagens/detalhe-circuito.png" width="260" alt="Detalhe do circuito"><br><sub>Detalhe: ESP32, MFRC522, 74HC00 e LED vermelho aceso (travado)</sub></td>
    <td align="center"><img src="imagens/montagem-vertical.png" width="260" alt="Montagem com servo"><br><sub>Protoboard, fonte MB102 e servo SG90</sub></td>
  </tr>
</table>

---

##  Simulação 3D

Uma simulação interativa da montagem roda direto no navegador, sem precisar do hardware:

**https://simulacao-rfid.vercel.app/**

Nela dá para passar o cartão e o chaveiro, ver as portas lógicas do 74HC00 mudando de estado, acompanhar a saída serial e ver o servo abrindo a trava.

O código-fonte está em [`simulacao/index.html`](simulacao/index.html). É um arquivo único, sem nada para instalar: para rodar localmente, basta abrir no navegador.

---

##  Como executar

1. Instale a **Arduino IDE** e o suporte a placas **ESP32** (Espressif) pelo Gerenciador de Placas.
2. Instale as bibliotecas pelo Gerenciador de Bibliotecas:
   - **MFRC522** (GithubCommunity)
   - **ESP32Servo** (Kevin Harrington)
3. Copie o conteúdo de [`Codigo_RFID`](Codigo_RFID) para um sketch `.ino` na Arduino IDE.
4. Selecione a placa **ESP32 Dev Module** e a porta correta.
5. Faça o upload e abra o **Monitor Serial em 115200 baud**.

Ao ligar, o sistema confere o leitor e mostra:

```
MFRC522 ok, versao 0x92
Teste sem tags: 1 = cartao | 2 = chaveiro | 0 = zera
Aproxime o cartao...
```

### Teste sem tags

Pelo Monitor Serial é possível simular as leituras:

| Tecla | Ação |
|:---:|---|
| `1` | Ativa o fator A (cartão) |
| `2` | Ativa o fator B (chaveiro) |
| `0` | Zera os fatores |

---

##  Cadastrando suas tags

Os UIDs autorizados ficam no início do código:

```cpp
const byte TAG_CARTAO[4]   = {0xB3, 0x6A, 0x4A, 0x11};
const byte TAG_CHAVEIRO[4] = {0xA3, 0x72, 0x9B, 0x0D};
```

Para usar as suas tags:

1. Faça o upload do código e aproxime cada tag do leitor.
2. Anote o UID mostrado no Monitor Serial (ex.: `UID: B3 6A 4A 11`). Tags não cadastradas aparecem como `ACESSO NEGADO`.
3. Substitua os valores acima com o prefixo `0x` e faça o upload de novo.

---

##  Ajustes

| Constante | Padrão | Descrição |
|---|---|---|
| `ANGULO_FECHADO` | `0` | Ângulo do servo com a trava fechada |
| `ANGULO_ABERTO` | `90` | Ângulo do servo com a trava aberta |
| `TEMPO_ABERTA` | `3000` ms | Tempo que a trava fica aberta |
| `JANELA_MS` | `10000` ms | Prazo para apresentar a segunda tag |

---

##  Solução de problemas

| Sintoma | Causa provável |
|---|---|
| `MFRC522 nao respondeu` | Confira SDA, SCK, MOSI, MISO, RST e a alimentação de 3,3 V |
| Servo treme ou o ESP32 reinicia | Servo alimentado pelo ESP32; use a MB102 com GND comum |
| LEDs não mudam | Confira VCC (pino 14) e GND (pino 7) do 74HC00 e a ligação 3 → 4 e 5 |
| Tag lida, mas acesso negado | O UID não está cadastrado no código |

---

##  Contexto acadêmico

Projeto da disciplina de **Circuitos Digitais**, Universidade Federal do Maranhão (**UFMA**). Ele junta conceitos de **lógica combinacional** (portas NAND e AND), **comunicação SPI** e **sistemas embarcados**.
