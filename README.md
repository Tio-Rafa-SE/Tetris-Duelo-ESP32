# Tetris Duelo ESP32

Tetris para **2 jogadores** rodando dentro de um ESP32. Sem internet, sem app, sem hardware extra: o ESP32 cria o próprio Wi-Fi, cada jogador usa o celular como controle e o Tio Rafa projeta tudo no telão com a tela ADMIN.

Projeto do **Tio Rafa** (@prof.tiorafa) para palestras, oficinas e arenas de robótica.

## Como a brincadeira funciona

1. O ESP32 cria a rede **TETRIS_TIO_RAFA** (aberta, sem senha).
2. Os jogadores conectam e a página do jogo abre sozinha (ou acessam `http://192.168.4.1`).
3. Cada um escolhe Jogador 1 ou Jogador 2 e joga pelo celular.
4. O Tio Rafa abre `http://192.168.4.1/admin` no telão, digita o PIN e dá o start.

Regras do duelo:

- Tabuleiro 10x20 para cada jogador, com a **mesma sequência de peças** para os dois (justiça total).
- Limpou 2, 3 ou 4 linhas? Você manda 1, 2 ou 4 linhas de **lixo** para o adversário. Linhas próprias cancelam o lixo que está chegando.
- Quem estourar o topo perde. Com só um jogador conectado vira modo solo.

## Hardware

| Item | Detalhe |
|---|---|
| Placa | Qualquer ESP32 com Wi-Fi (ESP32, S2, S3, C3, C6) |
| GPIO | Nenhum. O projeto não usa pino nenhum |
| Componentes extras | Nenhum |
| Alimentação | USB ou bateria, como em qualquer ESP32 |
| Telão | Qualquer computador ou tablet com navegador conectado na rede do jogo |

## Software

- Arduino IDE com o pacote **esp32 by Espressif Systems**.
- Nenhuma biblioteca extra: usa apenas `WiFi`, `DNSServer` e `esp_http_server`, que já vêm no core.

## Como gravar

1. Instale o pacote ESP32 na Arduino IDE (URL do gerenciador: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`).
2. Abra `TetrisTioRafa/TetrisTioRafa.ino`.
3. Selecione a placa que você está usando e a porta.
4. Grave e abra o Monitor Serial a 115200.

No Monitor Serial deve aparecer `Rede: TETRIS_TIO_RAFA` e `IP: 192.168.4.1`.

## Como usar

**Jogadores (celular em pé):** botões ESQ, DIR, GIRAR, BAIXO e QUEDA. No computador: setas, espaço (queda), X e Z (girar).

**Telão (`/admin`):** mostra os dois tabuleiros, pontos, linhas, nível, próxima peça, lixo a caminho e o vencedor. Os comandos ficam travados até digitar o PIN.

| Atalho | Ação |
|---|---|
| Espaço ou Enter | Iniciar (no lobby ou fim) ou pausar/continuar |
| R | Parar e limpar |
| F | Tela cheia |
| H | Esconder a barra de controles |

Botões da barra: Iniciar, Pausar, Parar e limpar, Nível inicial (- e +), Liberar J1 e Liberar J2 (libera a vaga de um jogador que travou).

## Configuração

Tudo no topo do sketch:

| Constante | Padrão | O que faz |
|---|---|---|
| `SSID_AP` | `TETRIS_TIO_RAFA` | Nome da rede (aberta) |
| `ADMIN_PIN` | `1234` | PIN dos comandos da ADMIN. **Troque antes de usar em evento** |
| `MAX_CLIENTES` | 8 | Aparelhos conectados ao mesmo tempo |
| `TIMEOUT_JOGADOR` | 20000 ms | Sem sinal por esse tempo, a vaga fica livre |
| `PIN_MAX_ERROS` / `PIN_BLOQUEIO_MS` | 5 / 30000 | Bloqueio temporário após erros de PIN |

## Resultado esperado

1. O celular conecta no Wi-Fi sem pedir senha.
2. A página do jogo abre e mostra os dois lados.
3. Com jogadores conectados e o PIN digitado, **Iniciar** faz a contagem 3, 2, 1 e as peças começam a cair nos dois tabuleiros.
4. A rodada termina com "JOGADOR N VENCEU!" na ADMIN.

## Como funciona por dentro

- O jogo roda inteiro no ESP32 (motor autoritativo). Os celulares só enviam comandos e desenham o que o ESP32 informa.
- O servidor `esp_http_server` roda em tarefa própria; o jogo roda no `loop()`. Fila e mutex ligam as duas partes.
- DNS captive portal: qualquer endereço desconhecido redireciona para a página do jogo.
- Rotas: `/` (jogador), `/admin` (telão), `/s` (estado em JSON), `/j` (entrar), `/i` (ação), `/c` (comando com PIN), `/logo.png`.

## Limites e cuidados

- A rede é aberta e o PIN trafega sem criptografia. Ele protege contra um curioso apertando botões, não contra um ataque de verdade.
- Qualquer aparelho conectado consegue **ver** a ADMIN. Só os comandos exigem PIN.
- Se a gravação não conectar, segure o botão BOOT da placa durante o upload.

## Testes

- Testado em hardware pelo autor, funcionando (06/12/2026).
- Também validado no PC com os handlers HTTP e o motor do jogo rodando sob sanitizers de memória, e com as páginas abertas no Chrome.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). Use, modifique e compartilhe à vontade, mantendo o crédito ao Tio Rafa.

---

Feito pelo Tio Rafa, com muito caos e muitas peças caindo.
