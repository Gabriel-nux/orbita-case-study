# Órbita: utilitário pessoal de desktop para Windows

> **O código é fechado.** Este repositório documenta um projeto pessoal: o que foi construído, as decisões de engenharia e o que foi medido. Não traz código-fonte, binários nem arte das skins.
> Se você está avaliando meu trabalho e quer ver mais, é só pedir: berlofaspike@gmail.com.

> Estudo de caso. C# / .NET 10, WPF, WinRT, SQLite. Versão descrita: **v0.3.0**.
> Os números vêm do app publicado em Release, medidos na minha máquina (Windows 10 22H2 x64, Ryzen 7 5700X, 1 monitor 1920×1080 a 100%). Onde algo não foi provado, está dito na seção 6.

![Visão geral: o que faz, módulos principais e números medidos](docs/img/capa.webp)

---

## 1. O que é

Um assistente leve de desktop que fiz para usar no dia a dia. Fica num canto da tela como uma personagem pequena; um clique abre um menu radial com lançador de programas, notas, agenda, música e um painel de configuração.

Não é produto nem framework. A pergunta que guiou o projeto foi simples: dá para ter um utilitário assim sempre aberto sem custar CPU parado, sem pesar na RAM e sem disparar ação nenhuma por engano?

Alvo: Windows 10 2004 (`10.0.19041`) ou mais novo e Windows 11, x64.

## 2. O que faz hoje (v0.3.0)

| Recurso | Como funciona |
|---|---|
| Personagem na tela | Janela em camadas com hit-test pelo alfa do próprio bitmap: clique em área transparente atravessa para a janela de baixo, sem hook global de mouse (80/80 pontos corretos no teste). Quadros recortados e congelados, render por software. |
| Skins declarativas | Cada skin é só `theme.json`, `icons.json`, `assets.json` e PNG. Cores, curvas de animação, ícones (dados de caminho SVG) e gestos vêm de dados; o código não tem nenhum `if` por skin. Qualquer valor que pareça URL, caminho fora do pacote ou extensão de código recusa a skin inteira e mantém a anterior. A troca é ao vivo, com a personagem no mesmo lugar. |
| Controle de mídia | WinRT GSMTC (o mesmo controle de mídia do Windows) por eventos, sem laço de consulta. Só mostra os botões que a sessão anuncia; fechar, recolher ou trocar de skin nunca envia comando de mídia. |
| Notas | `memoria.txt` relido antes de cada escrita; editar uma nota que mudou fora do app falha sem gravar. Texto com cara de senha, token ou cartão é recusado. |
| Agenda e foco | SQLite. O fim do foco é guardado como instante absoluto em UTC e o app arma um único timer para o próximo vencimento; com a agenda vazia não existe timer. |
| Sobreposição em jogos | Opcional e desligada por padrão. Só jogos em tela cheia sem bordas; a janela fica por cima com `WS_EX_NOACTIVATE`, sem hook gráfico nem DLL injetada. |
| Mini-HUD do PC | Lê a memória compartilhada do MSI Afterburner em modo só leitura, 1 Hz e só com o HUD visível; sem o Afterburner, cai num leitor nativo. |
| Instalador | Próprio, por usuário, sem UAC, com journal de transação e rollback. Dois builds limpos geram o mesmo SHA-256. |

Comandos digitados em português passam por um roteador determinístico com verbo obrigatório no início da frase. Negação e pergunta nunca agem ("não abre o youtube" não abre nada), e efeito relevante pede confirmação num cartão com verbo, alvo, motivo e efeito. Hoje nenhum modelo de linguagem participa.

## 3. Arquitetura

```mermaid
flowchart LR
  subgraph Shell["Windows (net10.0-windows)"]
    D[Desktop<br/>bandeja Win32, instância única, pipe]
    P[Presentation<br/>janelas WPF passivas]
    I[Integrations<br/>WinRT GSMTC, Afterburner só leitura]
  end
  subgraph Core["Núcleo puro (net10.0, sem janela)"]
    C[Characters<br/>atlas, gestos, cenas]
    A[Agent<br/>roteador PT-BR]
    Po[Policy<br/>barramento com confirmação]
    T[Tools<br/>notas, lançador, sonda do PC]
    S[Storage<br/>SQLite, settings]
  end
  P -- intenção --> A --> Po --> T --> S
  D --> P
  C --> P
  I --> T
```

- **Nove projetos** (`Desktop`, `Presentation`, `Characters`, `Agent`, `Policy`, `Tools`, `Integrations`, `Storage`, `Tests`) com fronteiras fixas. O núcleo em `net10.0` roda nos testes sem abrir janela.
- **A interface não executa nada.** Os painéis recebem linhas prontas e devolvem intenções; tudo com efeito passa por um barramento único que valida o esquema, exige confirmação e descarta operação repetida.
- **WinRT isolado.** Só `Integrations` e o app usam o TFM com Windows SDK; o resto do código não paga a projeção.

## 4. Decisões guiadas por medição

| Decisão | Alternativa medida | Resultado |
|---|---|---|
| Quadros recortados e congelados + render por software | `ImageBrush` e render por hardware | RAM privada após a partida: 78,5–101,1 MiB → 38,7–39,8 MiB. O driver D3D custava ~50 MiB numa janela em camadas que já exige readback. |
| Hit-test pelo alfa da janela em camadas | `WM_NCHITTEST` ou hook global de mouse | 80/80 pontos corretos, zero polling, zero hook |
| Roteador determinístico antes de qualquer modelo | Deixar um modelo local decidir a ação | Num teste com 20 frases, `qwen2.5:1.5b` acertou 12 e `qwen2.5:7b` 13, com uma ação indevida ("nao abre o youtube" → abrir) |
| Um timer só, armado para o próximo vencimento | Varredura periódica da agenda | Agenda vazia = nenhum timer vivo |
| Folhas de gesto decodificadas sob demanda | Carregar todas na partida | Uma folha só ocupa memória quando um gesto dela toca |

## 5. Números (v0.3.0, Release, app publicado)

| Indicador | Meta | Medido |
|---|---|---|
| Testes automatizados | 100% verdes, 0 pulados | 593 (505 núcleo + 88 Windows), 0 pulados |
| RAM privada em repouso | ≤ 100 MiB | 69,0 MiB (máx. 69,5) |
| CPU ociosa (60 s, 16 lógicos) | < 0,5% | 0,005% |
| Menu radial, 50 aberturas | p95 ≤ 100 ms | p50 30,2 ms · p95 35,1 ms · máx. 103,7 ms |
| Partida até o primeiro quadro | ≤ 2 s | 1.028 ms |
| Troca de skin com o chat aberto | — | 246 ms, pés na mesma linha antes, durante e depois |
| Saída limpa | sem órfãos | `--quit` com código 0, 0 processos órfãos, 0 erros no log |
| Instalador | reproduzível | 38,3 MB; dois builds limpos com o mesmo SHA-256 e `--verify-payload` = 0 |

A contagem de testes é a do último commit da v0.3.0. RAM, CPU, latência e partida são da medição anterior da mesma versão, antes do HUD de telemetria (o spike não foi repetido depois dele).

O instalador saiu de 2,9 MB na primeira versão para 38,3 MB: a projeção WinRT (~24 MB) e os PNGs das duas skins (~9 MB) explicam quase todo o aumento.

## 6. O que não está provado

- Aparência em tela real: as telas foram conferidas só em prévias renderizadas a 100%. DPI de 125/150/200% e monitores com DPI misto não foram vistos.
- Player com sessões reais do Opera GX e do Edge tocando ao mesmo tempo, e sobreposição num jogo real sem bordas: testados só por código, não à mão.
- HUD com o MSI Afterburner real aberto: testado só com um bloco sintético da memória compartilhada.
- CPU com música tocando (pulso do player a ~11 FPS) e com o HUD aberto não foi medida.
- RAM logo após a troca de skin (89,8 MiB) não foi acompanhada até a coleta do atlas antigo.

## 7. Próximo passo

O motor não depende de skin, e a camada de intenção já separa quem pede de quem executa. A próxima etapa que planejo para uso próprio é ligar um modelo local via Ollama, só por loopback (`127.0.0.1`), para conversa livre, mantendo as ações no roteador determinístico e no cartão de confirmação.

---

## Ficha técnica

| | |
|---|---|
| Linguagem / UI | C# / .NET 10 LTS, WPF |
| Integrações | WinRT GSMTC (mídia), memória compartilhada do MSI Afterburner (só leitura), Win32 (`Shell_NotifyIcon`, janelas em camadas) |
| Dados | SQLite (`Microsoft.Data.Sqlite`), `memoria.txt`, `settings.json` |
| Skins | JSON + PNG (+ WAV); nenhum DLL, script, XAML ou fonte dentro do pacote |
| Entrega | instalador próprio por usuário, só win-x64 |
