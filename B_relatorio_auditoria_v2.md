# B_relatorio_auditoria_v2: segunda auditoria do relatório da URA da Caixa no Seguro-Desemprego

**Objeto:** `B_relatorio_assistente_v2.md`, versão consolidada após a auditoria da v1 (`B_relatorio_auditoria_v1`).
**Data:** 21/12/2026.
**Escopo:** (a) se cada um dos 34 achados da v1 foi de fato endereçado; (b) falhas novas introduzidas na v2; (c) pontos que seguem abertos. Questões cosméticas ficaram de fora.

**Método.** A autoavaliação do Anexo A da v2 não foi aceita como prova. Cada tratamento declarado foi comparado com o corpo do texto, e as afirmações novas de maior risco foram checadas contra a fonte primária quando havia acesso: o Termo de Contrato nº 07/2026, o texto do Decreto 13.135/2026 no Planalto, a Lei 15.399/2026, a página do Portal FAT, os Relatórios Integrados da Caixa, as notícias oficiais do TCU e a reportagem da Exame. Os marcadores `[cite: N]` da v2 não puderam ser checados um a um, porque não há lista de referências numerada no arquivo. Esse problema estrutural está registrado como N9.

---

## 1. Veredito

A v2 é muito melhor que a v1. A tese econômica virou hipótese testável, o contrato assinado entrou no texto, o novo Decreto do SAC e o Acórdão 1621/2026 viraram eixos do mapa, e os atores omitidos foram incluídos. Ainda assim, **ela não está pronta para virar base do Mapa de Atores sem uma terceira rodada curta**, por três razões:

1. **As correções trouxeram erros de detalhe novos.** Os principais estão na descrição do contrato: horário de assinatura, número de processo e a natureza da correção pela SELIC.
2. **A cadeia de evidência regrediu.** Para os fatos novos e mais importantes, a v2 cita blogs, escritórios de advocacia e URLs de busca do TCU com termos alheios ao tema, embora as páginas oficiais existam. É o mesmo padrão que a v1 recebeu como F1 (severidade alta).
3. **Há pendências artificiais.** Itens que já tinham fonte primária indicada continuam marcados como "pendentes", e num caso a própria auditoria é tratada como fonte.

**Placar dos 34 achados da v1**

| Situação | Qtd. | IDs |
| --- | --- | --- |
| Resolvido | 21 | E3, E4, E7, E8, L1, L2, L4, L5, I1, I2, I3, F3, F4, F5, A1, A2, A4, O1, O5, O6, O7 |
| Resolvido, mas a correção trouxe falha nova | 4 | E1, O2, O3, O4 |
| Parcialmente resolvido | 8 | E2, E5, L3, I4, F1, F2, F6, A3 |
| Achado da v1 retirado (erro da auditoria) | 1 | E6 |

**Falhas novas:** 10 (6 de severidade média e 4 de severidade baixa; nenhuma alta).
**Pontos abertos relevantes:** 8 (seção 5).

---

## 2. Correções da própria auditoria v1

Uma auditoria rigorosa também revisa a si mesma. Dois achados da v1 não se sustentam como foram escritos.

**E6 (retirado).** A v1 disse que a frase "bancarizou 38 milhões de pessoas antes fora dos cadastros públicos" misturava dois conceitos. Mas o próprio [Relatório Integrado Caixa 2020](https://api.mziq.com/mzfilemanager/v2/d/fb86b0b8-b4e9-407b-a575-ba3668a566a9/7b96722b-17a7-7174-0977-42d06a0508ff?origin=1) diz que a operação "identificou 38 milhões de pessoas que nunca constaram em cadastros do governo". Outro documento da Caixa afirma que o banco "[encontrou e bancarizou 38 milhões de pessoas consideradas 'invisíveis'](https://api.mziq.com/mzfilemanager/v2/d/459de3da-4ebd-417c-a1e6-80ebf09194fe/3a639e1e-cf7a-9f06-1145-bae06ef8ef10?origin=2)". O texto da v1 parafraseava fielmente uma alegação da própria Caixa, e a defesa (b) da v2 procede.
- Ressalva que permanece: trata-se de **autodeclaração institucional**. O número de 38 milhões aparece também no Relatório de Gestão 2020 do Ministério da Cidadania, como pessoas cadastradas pelo aplicativo do Auxílio. A v2 deveria apresentá-lo como "segundo a Caixa", e não como \[Fato\] neutro.
- A pendência "(c) confronto com a passagem lida pela auditoria" pode ser encerrada: as duas passagens existem no RI 2020 e não se contradizem.

**E2 (rebaixado de "erro" para "não comprovado").** A v1 afirmou de forma categórica que a Res. CODEFAT 1.031/2025 "não trata de dados para o SINE", sem ter lido o texto integral do art. 51. A ementa oficial no [Portal FAT](https://portalfat.mte.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/) diz que a norma serve para "atualizar disposições relativas à habilitação do trabalhador resgatado", e o núcleo do achado está correto. Ainda assim, é possível que o art. 51 reescrito tenha um parágrafo sobre o SINE. A situação atual está na seção 3.

---

## 3. Verificação item a item dos 34 achados

### 3.1 Erros factuais

| ID | Situação | Avaliação |
| --- | --- | --- |
| E1 | **Resolvido, com falha nova** | O contrato assinado (Termo nº 07/2026, R$ 2,25 por parcela, vigência de 16/04/2026 a 16/04/2031, IMR no Anexo V) está incorporado. Mas a descrição traz detalhes não localizados ou imprecisos: ver **N1**. |
| E2 | **Parcial** | A v2 restringiu o alcance (só dados do resgatado), o que melhora o texto. Mas afirma como \[Fato\] que a Res. 1.031/2025 "alterou especificamente o art. 51 \[…\] para tornar os dados do trabalhador resgatado acessíveis às unidades do SINE", sem transcrever o dispositivo. A ementa oficial fala só em habilitação. Uma fonte secundária ([Caltrab](https://caltrab.com/calculadoras/parcelas-por-tempo-de-desemprego/)) descreve o art. 51 como "habilitação do trabalhador resgatado". O encaminhamento do resgatado ao SINE para qualificação e recolocação já está em lei desde 2002 (Lei 7.998/1990, art. 2º-C, §1º, incluído pela Lei 10.608/2002). **Correção exigida:** transcrever o parágrafo do art. 51 que menciona o SINE, com a página do DOU de 19/12/2025. Se ele não existir, atribuir a regra à Lei 7.998. |
| E3 | Resolvido | O 111 foi corrigido para Atendimento Bolsa Família. A afirmação de que o Serasa "ainda indica" o 111 para o Cartão Cidadão não foi reverificada. |
| E4 | Resolvido | Fatia de 23% (cerca de 397 mil atendimentos) incluída. Ressalva de fonte em **N3**: entre as fontes está um boletim partidário ("Galera Vermelha"), quando há reprodução de nota do MTE. |
| E5 | **Parcial** | A v2 mantém "112 milhões de contas no RI 2021" e marca como "pendente" a conferência no Relatório de Análise de Desempenho (RAD) 1T22. Essa conferência já tinha sido feita e linkada na auditoria v1: o [RAD 1T22](https://api.mziq.com/mzfilemanager/v2/d/fb86b0b8-b4e9-407b-a575-ba3668a566a9/7619f407-6b9e-8255-bf17-dcc82857e0ff?origin=1) registra "mais de 112 milhões de contas \[…\] abertas até o final do 1T22". É uma pendência artificial: basta citar o RAD e datar "até mar/abr 2022". |
| E6 | **Retirado** | Ver seção 2. |
| E7 | Resolvido | LAI (20+10 dias), ouvidoria (30+30), Ouvidoria Caixa (10 dias) e SAC (7 dias) agora aparecem separados corretamente. |
| E8 | Resolvido | O assistente virtual 24h do WhatsApp entrou, com a ressalva honesta de que o Seguro-Desemprego não aparece listado no detalhe do canal. Os dados novos do Relatório de Sustentabilidade 2025 não puderam ser verificados (o site recusou o acesso automatizado): ver **N7**. |

### 3.2 Lacunas de evidência

| ID | Situação | Avaliação |
| --- | --- | --- |
| L1 | Resolvido | O vínculo entre os contratos *multisites* e o 0800 foi rebaixado para hipótese. |
| L2 | Resolvido | SIC Caixa, Ranking BCB e Consumidor.gov.br incluídos como bases substitutas, e a granularidade ficou como pendente. |
| L3 | **Parcial** | A v2 "defende" os 415 milhões de downloads como texto literal do RI 2021, mas o §6 mantém a página e a data de corte como pendentes. O mesmo número é \[Fato\] no §1 e no §5.1 e pendente no §6 (ver **N6**). O PDF do RI 2021 não abriu nesta auditoria, então a defesa não foi confirmada nem refutada. Até haver página citada, rebaixar para "segundo a Caixa (RI 2021, p. X)". |
| L4 | Resolvido | A divergência CGSA × CGSAP foi registrada, com conferência no Regimento Interno antes de enviar a LAI. Tratamento adequado. |
| L5 | Resolvido | A expressão foi confirmada na [Exame, 29/06/2022](https://exame.com/invest/minhas-financas/bancos-adotam-o-whatsapp-para-atrair-clientes-avessos-a-aplicativos/), atribuída a César Caseiro, do Banco do Brasil. Ressalva menor: na reportagem, a explicação sobre a URA ("atendente eletrônico que identifica dígitos", "não é conversacional") parece vir em sequência, possivelmente parafraseada. A v2 coloca tudo entre as mesmas aspas. Separar citação de paráfrase. |

### 3.3 Inferências mal-suportadas

| ID | Situação | Avaliação |
| --- | --- | --- |
| I1 | Resolvido | Tese reescrita como hipótese a testar, com cinco ressalvas. É a melhor correção da v2. |
| I2 | Resolvido | A estimativa de 137–147 milhões de parcelas foi removida e a razão virou só ilustração aritmética. |
| I3 | Resolvido | A estimativa pelo ponto médio foi removida e trocada por pedido LAI. |
| I4 | **Parcial** | Os fluxos foram reancorados no Acórdão 1621/2026, e os exemplos n = 1 foram rebaixados e removidos. Mas os achados "falta de base de conhecimento única" e "trabalhadores passados de um lugar a outro" estão marcados como "apontados pela auditoria da v1 \[…\] pendentes de extração literal". **Uma auditoria não é fonte de fato.** A fonte desses achados é a [notícia oficial do TCU sobre o Acórdão 1621/2026](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais), que a auditoria v1 linkou. Citar a página do TCU e marcar como fato institucional. Ver **N8**. |

### 3.4 Fontes fracas

| ID | Situação | Avaliação |
| --- | --- | --- |
| F1 | **Parcial (com regressão)** | Os seis acórdãos sem vínculo foram rebaixados para pendentes, como pedido. Mas: (i) a v2 atribui colegiados a eles ("3931/2025-1ª Câmara", "4319/2026-2ª Câmara", "2025/2026-Plenário") sem fonte, ver **N5**; (ii) **repete o padrão F1 nos acórdãos novos**, ver **N2**. |
| F2 | **Parcial** | As fontes tangenciais saíram, mas as substitutas incluem blogs (Blog Caju, Benway) e um agregador (Sijur) para os Acórdãos 135/2024 e 1621/2026. Há fontes oficiais: notícias do TCU sobre o [135/2024](https://portal.tcu.gov.br/imprensa/noticias/inconsistencias-no-seguro-desemprego-causaram-prejuizo-a-administracao-publica), o [1114/2025](https://portal.tcu.gov.br/imprensa/noticias/fragilidades-na-transparencia-do-esocial-aumentam-risco-de-pagamentos-indevidos) e o 1621/2026. |
| F3 | Resolvido | Fontes oficiais incluídas. O Sijur ainda aparece na linha do trabalhador formal (tabela do §2), resíduo menor. |
| F4 | Resolvido | LGPD citada pela letra da lei (art. 5º, II, VI e VII). |
| F5 | Resolvido | Blog e CCT de Sergipe removidos; STF/ABT virou nota de contexto. |
| F6 | **Parcial** | Os 14,9% foram reatribuídos à PNAD/IBGE e ao trimestre correto. Os 6,6% de 2024 continuam citados pelo "RG MTE 2024", e não pelo IBGE, o que corrige só metade do achado. |

### 3.5 Atribuições incorretas

| ID | Situação | Avaliação |
| --- | --- | --- |
| A1 | Resolvido | Lei 15.455/2026 apontada como origem; Res. 1.043 como adequação infralegal. |
| A2 | Resolvido | Citações de Alice e Fala.BR corrigidas. |
| A3 | **Parcial** | A v2 escreve "pelo ETP e contrato, opera 7 canais \[…\] inclui a URA/0800 sem tarifa adicional", mas reconhece na mesma célula que a cláusula de URA não aparece no contrato assinado. A atribuição ao "contrato" não está demonstrada. Escrever "segundo o ETP 2026". |
| A4 | Resolvido | Conferido na fonte: a Lei 15.399, de 04/05/2026, converteu a MP 1.323/2025 ([Planalto](https://planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15399.htm)); prorroga o REAP 2021–2025 até 31/12/2026, exigindo só o de 2025 para 2026; exige biometria e CadÚnico ([Agência Câmara](https://www.camara.leg.br/noticias/1268930-nova-lei-endurece-regras-do-seguro-defeso-para-combater-fraudes/)). A Lei 15.265/2025 alterou a Lei 10.779 pelo art. 37 ([LegJur](https://www.legjur.com/legislacao/htm/lei_00107792003)). |

### 3.6 Atores e evidências omitidos

| ID | Situação | Avaliação |
| --- | --- | --- |
| O1 | Resolvido | A numeração dos artigos do Decreto 13.135/2026 foi conferida no [texto do Planalto](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d13135.htm) e está correta: arts. 13/16 (cinco níveis), art. 15, I (20 s/80% e 300 s), arts. 12 §1º/14 §1º (8h–20h), art. 14 §3º (retorno), arts. 18/19, art. 21, art. 23 e art. 25. Duas ressalvas: os detalhes vêm de blogs, embora o link do Planalto esteja no texto (ver **N3**); e a análise de escopo está incompleta (ver ponto aberto **P2**). |
| O2 | **Resolvido, com falha nova** | Os Acórdãos 1621/2026, 135/2024 e 1114/2025 foram incluídos e o TCU foi reposicionado. Mas a v2 cita o "inteiro teor do Acórdão 1621/2026" para a menção à Lei 13.146/2015 e, no §6, diz que o inteiro teor "não \[está\] acessível na extração". Ver **N4**. |
| O3 | **Resolvido, com falha nova** | O Empregador Web entrou como ator. Mas os fatos marcados como \[Fato\] (obrigatoriedade pela Res. 957/2022, certificado ICP-Brasil, "sem data oficial de desativação em 2026") têm como única fonte o Blog Caju. Ver **N3**. |
| O4 | **Resolvido, com falha nova** | MDS/Senarc incluído. Mas a v2 tira do valor do contrato uma conclusão que ele não sustenta. Ver **N10**. |
| O5 | Resolvido | MPA/INSS incluídos com o corte de 31/10 × 1º/11/2025, que confere com a Lei 15.399 (art. 3º: defesos iniciados a partir de 1º/11/2025). Fontes secundárias (O Presente Rural e um escritório de advocacia) no lugar da lei. |
| O6 | Resolvido | Benefícios Sociais CAIXA e Emprega Brasil incluídos. |
| O7 | Resolvido | Fazenda/Tesouro e as Leis 13.460, 14.129 e 13.146 incluídos. |

---

## 4. Falhas novas introduzidas pela v2

| ID | Sev. | Trecho da v2 | Problema e evidência |
| --- | --- | --- | --- |
| N1 | Média | "Processo SEI nº 19965.202436/2025-28 \[…\] assinatura eletrônica em 16/04/2026 às 17h33"; "devolução corrigida pela Taxa SELIC se procedente (item 7.38.2)"; "rito completo de glosas" do IMR (Intro, §1 item 4, §5.1, Anexo A–E1) | No trecho conferido do [Termo de Contrato nº 07/2026](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf): (a) o número de processo citado não foi localizado; a única referência SEI na seção é "SEI 8112542", ligada à dotação orçamentária; (b) o horário "17h33" não foi localizado; as assinaturas visíveis são de 10/04 (20h09 e 20h25) e 13/04 (07h27); (c) no item 7.38 não há "devolução": se a contestação da contratada for aceita, o MTE **paga** à Caixa o valor glosado, corrigido pela SELIC; (d) os itens 7.35–7.39 descrevem um rito genérico de glosa e contestação de "valores" e **não citam o IMR**. A ligação com o Anexo V é inferência. A v2 erra o sentido do fluxo financeiro e apresenta como fato o que é inferência. |
| N2 | Média | O Acórdão 1621/2026 é citado por URL de busca do TCU com o termo "Estudos Técnicos Preliminares"; a "Ata TCU >300 mil" por busca com "pacote anticrime"; o Acórdão 135/2024 pelo Sijur (tabela §2, Controle e Dataprev; §5.1) | É o mesmo defeito que a v1 recebeu como F1 (alta): URL de resultado de busca com termos alheios ao tema, usada para sustentar \[Fato\]. Aqui o conteúdo provavelmente está certo, porque as notícias oficiais confirmam os acórdãos, mas a citação não comprova isso. Trocar pelas notícias oficiais do TCU ou pelo inteiro teor. |
| N3 | Média | Empregador Web e TCU 1621 por Blog Caju/Benway; artigos do Decreto 13.135 por Tolky/BCR CX/Jurídico Ágil; Seguro Defeso por O Presente Rural/Orlandi Sanches; Alô Trabalho por "Galera Vermelha" | As fontes primárias existem e, nos pontos conferidos, confirmam os fatos (Planalto para o decreto e a Lei 15.399, TCU para os acórdãos). O problema não é o conteúdo, e sim a cadeia de evidência: fatos centrais do mapa marcados como \[Fato\] e apoiados em blogs de fornecedores de software e em boletim partidário. Para um trabalho de mestrado, isso é vulnerável. |
| N4 | Média | Linha "Trabalhador vulnerável": Lei 13.146/2015 "mencionada no inteiro teor do Acórdão 1621/2026"; §6, item 7: sub-achados "não acessíveis na extração" | Contradição interna. Ou o inteiro teor foi lido e os sub-achados podem ser extraídos, ou não foi lido e a menção à Lei 13.146 também é pendente. |
| N5 | Baixa | §6, item 7: "Acórdãos TCU 1462/2020, 3931/2025-1ª Câmara, 4674/2025, 2025/2026-Plenário, 4319/2026-2ª Câmara" | Colegiados atribuídos sem fonte a acórdãos que a própria v2 declara não verificados. Isso dá aparência de precisão a itens rebaixados. Retirar os colegiados ou citar a fonte de cada um. |
| N6 | Baixa | Caixa Tem com mais de 112 milhões de contas e 415 milhões de downloads: \[Fato\] no §1 e no §5.1, "pendente" no §6 e no Anexo A (E5/L3) | O mesmo dado aparece com dois estatutos epistemológicos. O relatório precisa escolher um. |
| N7 | Baixa | "Caixa pagou R$ 428,7 bilhões em benefícios sociais em 2025"; "assistente virtual com inteligência artificial generativa para" (RS Caixa 2025); "Súmula 389 \[…\] afetada ao rito de repetitivos em 25/08/2025"; Seguro Defeso "até 5 parcelas" e prazo de pedido "30 dias antes a 90 dias depois desde outubro/2026" | São afirmações novas que esta auditoria não conseguiu verificar (o site da Caixa recusou o acesso automatizado; as demais não foram buscadas). Não estão erradas, mas não verificadas. Como entraram depois da auditoria v1, devem ter página e documento exatos antes da versão final. |
| N8 | Média | "foram apontados pela auditoria da v1 e ficam marcados como pendentes de extração literal" (§3 fluxo 1, §4, linha SINE da tabela §2, Anexo A–I4) | A auditoria é usada como fonte e, ao mesmo tempo, um fato institucional disponível vira pendência. A fonte é a notícia oficial do TCU, que deve ser citada diretamente. |
| N9 | Média | Todo o documento usa `[cite: N]` com números de 1 a 474 | Não há lista de referências numerada, só links soltos em algumas células. Um leitor, ou um examinador, não tem como resolver "[cite: 422]" ou "[cite: 473]". A v1 tinha lista numerada; a v2 perdeu a rastreabilidade. Restaurar a lista de referências. |
| N10 | Média | "beneficiários de programas quase oito vezes maiores em valor contratual" (§7, P5); "contrato quase 8× maior" usado para posicionar o MDS (tabela §2) | A conta (R$ 2,994 bi ÷ R$ 383,3 mi ≈ 7,8) está certa, mas a inferência não. (i) O valor do contrato é a remuneração do serviço, não o tamanho do programa nem a carga de chamadas. (ii) Os prazos diferem: 3 anos contra 5. Anualizado, a razão é de cerca de 13× (≈ R$ 998 mi/ano contra R$ 76,7 mi/ano). (iii) O contrato do MDS cobre também a operação do CadÚnico. A externalidade de fila deve ser medida em chamadas por programa (dado a pedir via LAI), não inferida pela razão entre contratos. |

---

## 5. Pontos que seguem abertos

| ID | Ponto | Por que importa | Como fechar |
| --- | --- | --- | --- |
| P1 | Teor do Anexo V (IMR) do Contrato nº 07/2026 e se a URA é medida | Decide se a hipótese de contenção (I1) tem trava contratual | LAI ao MTE (20+10 dias), como a v2 já propõe |
| P2 | Escopo do Decreto 13.135/2026 sobre o 0800 726 0207 | A v2 reduz a questão a "CDC × Lei 13.460". O texto do decreto é mais estreito: o art. 1º, parágrafo único, abrange (I) fornecedores "regulados pelo Poder Executivo federal" que atendam a critérios fixados pelo regulador e (II) serviços financeiros prestados por **plataformas digitais** sob supervisão do BCB. O inciso II não cobre uma central telefônica. Pelo inciso I, a incidência depende de critérios do regulador setorial (BCB/CMN). O decreto não menciona serviços públicos nem a Lei 13.460. São três camadas a resolver, não duas | Parecer jurídico ou pergunta direta à Caixa/Senacon; procurar o ato do BCB que fixa os critérios do inciso I |
| P3 | KPIs operacionais da URA (contenção, abandono, TMA, TME, FCR, recontato) | Sem eles, nenhuma métrica do §7 pode ser calibrada | LAI à Caixa, provavelmente com alegação de sigilo; preparar recurso |
| P4 | Texto integral do art. 51 da Res. 957/2022, na redação da Res. 1.031/2025 | Decide se E2 fecha a favor da v2 ou da auditoria v1 | DOU de 19/12/2025, Seção 1 (a v2 indica p. 305) |
| P5 | Divergência entre 7,85 milhões (RG MTE 2025) e 10,63–12,52 milhões (ETP) | Afeta qualquer dimensionamento | Memória de cálculo do ETP via LAI |
| P6 | Inteiro teor do Acórdão 1621/2026 | Achados detalhados, recomendações além da integração ao eSocial e menção à Lei 13.146 | Pesquisa de jurisprudência do TCU (TC 015.553/2025-6) |
| P7 | Identidade dos BPOs e da plataforma de voz do 0800 | Necessária para posicionar fornecedores e sindicatos na matriz | LAI à Caixa, PNCP 5671/2025, LC 061/2026 |
| P8 | Escopo de IA da Caixa (assistente generativo do RS 2025; Seguro-Desemprego no WhatsApp) | Base da pergunta 6 do roteiro de entrevista | Ler o RS 2025 completo; testar o WhatsApp 0800 104 0104 com a intenção "seguro-desemprego" e registrar a sessão |

---

## 6. Prioridades para a v3

1. **Restaurar a lista de referências numerada (N9)** e trocar as URLs de busca do TCU e os blogs pelas páginas oficiais (N2, N3, F2). Isso resolve sozinho a maior parte da regressão de evidência.
2. **Corrigir a descrição do contrato (N1):** retirar "17h33" e o número de processo não localizados, corrigir "devolução" para "pagamento com SELIC à contratada" e marcar a ligação dos itens 7.35–7.39 com o IMR como inferência.
3. **Encerrar as pendências artificiais (E5, I4/N8):** citar o RAD 1T22 e a notícia do TCU sobre o Acórdão 1621/2026.
4. **Fechar E2 com o texto do DOU** (P4), ou atribuir o encaminhamento ao SINE à Lei 7.998, art. 2º-C, §1º.
5. **Refazer a análise de escopo do Decreto 13.135** nas três camadas do P2 e retirar a razão "8×" como medida de carga de fila (N10).
6. Ajustes finais: E6 como "segundo a Caixa"; colegiados sem fonte (N5); estatuto único para os números do Caixa Tem (N6); 6,6% pelo IBGE (F6); "segundo o ETP" no A3.

---

## Fontes consultadas nesta auditoria

- [Termo de Contrato nº 07/2026 MTE–Caixa](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf)
- [Decreto nº 13.135/2026, Planalto](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d13135.htm)
- [Lei nº 15.399/2026, Planalto](https://planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15399.htm) · [Agência Câmara](https://www.camara.leg.br/noticias/1268930-nova-lei-endurece-regras-do-seguro-defeso-para-combater-fraudes/) · [Lei 10.779 compilada, LegJur](https://www.legjur.com/legislacao/htm/lei_00107792003)
- [Portal FAT: resoluções sobre Seguro-Desemprego](https://portalfat.mte.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/) · [Caltrab (art. 51)](https://caltrab.com/calculadoras/parcelas-por-tempo-de-desemprego/)
- [Caixa: Relatório Integrado 2020](https://api.mziq.com/mzfilemanager/v2/d/fb86b0b8-b4e9-407b-a575-ba3668a566a9/7b96722b-17a7-7174-0977-42d06a0508ff?origin=1) · [Caixa: documento "encontrou e bancarizou 38 milhões"](https://api.mziq.com/mzfilemanager/v2/d/459de3da-4ebd-417c-a1e6-80ebf09194fe/3a639e1e-cf7a-9f06-1145-bae06ef8ef10?origin=2) · [Caixa: RAD 1T22](https://api.mziq.com/mzfilemanager/v2/d/fb86b0b8-b4e9-407b-a575-ba3668a566a9/7619f407-6b9e-8255-bf17-dcc82857e0ff?origin=1)
- [TCU: Acórdão 1621/2026 (notícia)](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais) · [Acórdão 135/2024](https://portal.tcu.gov.br/imprensa/noticias/inconsistencias-no-seguro-desemprego-causaram-prejuizo-a-administracao-publica) · [Acórdão 1114/2025](https://portal.tcu.gov.br/imprensa/noticias/fragilidades-na-transparencia-do-esocial-aumentam-risco-de-pagamentos-indevidos)
- [Exame, 29/06/2022: bancos e WhatsApp](https://exame.com/invest/minhas-financas/bancos-adotam-o-whatsapp-para-atrair-clientes-avessos-a-aplicativos/)

**Não verificado nesta rodada:** o PDF do RI Caixa 2021 (falha de acesso); o Relatório de Sustentabilidade Caixa 2025 (o site recusou o acesso automatizado); o texto integral do art. 51 da Res. 957/2022; o inteiro teor do Acórdão 1621/2026; os números entre colchetes `[cite: N]` da v2, por falta de lista de referências.
