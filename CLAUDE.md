# Rotina do Instagram da WFtec (@wftec_)

Este repositório é **público**. Ele guarda só os arquivos dos posts, que ficam públicos no Instagram de qualquer forma. Nunca coloque aqui nada que não iria para o feed: senhas, tokens, dados de clientes, planilhas internas.

**Pedido do Wanderson Fortunato (dono da WFtec, Natal/RN), em 29/10/2026:**
- **Publicação direta**, sem aprovação prévia, com **dois posts por dia**.
- **Um VÍDEO NOVO todo dia.** Nada de repostar vídeo antigo.
- **Só três assuntos:** **Double Check Folha**, **ferramenta de Sindicatos** e **WFtec Ponto**.
- **FOCO (06/11/2026, pedido do Wanderson):** o peso fica na **ferramenta de Sindicatos** e no **Double Check Folha**. O Ponto entra no máximo 1 vez a cada duas semanas.
- **Objetivo:** ganhar seguidores e, principalmente, fazer o pessoal **entrar em contato**.
- Os fatos de cada produto estão em **`produtos.md`**. Use só o que estiver lá.

## Como publicar

- **Metricool:** marca `blogId 7176830`, fuso `America/Fortaleza`, rede `instagram`.
- **Horários:**
  - **Seg a Sex (dias úteis):** **11:47** (post do almoço) e **18:37** (Reels).
  - Sábado, domingo e feriado: sem post.
  - Por que esses horários:
    - Sprout Social 2026 (software/tecnologia e serviços financeiros): 11h–14h nos dias úteis.
    - Hootsuite 2026: fim da tarde, entre 15h e 19h.
    - Metricool 2026: 18h–21h, com Reels mais fortes à noite.
    - Dados da própria conta no Metricool: picos às 10–12h e às 18h.
  - Revise isso todo mês: rode `getBestTimeToPostByNetwork` e ajuste em até 1 h se os dados da conta mudarem.
- **Envio:** `createScheduledPost` com `autoPublish: true` e `draft: false`.
  - Reels: `instagramData.type = "REEL"` e `videoThumbnailUrl` = capa.jpg.
  - Carrossel: várias imagens em `media`, na ordem.
- **Stories (todo post vai também para os Stories):** para cada post do feed, agende um segundo post `instagramData.type = "STORY"`, **2 minutos depois**, sem `text`.
  - Reels: use o mesmo vídeo. Pode reaproveitar a URL `static.metricool.com` que o Metricool devolveu no post do feed.
  - **Carrossel: TODOS os slides vão para os Stories, um por um (pedido do Wanderson, 06/11).** Só a capa nos Stories deixa a sequência pela metade e fica feio.
    - Gere com `python3 kit/story.py AAAA-MM/AAAA-MM-DD-tema`. Ele cria `-story-1.jpg … -story-N.jpg` (1080×1920, slide centralizado, contagem "2 / 6").
    - Agende um Story por slide, **um minuto depois do outro e na ordem**, começando 2 minutos depois do post do feed (11:49, 11:50, 11:51…).
  - Imagem única: um Story com `-story-1.jpg` (o mesmo `kit/story.py` serve).
  - Registre o Story também em `publicados.md`.
- **Mídia:** use URLs `https://raw.githubusercontent.com/wandersonfortunato1-eng/wftec-midia/main/<caminho>`. O Metricool baixa e copia o arquivo.
  - Faça **commit e push antes** de agendar.
  - Antes de agendar, confira com `curl -sI` que a URL responde 200.
- **Registro:** depois de agendar, acrescente uma linha em `publicados.md` com o id do Metricool, e faça commit e push.
- **Duplicidade:** antes de criar, rode `getScheduledPosts` para o dia-alvo e só crie o horário que estiver vazio.

## Dias sem post

Não há post em sábado, domingo nem nos feriados e emendas abaixo. A tarefa diária, quando o dia seguinte for um desses, termina sem produzir nada.

| Ano | Datas |
| --- | --- |
| 2026 | 02/11 (Finados), 20/11 (Consciência Negra), 24/12 a 01/01 (Natal e Ano-Novo) |
| 2027 | 01/01, 08/02 e 09/02 (Carnaval), 26/03 (Sexta-feira Santa), 21/04 (Tiradentes), 01/05, 27/05 (Corpus Christi), 07/09, 12/10, 02/11, 15/11, 20/11, 24/12 a 31/12 |

Antes de cada ano novo, confira as datas na web e acrescente o ano seguinte aqui.

## O que publicar

### Post da noite: Reels NOVO, todo dia

Os três produtos se revezam assim:

| Seg | Ter | Qua | Qui | Sex |
| --- | --- | --- | --- | --- |
| Sindicatos | Double Check | Sindicatos | Double Check | Sindicatos; a cada 2 semanas, Ponto |

Desde 06/11, o foco é Sindicatos e Double Check Folha (pedido do Wanderson). Sindicatos foi o tema mais visto até agora (veja "Análise da conta").

Cada Reels mostra **um ângulo só**: uma dor, uma função, um número. Vídeo-resumo de tudo não entra. Nunca repita ângulo dos últimos 21 Reels de `publicados.md`.

**Ideias de ângulo:**
- **Double Check Folha:**
  - quem saiu e continuou na folha;
  - a verba que sumiu;
  - filtro por centro de custo;
  - tolerância em reais;
  - salário abaixo do mínimo;
  - líquido negativo;
  - salário-família indevido;
  - custo da folha (INSS patronal e FGTS);
  - arquivos lidos no seu computador;
  - exportar para Excel, CSV ou PDF.
- **Sindicatos:**
  - enquadramento pelo CNPJ e CNAE;
  - cores por tipo de documento;
  - circular do sindicato;
  - aditivo que muda o piso;
  - varredura em mais de 6 mil sites;
  - selo "Nova";
  - aviso dos 60 dias;
  - notificações do dia, com o número real do D1;
  - apresentação da convenção com a cláusula de origem;
  - filtro de vigência;
  - convenção do estado X.
- **Ponto:**
  - batida nunca bloqueada;
  - aviso de possível GPS falso;
  - código de auditoria;
  - hora do servidor;
  - aprovação automática dentro da tolerância;
  - pedido de ajuste;
  - planilha estilo SCI;
  - ocorrências (férias, atestado);
  - motor CLT (tolerância, hora noturna, extras);
  - interjornada de 11h;
  - banco de horas com alerta de 6 meses;
  - fechamento que consolida e estorna;
  - feriados estaduais em 1 clique.

### Post do almoço (11:47): Reels de PRODUTO (Double Check Folha ou Sindicatos)

**Pedido do Wanderson (09/11/2026):** os posts falam SÓ do **Double Check Folha** e da **ferramenta de Sindicatos**. Nada de série educativa (prazos, eSocial, FGTS, 13º etc.). A antiga série de "valor" do almoço foi cancelada.

- O almoço mostra o produto que **não** saiu na noite do mesmo dia:
  - Seg, Qua, Sex (noite = Sindicatos) → almoço = **Double Check Folha**.
  - Ter, Qui (noite = Double Check) → almoço = **Sindicatos**.
  - Na sexta em que a noite for Ponto, o almoço é Sindicatos.
- **Formato:** Reels de 25 a 40 s, mesmo passo a passo do vídeo, capa desenhada (kicker = nome do produto), tipo "REEL". Pasta de voz `voz/AAAA-MM-DD-tema`, com tema diferente do Reels da noite.
- Um ângulo só por vídeo, sem repetir os últimos 21 Reels (as listas de "Ideias de ângulo" valem para os dois horários).
- Legenda com o CTA de produto ("➕ Siga @wftec_" + "💬 Chama no WhatsApp do perfil ou comente QUERO").
- Stories: o mesmo vídeo, 2 minutos depois (11:49).
- Se o Reels falhar, faça carrossel do mesmo produto no lugar.

### Se algo falhar

Se não der para fazer o vídeo (a voz falhou, deu erro na renderização):
- publique um carrossel no horário da noite;
- avise o Wanderson.

Nunca deixe o dia sem post e nunca reposte um vídeo antigo.

## Como fazer o Reels novo (voz do Antonio na nuvem)

1. **Roteiro:** escreva de 5 a 7 falas, uma por linha, em `voz/AAAA-MM-DD-tema/falas.txt`.
   - Fala 1 = gancho em pergunta, até 12 palavras. Última fala = "<produto>. <frase de efeito>. Fale com a gente."
   - Total de 35 a 55 s. **O máximo é 60 s.**
   - Números e siglas por extenso para a voz ler certo ("dez minutos", "I P").
   - **Pronúncia de siglas (pedido do Wanderson):** CNAE se fala como palavra ("cnáe"), não soletrado. Em `falas.txt` escreva **"Cnáe"**.
     - Quando a fala usar grafia de pronúncia, crie também `legendas.txt` (mesmas linhas, grafia correta: "CNAE"). A legenda na tela sai desse arquivo.
     - CNPJ, CPF, FGTS e INSS continuam soletrados, como se fala no DP.
2. **Voz:** faça commit e push. A Action **"Voz do Antonio"** (`.github/workflows/voz.yml`) gera `fala1.mp3…` com `pt-BR-AntonioNeural +14% +2Hz` em cerca de 1 minuto.
   - Acompanhe com `gh api repos/wandersonfortunato1-eng/wftec-midia/actions/runs --jq '.workflow_runs[0]|.status,.conclusion'`.
   - Depois rode `git pull --rebase`.
3. **Composição:** crie `AAAA-MM/AAAA-MM-DD-tema/video.html`, partindo de um modelo de `kit/video/ref/`. O melhor exemplo completo é `2026-10/2026-10-31-ponto-clt/video.html`.
   - Uma cena por fala.
   - Gancho escuro de impacto, depois telas claras que imitam o sistema, depois o outro com logo e CTA.
   - Dados fictícios levam `.mask` e o selo "exemplos ilustrativos".
   - **Atenção:** os `falas.txt` dos modelos `ref/` são antigos. Não copie "Comparativo de Folha" nem "Fortunato".
4. **Configuração:** crie `video.json` com:
   - `{"voz": "voz/AAAA-MM-DD-tema", "min": {"1": 5.2}, "dest": [palavras-chave em laranja], "cues": {...}, "capa": segundos}`.
5. **Cues:** rode `python3 kit/video/build.py PASTA --analisar`. O comando mostra as pausas de cada fala, e com elas você ajusta os `cues` para cada animação cair na palavra certa.
6. **Conferência:** rode `python3 kit/video/build.py PASTA --preview 2,6,10,...`.
   - Olhe os quadros com Read: nada cortado, sobreposto ou vazio demais.
   - Corrija e repita até ficar bom.
7. **CAPA (atenção redobrada, pedido do Wanderson):** a capa NUNCA é um quadro do meio do vídeo, porque esse quadro aparece com legenda e tela pela metade e fica feio na grade do perfil.
   - Gere uma capa desenhada: `python3 kit/capa.py PASTA/capa.jpg "KICKER" "Pergunta com <em>destaque</em>?" "Subtítulo curto"`.
   - O kicker é o nome do produto em caixa alta. O título é a pergunta-gancho, com até cerca de 7 palavras.
   - Tudo fica dentro da faixa central que a grade 3:4 mostra.
   - Rode **depois** do build final, porque o build sobrescreve `capa.jpg`. Olhe a capa com Read antes de publicar.
8. **Renderização:** rode `python3 kit/video/build.py PASTA`. Ele gera `video.mp4` e `capa.jpg` em cerca de 3 minutos.
   - Faça commit só de `video.html`, `video.json`, `video.mp4` e `capa.jpg`. O `.gitignore` já ignora o resto.

## Regras de conteúdo (obrigatórias)

### Nomes de produto

| Use | Não use |
| --- | --- |
| **Double Check Folha** | "Comparativo de Folha" |
| **ferramenta de Sindicatos da WFtec** | "3 ferramentas" |
| **WFtec Ponto** | — |

### Dados pessoais e de empresas

- **Esconda** nomes de clientes, empregados e empresas, CNPJ e CPF. Use uma tarja `.mask` ou dados claramente ilustrativos, com o selo "exemplos ilustrativos".
- **Pode mostrar:** convenções coletivas, sindicatos e números agregados do acervo, que são públicos.

### Por produto

- **Double Check Folha:** não cite o Fortunato (a IA).
- **Ponto:**
  - Não diga "REP", "REP-P", "homologado" nem "certificado".
  - A localização é registrada **só na batida**. Nunca diga que o funcionário é rastreado ou monitorado o tempo todo.
  - A marcação nunca é bloqueada.
- **Notificações de convenção:** só dentro da ferramenta (sino e aba Notificações), fechadas às 8h. Não prometa e-mail nem WhatsApp.

### Números e fatos

- Não invente número. Para dados de convenção, consulte o D1 (`cc3e5370-9d3f-458c-9bb9-5c526ba44457`):
  - tabela `alertas_convencoes`: `dia`, `total`, `por_uf`, `por_origem`;
  - tabela `instrumentos`: `tipo`, `uf`, `descoberto_em`, `vigencia_fim`, `origem`.
- Lei e prazos: confira na web antes de afirmar.

### Legenda

- Português do Brasil.
- Gancho na 1ª linha, de 3 a 6 linhas úteis.
- **CTA de crescimento (06/11):** em todo post, peça uma ação que espalhe ou que traga seguidor.
  - Produto: "➕ Siga @wftec_" + "💬 Quer ver funcionando com as suas empresas? Chama no WhatsApp do perfil ou comente QUERO". O objetivo é contato, então o pedido de contato tem de ser direto.
  - Último slide ou cena de todo post: "Chama no WhatsApp (link na bio)".
- **Primeiro comentário** (`firstCommentText`): uma pergunta simples que dá vontade de responder ("Qual o seu estado?", "Você confere isso hoje como?").
- **Palavras de busca:** a 1ª frase da legenda leva o termo que o pessoal pesquisa no Instagram ("fechamento de folha", "convenção coletiva", "controle de ponto"), porque a busca lê a legenda.
- De 5 a 8 hashtags. Sempre `#wftec`, mais `#departamentopessoal`, `#folhadepagamento`, `#rh`, `#contabilidade` e as do tema. Uma vez por semana, inclua as locais `#contabilidadenatal` e `#natalrn`.

### Alcance para quem não segue (Trial Reels)

- **Terça e quinta,** o Reels sai como **Reels de teste** (`instagramData.type = "TRIAL_REEL"`). O Instagram mostra primeiro só para quem NÃO segue a conta, que é exatamente o público para ganhar seguidor.
- Ele não aparece na grade até ser compartilhado com os seguidores. Isso pode ser feito pelo app, se o resultado for bom.
- Nos outros dias, Reels normal.
- Toda segunda, na leitura das métricas, compare o alcance dos Trial Reels com o dos normais e anote aqui.

## Análise da conta (29/10/2026)

**Números da conta:** 481 seguidores e 7 Reels publicados à mão antes desta rotina. Visualizações de cada Reels:

| Reels | Visualizações |
| --- | --- |
| "Pensou que Sindicatos era só busca de convenção?" | **299** |
| Double Check "O que mudou na folha deste mês?" | 231 |
| FAQ da Busca de Convenções | 201 |
| "Site por site?" | 186 |
| Ponto "Cada batida, um ponto no mapa" | 140 |
| "Atenção, DP! 17:11:55" | 72 |
| "Ainda procurando convenção site por site?" | não lido |

**O que os números dizem:**
- O que mais rende:
  - **pergunta no primeiro quadro**;
  - **tema Sindicatos**;
  - **tela clara do sistema**.
- O que menos rende: alerta genérico em fundo escuro ("Atenção, DP!").

**Os 7 vídeos de `backlog/` JÁ FORAM POSTADOS e não devem ser repostados.**

**Leitura de 02/11/2026 (Reels de 27/10 a 02/11, via Metricool):**
- "Saiu convenção nova da sua categoria…" (Sindicatos, 30/10): 24 visualizações, alcance 11, tempo médio 5,1 s, 0 compartilhamentos e 0 salvamentos.
- "Seu ponto calcula a CLT sozinho…" (Ponto, 29/10): 19 visualizações, alcance 13, tempo médio 3,2 s, 0 compartilhamentos e 0 salvamentos.
- Conclusão: amostra pequena e tempo médio baixo (3 a 5 s). O que pesa é o primeiro segundo: a pergunta-gancho tem de aparecer já no quadro 1 e ser curta. Sindicatos segue na frente. Ganchos com uma dor concreta (uma verba, uma batida) em vez de lista de funções.

**Leitura de 09/11/2026 (posts de 03/11 a 09/11, via Metricool):**
- Reels: "Qual convenção vale para cada cliente seu?" (Sindicatos, Minhas empresas, 05/11) foi disparado o melhor: **129 visualizações, alcance 100, 2 compartilhamentos**, tempo médio 4,0 s. Os outros Reels ficaram entre 12 e 15 visualizações (Ponto banco de horas 13; Ponto GPS falso 12; Double Check verba que sumiu 15, mas com o maior tempo médio: 12,0 s).
- Feed: carrossel "868 convenções novas em 7 dias" (Sindicatos, número real do D1) liderou com 70 e 45 nas duas primeiras métricas e 1 compartilhamento; os demais posts de feed ficaram entre 23 e 31.
- Seguidores: 483 → 484 (+1 na semana).
- Trial Reels × normais: ainda sem Trial Reels publicado; o primeiro sai em 10/11 (Double Check custo da folha). Comparar na próxima leitura.
- Conclusão: o que mais rende é **Sindicatos falando com o contador sobre a carteira de clientes** ("cada cliente seu", "o CNPJ do seu cliente") e **número real do acervo**. O Double Check segura mais a atenção (12 s) quando mostra uma dor concreta. Ponto rende pouco: manter só a cada duas semanas. Ganchos: falar de "seu cliente" e usar números reais do D1 sempre que couber.

**Leitura de 16/11/2026 (posts de 09/11 a 16/11, via Metricool):**
- **Problema grave:** desde 10/11, TODOS os posts agendados pela rotina (Reels e Stories de 10, 11, 12, 13 e 16/11) ficaram com status ERROR no Metricool: "You have reached your Metricool account limit". Nada disso foi ao ar. O Wanderson foi avisado em 16/11; é preciso ampliar o plano/limite do Metricool.
- O único Reels publicado na semana foi o postado à mão em 10/11 ("Mais de 9 mil documentos sindicais novos em 60 dias. Quais são dos seus clientes?", Sindicatos/Minhas empresas): **120 visualizações, alcance 90, tempo médio 3,7 s, 1 compartilhamento**.
- Feed: nenhum post de feed na semana.
- Seguidores: 484 → 483 (−1).
- Trial Reels × normais: ainda sem comparação, porque os Trial Reels de 10/11 e 12/11 não saíram (limite do Metricool).
- Conclusão: de novo, Sindicatos + "seus clientes" + número real do acervo é o que alcança. Manter esse gancho. Como os ângulos de 10 a 16/11 não foram ao ar, eles podem voltar quando o limite for resolvido (com vídeo novo).

**Leitura de 23/11/2026 (posts de 16/11 a 23/11, via Metricool):**
- **O problema continua:** TODOS os posts agendados pela rotina de 17, 18, 19 e 23/11 (Reels e Stories) seguem com status ERROR, "You have reached your Metricool account limit". Nada foi ao ar. O Wanderson foi avisado de novo em 23/11.
- Reels e feed: nenhum dado na semana, porque nada foi publicado.
- Seguidores: 484 (16/11) → 487 (22/11), +3 na semana, mesmo sem post novo.
- Trial Reels × normais: ainda sem comparação (nenhum Trial Reels saiu).
- Conclusão: sem dado novo. Manter o que funcionou: Sindicatos com "seu cliente" e número real do D1; Double Check com uma dor concreta.

**Leitura de 01/12/2026 (posts de 23/11 a 30/11, via Metricool):**
- **O problema continua:** TODOS os posts agendados pela rotina de 23 a 30/11 (Reels e Stories, inclusive os de 30/11) ficaram com status ERROR, "You have reached your Metricool account limit". Nada foi ao ar pela terceira semana seguida. O Wanderson foi avisado de novo em 30/11.
- Reels e feed: nenhum dado na semana (nada publicado).
- Seguidores: 487 (22/11) → 486 (23 a 29/11), −1 na semana.
- Trial Reels × normais: ainda sem comparação (nenhum Trial Reels saiu).
- Conclusão: sem dado novo. Manter Sindicatos com "seu cliente" + número real do D1 e Double Check com uma dor concreta.

**Leitura de 08/12/2026 (Reels de 30/11 a 07/12, via Metricool):**
- **Os posts voltaram a sair a partir de 01/12.** O limite do Metricool ainda aparece às vezes: o Reels de 07/12 11:47 (Double Check férias ou erro) deu ERROR de novo ("account limit") e foi reenviado às 13:32, quando saiu.
- Reels: "Quantos documentos sindicais novos saem num dia só?" (Sindicatos, notificações do dia com o número real do D1, 01/12 11:47) foi disparado o melhor: **184 visualizações, alcance 133, 2 compartilhamentos**, tempo médio 3,5 s. Depois, "Convenção, acordo, aditivo ou circular" (Sindicatos, tipos de documento com números do D1, 03/12): 57 visualizações, alcance 39, 1 compartilhamento. Os outros ficaram entre 11 e 20 (vencendo em 60 dias 20; ficha + comunicado 15; Double Check busca pelo nome 11, tempo médio 6,3 s; tolerância em reais 11).
- Feed: nenhum post de feed (só Reels).
- Seguidores: 485 (30/11 a 04/12) → 486 (05/12), +1 na semana.
- **Trial Reels × normais:** os dois Trial Reels (Double Check, 01/12 e 03/12) aparecem com 0 visualizações no Metricool, contra 11 a 15 dos Reels normais de Double Check. Pode ser que o Metricool não leia as métricas de Trial Reels; conferir no app do Instagram antes de concluir.
- Conclusão: o que mais alcança é **Sindicatos + número real do D1 de um dia ou de uma semana, falando do "seu cliente"**. O Double Check segura mais a atenção (6 s) quando mostra um caso concreto. Seguir com Sindicatos e números do D1 no almoço e uma dor concreta no Double Check.

**Leitura de 15/12/2026 (Reels de 07/12 a 14/12, via Metricool):**
- **O limite voltou a travar tudo:** TODOS os posts agendados pela rotina de 08, 09, 10, 11 e 14/12 (Reels, Trial Reels e Stories) ficaram com status ERROR, "You have reached your Metricool account limit". Nada disso foi ao ar. O Wanderson foi avisado em 14/12.
- Só saíram os dois Reels de 07/12: "Circular do sindicato do seu cliente" (Sindicatos, 171 circulares em 30 dias, D1): **57 visualizações, alcance 42, 1 compartilhamento**, tempo médio 3,5 s; "Férias ou erro" (Double Check): 12 visualizações, alcance 8, tempo médio 4,5 s.
- Feed: nenhum post de feed.
- Seguidores: 487 (07/12) → 486/487 (08 a 13/12), estável (+1 e −2 nos ganhos/perdas diários).
- Trial Reels × normais: sem comparação (nenhum Trial Reels saiu na semana).
- Conclusão: de novo, Sindicatos + "seu cliente" + número real do D1 rende mais que Double Check. Manter. Os ângulos de 08 a 14/12 podem voltar com vídeo novo quando o limite for resolvido.

**Leitura de 22/12/2026 (Reels de 14/12 a 21/12, via Metricool):**
- **O limite continua travando tudo:** TODOS os posts agendados pela rotina de 14 a 21/12 (Reels, Trial Reels e Stories, inclusive 18/12 e 21/12) ficaram com status ERROR, "You have reached your Metricool account limit". Nada foi ao ar pela rotina. O Wanderson foi avisado de novo em 21/12.
- Só saiu o Reels postado à mão em 16/12, "Convenção coletiva: e se a do seu cliente aparecesse em segundos?" (Sindicatos, Busca de Convenções ainda mais completa): **109 visualizações, alcance 82, tempo médio 2,8 s, 1 compartilhamento**, 0 salvamentos.
- Feed: nenhum post de feed.
- Seguidores: 486 em todos os dias de 14 a 19/12 (0 ganhos e 0 perdas).
- Trial Reels × normais: sem comparação (nenhum Trial Reels saiu).
- Conclusão: de novo, só o que é postado à mão alcança, e Sindicatos + "seu cliente" segue rendendo (82 a 133 de alcance). Manter o gancho. Enquanto o limite não for resolvido no Metricool, os posts agendados não saem.

**Atualização:** o Metricool só tem dados a partir de 29/10. Toda segunda-feira, leia as métricas de Reels da semana anterior com `getAnalyticsDataByMetrics`:
- Campos: `IGRE02` (data), `IGRE03` (texto), `IGRE23` (visualizações), `IGRE11` (alcance), `IGRE24` (tempo médio), `IGRE27` (retenção), `IGRE21` (compartilhamentos), `IGRE12` (salvamentos).
- Anote as conclusões aqui e ajuste ganchos e temas.

## Visual dos carrosséis e imagens

- Use o **`kit/base.css`**, 1080×1350:
  - fundo `#F6F2EF`, laranja `#F15A25`, títulos em Archivo itálico 900, texto em IBM Plex;
  - classe `.dark` para slides escuros.
- Escreva um HTML em `AAAA-MM/AAAA-MM-DD-tema.html`, com um `<section class="slide">` por slide.
- Gere com `python3 kit/render.py <html> <prefixo>`.
  - Modelos: `kit/exemplo.html` e `2026-10/2026-10-30-double-check-folha.html`.
- Olhe os PNGs com Read e converta para JPG (qualidade 90).
- Primeiro slide: gancho em pergunta. Último slide: CTA com wftec.com.br.
