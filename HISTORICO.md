# Histórico — Strobo Stetsom STR04 (site de efeitos)

## 08/12/2026 — v0.1 (simulação)
- Objetivo: recriar o app STETSOM STROBO RGB como site, com efeitos no estilo AJK Rítmico 3.0.
- Decisões: celular iPhone (site vai rodar no navegador Bluefy); 4 faróis; descoberta dos comandos via log Bluetooth (HCI) de um Android emprestado.
- Referência AJK Rítmico 3.0 (pesquisa): 8 cores (vermelho, verde, azul, branco, ciano, rosa, amarelo, laranja), modo áudio com microfone e sensibilidade em 2 níveis, modo automático, Random (sorteio), 7 memórias + REC. Tempo exato dos flashes não é público → ajustes de velocidade e duração no site.
- Feito: simulador com 4 faróis; efeitos flash colorido, rítmico, VU, sequencial (ida / vai e volta / do meio pra fora), arco-íris que pisca (todos juntos / cada farol uma cor); modos Auto e Áudio (batida simulada ou manual); 8 cores AJK; velocidade, duração do flash, brilho; Random; 7 memórias.
- Observação: dentro do Claude o navegador bloqueia Bluetooth e microfone; a versão final será hospedada fora (ex.: GitHub Pages).

## 09/12/2026 — Protocolo Bluetooth decifrado (log do Android, Samsung A35)
- Nome da central: "StroboXX" (anuncia "StroboX…"). Serviço BLE 0x0427 com 4 características:
  - FFF1 (handle 0x1E, write): quadro de efeito/cor, 15 bytes.
  - FFF2 (handle 0x20, notify): respostas da central (ligar notificação no CCCD 0x21 = 01 00).
  - FFF3 (handle 0x23, write): login, consultas e brilho.
  - FFF4 (handle 0x25, write): não usada no log.
- Sequência ao conectar: notificação ON → FFF3 `07 0C 31 32 33 34 00 00 00` (senha "1234") → resposta `0C 01` = OK → `07 0D` → `07 09` (status) → `07 07` (configuração atual).
- Quadro FFF1: `07 MODO P1 P2 00 R G B 00 FF 00 00 00 00 FF`
  - MODO 0x0C com as cores escolhidas = cor fixa. Vistos também 0x00, 0x0F e 0x12 (efeitos de fábrica).
  - R G B confirmados: FF0000 vermelho, 00FF00 verde, 0000FF azul, FF6200 laranja, FF00FF rosa, FFFFFF branco.
  - P1/P2 vistos como 32 00 e 19 01 (provável velocidade/ajuste, ainda não confirmado).
- Brilho (FFF3): `02 XX` com XX de 00 a 64 (0 a 100%).
- Consultas FFF3: `07 0B` → `00 04 00 04` (provável nº de faróis por canal), `07 0A` → nome.
- Limite visto: o quadro só tem UMA cor para todos os faróis. Ainda não apareceu comando de cor por farol.

## Próximo
- Receber o .zip do "Relatório de bug" do Android e decifrar os comandos.
- v0.2: ligar o site no strobo (Web Bluetooth) e testar o atraso.

## 09/12/2026 — v0.2 (conecta de verdade)
- Site publicado em /strobo/ do site da Woestehoff (Vercel, com login). Abrir no iPhone pelo app Bluefy.
- Conectar (filtro nome "Strobo", serviço 0x0427; botão "Buscar todos" se não aparecer), login 1234 automático, lê a configuração (07 07) e usa como base dos quadros.
- Abas: Efeitos do site (flash colorido, rítmico, arco-íris pisca, duas cores; mandados ao vivo como cor fixa 0C + apagado 000000), Cor fixa (8 cores AJK + qualquer cor), Efeitos de fábrica (explorador: códigos 00–3F, ajuste byte 2 e 3, varredura de 5 s, nomear cada código).
- Brilho por FFF3 `02 XX`. Microfone do celular para o modo Áudio (se o navegador liberar). Registro Bluetooth copiável.
- Testado no PC com strobo simulado: bytes de login, cor, brilho e explorador iguais aos do app original.
- Pendente: ele testar no carro; mandar a lista de efeitos de fábrica nomeados; achar comando de farol separado (VU, sequencial, arco-íris cada farol).

## 09/12/2026 — v0.3 (site próprio)
- A pedido dele, saiu do site da Woestehoff: repositório MayconWoes/strobo (público) + GitHub Pages → https://mayconwoes.github.io/strobo/ , sem login. Pasta /strobo removida do site da Woestehoff.

## 09/12/2026 — v0.4
- No Bluefy a conexão deu 'Não conectou: undefined' (erro sem mensagem). Trocados os UUIDs para o formato completo de 128 bits (serviço 0x0427 e FFF1/FFF2/FFF3), erro mostrado por inteiro (nome + mensagem) e registro de cada etapa da conexão.

## 09/12/2026 — v0.5
- 1º teste real no Bluefy (v0.4): conectou, login OK (0C 01), 07 09 → `09 20 10 08 00 00 08 10`, 07 07 → `07 0C 32 00 00 00 00 FF ...` (azul), todos os quadros FFF1 aceitos sem erro, mas os faróis NÃO acenderam (nem cor fixa).
- Diferença achada: o app original manda sempre `19 01` nos bytes 2–3; o site copiava `32 00` da central. v0.5 usa 19 01 (ou o Ajuste 1/2 do explorador), manda a cor fixa logo após o login e tem botões Ligar (07 0C) / Desligar (07 00).

## 09/12/2026 — v0.6
- v0.5 ainda não acendeu. Pelo app oficial (iPhone) os faróis acendem; antes de conectar o site já estavam apagados; carro desligado.
- Log do Android conferido de novo: nenhum pacote perdido. Diferenças restantes copiadas do app: espera 1 s entre notificação e senha; após login 07 0D, 07 09 ×4, 07 07, 07 09; consulta 07 09 a cada 2 s (sinal de vida); NÃO manda 02 (brilho) sozinho ao conectar; liga com 07 00 → 07 0C. Status 07 09 agora aparece no registro quando muda (comparar byte 8: Android 02, site 00).

## 09/12/2026 — v0.7
- Registro da v0.6: login ok, status 07 09 = `64 10 08 00 00 08 10 00` (Android quando funcionava: `... 10 02`). Quadros FFF1 iguais ao app, faróis apagados.
- Hipótese: comando FFF3 `N xx` grava o byte N-1 do status (02 → byte 1 = brilho confirmado). Então `09 02` devolveria o byte 8 a 02. Botão de teste "Acordar faróis (09 02)" na aba Cor fixa, que reconsulta o status e reenvia a cor.

## 09/12/2026 — teste da v0.7 (não acendeu)
- `09 02` não mudou nada: status continua `64 10 08 00 00 08 10 00`. Hipótese descartada.
- Fatos: quadros FFF1 do site são idênticos byte a byte aos do app (log Android) e aceitos; diferença só no estado (byte 8 do status 00 × 02). Ao FECHAR o app oficial (iPhone) os faróis APAGAM; ao abrir, ele os acende → existe um comando de "acordar" que o log antigo não tem (naquele dia a central já estava em 02).
- PRÓXIMO (outro dia, Android emprestado): gravar log HCI com o roteiro: faróis apagados → abrir app e NÃO tocar em nada por 10 s (faróis devem acender) → vermelho → esperar 5 s → fechar o app (apagam) → abrir de novo, esperar 10 s → gerar Relatório de bug. Procurar no log o que o app manda entre o login e o 1º quadro, e o que manda ao fechar.

## 09/12/2026 — v0.8
- Teste automático (aba Cor fixa): 12 candidatos, um a cada 4 s, cada um seguido de 07 09 e quadro vermelho normal. 1 FFF4←quadro vermelho · 2 FFF4←01 · 3 quadro byte0=01 · 4 byte0=03 · 5 byte0=0F · 6 byte4=02 · 7 byte8=02 · 8 FFF3 01 01 · 9 FFF3 01 02 · 10 FFF3 08 02 · 11 FFF3 07 0B · 12 FFF3 07 0A. Evitados comandos que poderiam trocar senha/config.

## 09/12/2026 — v0.9 ✅ ACENDEU
- No teste automático da v0.8 os faróis acenderam no TESTE 9 = FFF3 `01 02` (o teste 8, `01 01`, roda logo antes; a confirmar se só o 01 02 basta).
- v0.9 manda `01 02` logo depois do login (antes dos quadros). Botão "Acordar faróis" na aba Cor fixa também manda 01 02.

## 09/12/2026 — v1.0 e v1.1 (efeitos)
- Com o 01 02 os faróis acenderam pelo site. Ele pediu muitos efeitos no padrão AJK e "pisca trocando de cor"; depois pediu piscar com a cor mudando AOS POUCOS (transição), não a cada piscada.
- MOTOR NOVO (v1.0): antes só a última cor ia para a fila e o "apagar" passava na frente da cor → piscadas perdidas. Agora cada passo [cor, tempo] espera a escrita BLE terminar (~60–90 ms) antes do próximo: toda piscada chega. Escritas em fila única (promise chain); sinal de vida 07 09 a cada 3 s só com a fila vazia.
- Efeitos AJK (tabela de efeitos da saída strobo do manual Rítmico 3.0): troca lenta, strobo lento, lento alternado, rápido, rápido alternado, safety car, strobo especial, especial alternado, fade, fade alternado, ligado direto (+ "pisca trocando cor"). Scan lento e VU ficam para quando acharmos farol separado.
- Criados: arco-íris pisca, batida dupla, tri-cor, metralhadora, disco, relâmpago, sirene, respiração arco-íris, pulso, escada de cores.
- v1.1 Grupo "Pisca com transição" (cor muda aos poucos, mistura suave entre as cores ligadas): pisca degradê, pisca arco-íris suave, rápido degradê, duplo degradê, rajada degradê, brilho + pisca, onda. Ajuste "Suavidade da transição" (piscadas por cor, 3–40). Modo Áudio: cada batida = uma piscada no estilo do efeito (nos de transição a cor também desliza).
- Testado no PC com strobo simulado: todos os 29 efeitos rodam sem erro e mandam os quadros na ordem; áudio com 4 batidas = 4 piscadas de cores diferentes.

## 09/12/2026 — v1.2
- +14 efeitos (grupo "Mais efeitos"): degradê com apagão, pisca crescente, cometa, strobo pesado, rajada tripla, explosão, batimento, oceano, pôr do sol, Brasil, fogo, neon, polícia EUA, festa. Temáticos usam cores próprias (ignoram as cores ligadas). Total 43 efeitos.

## 09/12/2026 — v1.3
- Teste real da v1.1/v1.2: "só pisca vermelho no piscar colorido", quer brilho máximo, e o pisca fica "flicando, estranho".
- Suspeitas: flash de 40 ms + latência BLE irregular (60–90 ms) → luz não chega a acender inteira; byte 2 (19 = 25) pode ser suavização da central; estado salvo (3 h) podia estar só com vermelho ligado.
- Feito: flash padrão 120 ms (faixa 40–400); motor desconta o tempo da escrita BLE da pausa (ritmo regular); brilho `02 XX` enviado ao conectar (100%); migração única do estado salvo (todas as cores, 120 ms, brilho 100, random off); botão "Ligar todas as cores"; ajuste "Resposta da central" (byte 2, 0–60, app = 25) para testar flash mais seco; sinal de vida só quando parado; registro mostra os 12 primeiros quadros de cada efeito escolhido + cores ligadas.
- Pedido pendente: sequência (cada farol acende numa hora) → precisa de comando de farol separado; procurar nos efeitos de fábrica (explorador) ou em novo log do Android.

## 09/12/2026 — v1.4
- Teste real: a COR FIXA (modo 0C) também treme; com byte 2 = 0 MELHOROU → 0C deve ser um efeito de strobo da própria central e o byte 2 é a velocidade dele. Precisa achar o código de cor FIRME.
- Feito: byte 2 padrão 0 (migração m14); código do modo usado nos efeitos/cor fixa virou configurável (S.mc, padrão 0C); no explorador, 'Testar um por um' a cada 4 s e botão 'Usar este código nos efeitos'.

## 09/12/2026 — v1.5
- Ele pediu para desativar o microfone. Hipótese forte: byte 2 do quadro (0C ... P1) = sensibilidade do MICROFONE INTERNO da central (app manda 25; com 0 o tremido melhorou = central parou de reagir ao barulho). Ajuste renomeado 'Microfone da central (0 = desligado)', padrão 0. Botão do microfone do celular mostra LIGADO/desligado.

## 09/12/2026 — v1.6
- Pedido: efeito em sequência (cada farol acende numa hora). Sem comando de farol separado ainda.
- Hipótese: bytes 9 e 14 do quadro (sempre FF) = máscara de faróis. Teste farol separado (aba Efeitos de fábrica), quadro vermelho 2,6 s cada: 1 byte9=01 · 2 byte14=01 · 3 byte9=05 · 4 byte10=01 · 5 byte11=01 · 6 byte12=01 · 7 byte13=01 · 8 byte4=01 · 9 byte8=01 · 10 byte0=01.

## 09/12/2026 — v1.7
- Pedido: piscar mais lento; e piscar SÓ na batida com a cor do degradê mudando.
- Velocidade: pausa = base × (5/vel)^1,3 (vel 1 ≈ 8× mais lento), padrão 3 (migração m17).
- Grupo 'Na batida': 'Batida pelo celular' (liga microfone do iPhone + modo Áudio; cada batida uma piscada, cor desliza pelo degradê) e 'Batida pela central' (hipótese: byte 2 = sensibilidade do microfone interno; manda o degradê com byte 2 = Sensibilidade (padrão 25) e a central pisca sozinha no som, sem atraso de Bluetooth).

## 09/12/2026 — v1.8
- Pedido: bater só com o GRAVE, sem a voz (voz estava acendendo).
- Microfone do celular: FFT 4096 (≈12 Hz por faixa), grave = média 40–110 Hz, voz = 300–2500 Hz; batida só se grave > 0,2, grave > média×(1,3 alta | 1,6 baixa), subida rápida > 0,035, grave > voz×1,35, e 180 ms desde a última.
- O microfone da CENTRAL (efeito Batida pela central / byte 2) não tem filtro: se a voz fizer piscar, baixar a Sensibilidade.

## 09/12/2026 — v1.9
- Teste farol separado (v1.6): TODOS os 10 acenderam os 4 juntos → nenhum desses bytes é máscara de farol.
- Pedido: arco-íris acendendo um farol e apagando o outro em sequência, sem microfone.
- Saída: grupo 'Sequência' usa um efeito de fábrica da central (código S.mseq, padrão 0F — visto no log do app; 12 também) com byte 2 = 25 e o site trocando a cor (arco-íris a cada 500 ms ou cores AJK). Explorador manda os códigos com byte 2 = 25 e tem 'Usar na Sequência'. Falta ele dizer qual código faz corrida.

## 09/12/2026 — v2.0
- Pedido: um botão para ligar/desligar o microfone que fica sempre no estado escolhido.
- Botão 'Microfone: LIGADO/DESLIGADO' no topo (S.micOn, gravado para sempre em localStorage strobo-str04-v2-mic). DESLIGADO: byte 2 de todos os quadros = 0 (microfone da central parado), microfone do celular desligado, modo volta para Auto. LIGADO: byte 2 = 'Sensibilidade do microfone da central' (padrão 25) e microfone do celular ligado (no 1º toque na página, se o navegador permitir). Slider 'Microfone da central' antigo removido. Sequência usa byte 2 = 25.

## 09/12/2026 — v2.1
- Pedido: um botão para ativar o modo sequencial (LEDs apagando e acendendo em sequência).
- Botão 'Modo sequencial' no topo. Sem código confirmado: abre a busca (códigos 00–3F, 4 s cada, vermelho, byte 2 = 25, número grande) com 'É esse!', 'Voltar 1' e 'Parar'; o escolhido vira S.mseq (gravado para sempre em strobo-str04-v2-seq) e ativa 'Sequência arco-íris'. Depois, um toque ativa direto. 'Procurar de novo' no grupo Sequência.

## 10/12/2026 — v3.0 (simplificado)
- Pedido: apagar todos os efeitos e deixar só 1, arco-íris, com opção de apagar e acender o strobo. Respostas: arco-íris ACESO SEM PISCAR; manter Velocidade, Brilho e Microfone; manter os efeitos da Stetsom.
- Feito: tela Arco-íris (botão grande STROBO LIGADO/DESLIGADO, velocidade em segundos por volta, brilho, sensibilidade do microfone da central) + aba Efeitos da Stetsom (◀ código ▶, passar um por um, cor, nomear, lista de nomeados clicável). Microfone no topo (gravado). Removidos: 47 efeitos, memórias, random, cor fixa, testes. Código antigo no commit 63126d4.
- Testado no PC (strobo simulado): arco-íris manda ~25 quadros/s com a cor girando, desligar manda 000000, microfone muda byte 2 para 25, aba Stetsom manda o código; corrigido toque na aba perdido logo após digitar nome.

## 10/12/2026 — v3.1
- Pedido: velocidade de troca aceso/apagado (acende e apaga indo para a cor seguinte).
- 'Velocidade do pisca' 0–10: 0 = aceso sem piscar; 1–10 = ciclo acende+apaga de 1,6 s até 0,13 s (≈0,6 a 7,7 piscadas/s), metade aceso e metade apagado; a cor de cada acesa é a do arco-íris naquele momento (congelada durante a acesa), então cada piscada vem na cor seguinte. 'Velocidade do arco-íris' continua controlando o giro da cor.
