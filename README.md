# Skills para o Claude Desktop

Esta pasta tem 24 skills prontas para instalar no aplicativo do Claude, sem usar linha de comando.

Uma skill é um pacote de instruções que ensina o Claude a fazer um trabalho específico, como ler um extrato ou conferir um relatório. Depois de instalada, você não precisa chamá-la: peça o que quer, com suas palavras, e o Claude escolhe a skill certa.

## Como instalar

1. Abra o Claude no computador e entre na sua conta.
2. Clique no seu nome e abra **Settings > Capabilities**. Deixe ligada a opção **Code execution and file creation** (em algumas contas, **Create and edit files**). Sem ela, as skills não funcionam.
3. Na barra lateral, clique em **Plugins**. Se não aparecer, procure em **Customize > Plugins**.
4. Clique em **Add** (ou **New**) e depois em **Upload plugin**.
5. Escolha um arquivo `.zip` desta pasta e clique em **Upload**. **Não descompacte o arquivo:** envie o `.zip` como está.
6. Repita os passos 4 e 5 para cada skill que quiser. É um arquivo por vez.
7. Abra uma conversa nova e faça um pedido.

Os nomes dos botões podem aparecer em português ou mudar um pouco com o tempo. Não precisa instalar todas: escolha pela tabela abaixo.

## Por onde começar

| Você quer | Instale |
|---|---|
| Juntar documentos e montar um caso | `investigative-notebook.zip`, `document-intelligence.zip` e `evidence-provenance.zip` |
| Saber para onde foi o dinheiro | `financial-intelligence.zip` |
| Conferir uma mensagem com cara de golpe | `phishguard360.zip` |
| Saber de que provedor é um IP ou onde está um site | `analise-ip-intelligence.zip` e `domain-intelligence.zip` |
| Transcrever um áudio | `transcriforense.zip` |
| Melhorar um texto | `redator-inteligente.zip` |
| Conferir um relatório antes de assinar | `advogado-do-diabo.zip` |
| Proteger seu celular e suas contas | `opsec-specialist.zip` e `cybershield.zip` |

## O que cada skill faz

### Montar e analisar o caso

#### Investigative Notebook

Arquivo: `investigative-notebook.zip` · versão 3.1.0

Reúne BO, depoimentos, extratos, ligações e planilhas em um caso só. Mostra quem se liga a quem, a linha do tempo, o mapa e o relatório, sempre com a fonte de cada informação. Também avisa o que vence primeiro, como registro de acesso e imagem de câmera.

**Peça assim:**

- *"Anexei o BO, dois depoimentos e o extrato da vítima. Monte um caso e mostre quem se liga a quem."*
- *"O que vence primeiro neste caso?"*

**Atenção:** Guarde o arquivo `caso.json` que ele entrega: é com ele que você continua em outra conversa.

#### Link Analysis

Arquivo: `link-analysis.zip` · versão 2.1.1

Responde perguntas sobre a rede de um caso: quem é a pessoa mais central, quem liga dois grupos e qual o caminho entre duas pessoas, com a prova de cada elo.

**Peça assim:**

- *"Qual a ligação entre João e a Empresa X? Mostre a prova de cada elo."*
- *"Quem liga esses dois grupos?"*

**Atenção:** Precisa de um caso já montado ou de uma planilha de ligações. Ser central na rede não é ser culpado.

#### Timeline & Geospatial

Arquivo: `timeline-geospatial.zip` · versão 1.1.0

Junta tempo e lugar: em que ordem as coisas aconteceram, quem estava onde e se dava tempo de ir de um ponto ao outro.

**Peça assim:**

- *"Ele diz que estava em Itabaiana às 14h, mas o telefone tocou em Aracaju às 14h20. Dá?"*
- *"Importe esta planilha de antenas e mostre o trajeto no mapa."*

**Atenção:** Antena de celular mostra uma região, não um endereço. E o telefone estar no lugar não prova que o dono estava.

#### Hypothesis Engine

Arquivo: `hypothesis-engine.zip` · versão 1.1.0

Ajuda a pensar um caso já montado: o que sustenta cada hipótese, o que a contradiz e o que falta verificar.

**Peça assim:**

- *"O que ainda falta verificar neste caso, por ordem de importância?"*
- *"Compare duas hipóteses: ele é o autor, ou emprestou a conta sem saber."*

**Atenção:** Só usa o que está no caso. Sugestão é sugestão: quem decide é você.

#### Case Correlation

Arquivo: `case-correlation.zip` · versão 1.1.0

Compara dois ou mais casos e mostra o que se repete: telefone, conta, chave Pix, pessoa ou modo de agir.

**Peça assim:**

- *"Compare estes três casos. Algum telefone ou conta aparece em mais de um?"*

**Atenção:** Precisa dos arquivos `caso.json` do Investigative Notebook. Coincidência indica o que verificar, não prova que o autor é o mesmo.

#### Entity Resolution

Arquivo: `entity-resolution.zip` · versão 1.1.0

Ajuda a decidir se dois registros são da mesma pessoa, empresa ou conta: nome escrito diferente, homônimo, cadastro repetido.

**Peça assim:**

- *""José R. Lima" e "Jose Roberto Lima" são a mesma pessoa? O que sustenta isso?"*
- *"Cruze estas duas planilhas e mostre quem aparece nas duas."*

**Atenção:** Nunca junta registros sozinha. A decisão é sua e pode ser desfeita.

#### Evidence & Provenance

Arquivo: `evidence-provenance.zip` · versão 1.1.1

Cuida da prova: registra cada arquivo com um código que revela qualquer alteração, guarda por quem passou e mostra de que página saiu cada informação. Também faz um relatório em que você clica e vê a prova.

**Peça assim:**

- *"Registre estes arquivos como evidência do caso, recebidos hoje por ofício."*
- *"Transforme este relatório num relatório clicável."*

**Atenção:** O código prova que o arquivo não mudou desde o registro, não que o conteúdo é verdadeiro.

#### Advogado do Diabo

Arquivo: `advogado-do-diabo.zip` · versão 1.0.0

Lê seu relatório ou representação como a defesa leria e aponta o que ela atacaria, do mais grave ao menos grave, com a correção.

**Peça assim:**

- *"Vou assinar este relatório amanhã. O que a defesa vai atacar?"*
- *"Me prepara para a audiência: o que vão me perguntar?"*

**Atenção:** Aponta os problemas, mas não reescreve a peça.

### Ler documento, dinheiro, áudio e imagem

#### Document Intelligence

Arquivo: `document-intelligence.zip` · versão 2.1.1

Lê PDF, foto de documento, depoimento, contrato e comprovante e tira deles nomes, CPF, contas, valores e datas, com a página de onde saíram. Também compara versões e acha contradições.

**Peça assim:**

- *"Extraia as pessoas, contas e telefones destes três depoimentos, com a página de cada um."*
- *"O que mudou entre as duas versões deste contrato?"*

**Atenção:** Foto ruim ou letra de mão pode ser lida errado. Confira no original.

#### Financial Intelligence

Arquivo: `financial-intelligence.zip` · versão 2.1.0

Lê extratos e segue o dinheiro: de onde veio, para onde foi, em quanto tempo e por quais contas.

**Peça assim:**

- *"Para onde foi o dinheiro que entrou nesta conta em 21/09?"*
- *"Essa conta tem jeito de conta de passagem? Mostre as transações."*

**Atenção:** Diga como conseguiu o extrato (ordem judicial, a própria vítima). O resultado diz "compatível com", não conclui crime.

#### TranscriForense

Arquivo: `transcriforense.zip` · versão 1.4.1

Transcreve áudio e vídeo ao pé da letra, com o minuto e quem fala. O que não dá para ouvir fica marcado, em vez de inventado.

**Peça assim:**

- *"Transcreva este áudio para juntar no inquérito."*
- *"Transcreva para uso interno. A primeira voz é a vítima."*

**Atenção:** Precisa baixar um programa de transcrição, o que pode não ser possível no chat. Se falhar, use a aba **Code**. Ouça os trechos marcados antes de assinar.

#### Sistema Pericial ALPR

Arquivo: `sistema-pericial-alpr.zip` · versão 4.6.0

Lê placa de veículo em foto ou imagem de câmera, letra por letra, procura sinais de adulteração e entrega um laudo com o grau de certeza.

**Peça assim:**

- *"Analise a placa deste veículo. É um quadro da câmera da avenida, de 03/10 às 21h14."*
- *"A foto ficou escura e a placa está pequena. Clareia e lê."*

**Atenção:** Não diz quem é o dono nem consulta o DETRAN. O laudo é apoio, não substitui a perícia oficial.

### Pesquisar pessoa, site, rede social, IP e cripto

#### OSINT Intelligence

Arquivo: `osint-intelligence.zip` · versão 2.0.1

Pesquisa pessoa, empresa, telefone ou e-mail em fontes públicas e guarda a fonte e a data de cada achado. Também monta o plano de pesquisa e explica como pedir dados ao exterior.

**Peça assim:**

- *"Levante os sócios e a situação deste CNPJ."*
- *"Monte o plano de pesquisa em fontes abertas sobre esta empresa."*

**Atenção:** Nome igual não é a mesma pessoa. O site pesquisado pode registrar que alguém consultou.

#### Domain Intelligence

Arquivo: `domain-intelligence.zip` · versão 1.1.0

Diz o que se pode afirmar sobre um site: quem registrou, onde está hospedado, desde quando existe e se dois sites são do mesmo grupo.

**Peça assim:**

- *"Analise o site loja-exemplo[.]com[.]br. O golpe foi em 21/09 às 10h."*
- *"Este endereço imita a marca de algum banco?"*

**Atenção:** Escreva o endereço com colchetes, como no exemplo, para ninguém clicar sem querer. Sinal de golpe não é veredito.

#### Análise IP Intelligence

Arquivo: `analise-ip-intelligence.zip` · versão 2.2.1

Explica um endereço IP: de que provedor é, se é residência, celular, empresa ou VPN, o que pedir para chegar ao responsável e até quando o provedor guarda os registros.

**Peça assim:**

- *"Analise o IP 203.0.113.45, que aparece no acesso à conta da vítima em 14/09/2026 às 22:41:07, horário de Brasília."*
- *"Que tipo de IP é este? Dá para descobrir quem está por trás?"*

**Atenção:** IP não é pessoa. Informe sempre data, hora com segundos e fuso.

#### Crypto Investigator

Arquivo: `crypto-investigator.zip` · versão 4.1.0

Orienta o rastreamento de Bitcoin, USDT e outras criptomoedas: para onde foi o valor, que corretora procurar, o que pedir e como apreender.

**Peça assim:**

- *"A vítima pagou para este endereço. Que rede é e para onde foi o dinheiro?"*
- *"Que dados posso pedir à corretora para chegar ao titular?"*

**Atenção:** Ela pede que você traga os dados do site de consulta da rede; não consulta sozinha sem a sua autorização. Não dá conselho de investimento.

#### DarkWeb Investigator

Arquivo: `darkweb-investigator.zip` · versão 4.3.0

Apoia a investigação de crimes na dark web: analisa anúncios, perfis e mensagens que você trouxer, indica os crimes e o caminho para chegar ao autor.

**Peça assim:**

- *"Recebemos esta denúncia de venda de dados de clientes. Vale investigar?"*
- *"Este é o texto de 15 anúncios do mesmo vendedor. Como chegar a ele?"*

**Atenção:** Não entra na dark web por você e não ensina a comprar nem a se esconder.

### Ameaças digitais e proteção

#### Malware / Artifact Analysis

Arquivo: `malware-artifact-analysis.zip` · versão 2.1.0

Examina um arquivo suspeito sem abri-lo: o que é, o que parece capaz de fazer e para onde aponta.

**Peça assim:**

- *"A vítima instalou este aplicativo. O que ele faz?"*
- *"Este documento tem algo escondido?"*

**Atenção:** Não abra o arquivo suspeito para testar. O antivírus pode apagá-lo antes do envio.

#### CTI Monitor

Arquivo: `cti-monitor.zip` · versão 1.1.0

Pesquisa fontes públicas e monta um boletim sobre golpes, vazamentos, vírus e ataques, com data, link e grau de confiança.

**Peça assim:**

- *"Faça o boletim desta semana, com foco no Brasil."*
- *"O que saiu nos últimos 30 dias sobre golpe com Pix?"*

**Atenção:** Precisa da busca na internet ligada na conversa. Empresa citada por criminosos aparece como alegação até alguém confirmar.

#### PhishGuard360

Arquivo: `phishguard360.zip` · versão 2.3.0

Analisa mensagem, e-mail, link ou QR Code com cara de golpe e diz o que fazer agora. Também ajuda a treinar equipes.

**Peça assim:**

- *"Recebi este SMS do banco. É golpe? [cole o texto]"*
- *"A vítima pagou um Pix de R$ 1.850 depois desta mensagem. O que ela deve fazer agora?"*

**Atenção:** Cole o texto ou mande o print. Não clique no link para conferir.

#### CyberShield

Arquivo: `cybershield.zip` · versão 4.2.0

Ajuda a escolher e configurar ferramentas de privacidade e segurança: VPN, navegador, senhas, roteador, aplicativo de mensagem.

**Peça assim:**

- *"Quero deixar meu celular mais seguro. Por onde começo? Explique para leigo."*
- *"Compare Signal e WhatsApp para falar de assunto sigiloso."*

**Atenção:** Nenhuma ferramenta garante anonimato total. Confira preço e situação no site oficial.

#### OPSEC Specialist

Arquivo: `opsec-specialist.zip` · versão 2.3.0

Ajuda uma pessoa ou equipe em risco a se proteger: perseguição, celular vigiado, conta invadida, trabalho de campo. Começa por quem ameaça e diz a ordem de agir.

**Peça assim:**

- *"Meu WhatsApp foi invadido agora. O que faço primeiro?"*
- *"Uma vítima diz que o ex sempre sabe onde ela está. O que orientar sem alertar o agressor?"*

**Atenção:** Em perigo imediato, ligue 190 antes de qualquer coisa.

### Escrever e traduzir

#### Redator Inteligente

Arquivo: `redator-inteligente.zip` · versão 5.4.0

Corrige, melhora, resume ou reescreve texto em português sem mudar o sentido. Mexe só no que você pedir.

**Peça assim:**

- *"Revisa este trecho do relatório. Só os erros, não mexe no estilo."*
- *"Reescreva este resumo para caber em 1.500 caracteres."*

**Atenção:** Não confere se o que está escrito é verdade. Leia antes de assinar.

#### Polyglot Translator

Arquivo: `polyglot-translator.zip` · versão 3.1.0

Traduz entre português, inglês e outros idiomas, respeitando o país e o grau de formalidade.

**Peça assim:**

- *"Traduza este ofício para um pedido de cooperação com os Estados Unidos."*
- *"Deixe este e-mail em inglês mais natural."*

**Atenção:** Não é tradução juramentada.

## Se algo der errado

| Problema | O que fazer |
|---|---|
| Não aparece **Upload plugin** | Em conta de empresa, só o administrador pode liberar. Peça a ele |
| O arquivo é recusado | Confira se enviou o `.zip` original, sem descompactar nem renomear o que há dentro |
| A skill não entra em ação | Abra uma conversa nova. Se continuar, diga o nome: *"use a skill phishguard360"* |
| Aparecem duas skills com o mesmo nome | Abra a mais antiga, clique no menu e em **Remove** |
| Quer desligar uma skill sem apagar | Abra a skill em **Plugins** e desligue o botão |
| Quer atualizar | Envie o `.zip` novo do mesmo jeito. O número da versão está nesta página |

## Antes de usar com caso real

- **O que você envia vai para os servidores da Anthropic**, empresa do Claude. Só envie dado sigiloso se a sua instituição permitir.
- **Mande só o necessário.** Troque nomes por "Vítima 1" quando o nome não fizer diferença.
- **Guarde os arquivos originais** e trabalhe com cópias.
- **Confira o resultado.** As skills ajudam a analisar e a escrever, mas não substituem laudo oficial, parecer jurídico nem a decisão de quem assina.
- **Pasta inteira ou áudio longo:** use a aba **Code** do aplicativo, que trabalha direto nos arquivos do computador. Ela precisa do Python instalado; peça ajuda a alguém da informática se for o caso.
