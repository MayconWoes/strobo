# Strobo STR04 — contexto para qualquer Claude que mexer aqui

Dono: Maycon (não programa). Projeto pessoal: controlar o strobo Stetsom STR04 RGB (4 faróis) pelo site, com efeitos no estilo da central AJK Rítmico 3.0. Ele usa iPhone → abre /strobo/ no app Bluefy (Safari não tem Web Bluetooth).

## Regras
- Repositório próprio MayconWoes/strobo (público), publicado pelo GitHub Pages em https://mayconwoes.github.io/strobo/ (branch main, raiz). NÃO fica no site da Woestehoff (ele pediu, 09/12). Página única `index.html`, sem framework.
- Toda mudança: subir `VERSAO` no index.html (aparece na tela), linha no `strobo/HISTORICO.md` e na lista "Histórico" da página, e avisar para dar F5.
- Perguntas ao Maycon em pop-up. Planejar antes e fazer perguntas antes de tarefa grande.
- Repositório público: nunca pôr senha/chave/dado pessoal no código.
- O que ele ajusta fica salvo 3 h (localStorage `strobo-str04-v2-st`); memórias e nomes dos efeitos ficam para sempre.

## Protocolo Bluetooth (decifrado do log do app original, 09/12/2026)
- Nome anunciado "StroboXX". Serviço 0x0427. FFF1 = quadro de efeito (write com resposta), FFF2 = notificação, FFF3 = login/consultas/brilho, FFF4 = não usada.
- Login: FFF3 `07 0C 31 32 33 34 00 00 00` (senha 1234) → notificação `0C 01` = ok. Depois `07 0D`, `07 09` (status), `07 07` (devolve o quadro atual de 15 bytes).
- Quadro FFF1 (15 bytes): `07 MODO P1 P2 00 R G B 00 FF 00 00 00 00 FF`. MODO 0C = cor fixa. Vistos 00, 0F, 12 (efeitos de fábrica, nomes ainda desconhecidos). P1/P2: app manda 19 01, central devolve 32 00 (significado não confirmado).
- Brilho: FFF3 `02 XX` (00–64 = 0–100%).
- ACORDAR FARÓIS: FFF3 `01 02` (achado no teste automático 9, 09/12). Sem ele a central aceita os quadros mas os faróis ficam apagados (status 07 09 termina em 00 em vez de 02). Ao fechar, o app oficial apaga os faróis (provável `01 00`, a confirmar).
- Cada write leva ~40–60 ms → flash mínimo ~50 ms. Efeitos do site = mandar cor fixa e 000000 em sequência (só uma cor para os 4 faróis; comando de farol separado ainda não achado).
- Script que decodifica btsnoop: ver HISTORICO (parser simples de ATT; bugreport Android → FS/data/log/bt/btsnoop_hci.log).

## Estado (10/12/2026, v3.0)
- A pedido dele o site virou SIMPLES: só o arco-íris aceso sem piscar (cor girando, 1 quadro por escrita BLE), botão grande Ligar/Desligar (desligar = quadro com RGB 000000), Velocidade (2,5–60 s por volta), Brilho (02 XX), Microfone LIGADO/DESLIGADO no topo (byte 2 do quadro = sensibilidade da central ou 0) e aba 'Efeitos da Stetsom' (códigos 00–3F da central, com nomes). Os 47 efeitos antigos foram removidos (estão no histórico do git, v2.1 = commit 63126d4).
