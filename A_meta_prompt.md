# Meta-prompt

Sou aluno de mestrado em Ciência de Dados e Inteligência Artificial (IDP) e preciso fazer um mapa de atores de um serviço público brasileiro. [CONTEXTO]

O serviço é o atendimento do Seguro-Desemprego pela URA (central telefônica automatizada) da Caixa Econômica Federal. O trabalhador liga, navega por menus de voz, é atendido por robô ou atendente e recebe status do benefício, agendamento ou encaminhamento ao posto. O benefício é do Ministério do Trabalho e Emprego (MTE); a Caixa faz o pagamento. [CONTEXTO DO SERVIÇO]

Meu objetivo NÃO é a resposta final. Quero reunir um contexto rico para depois discutir e decidir o mapa numa sessão de entrevista com outra IA. [OBJETIVO]

Elabore para mim um PROMPT para um assistente de Deep Research. Esse prompt deve pedir que o pesquisador:

* identifique todos os atores da jornada: cidadão, operadores, supervisores, sistemas (URA, roteador, bots), fornecedores de tecnologia, gestores (MTE, Caixa), processadores de dados (Dataprev, eSocial, CNIS), rede de atendimento (SINE estadual e municipal), empregadores, órgãos de controle (TCU, CGU), normatizadores (CODEFAT, leis, LGPD/ANPD), sistema de justiça (DPU, Justiça Federal), intermediários e vozes críticas (ouvidoria, sindicatos, imprensa); [ESCOPO]
* situe a URA entre os canais concorrentes (app Carteira de Trabalho Digital, gov.br, Caixa Tem, agências, SINE) e mostre como o cidadão é jogado de um canal a outro;
* considere o período de 2020 até hoje; [RECORTE TEMPORAL]
* descreva o papel, os interesses, o poder e as relações de cada ator, classificando-os numa matriz poder × interesse;
* aponte onde a jornada falha (failure demand, recontato, judicialização) e em que ator ou sistema cada falha nasce;
* levante métricas públicas da operação (volume de chamadas, taxa de contenção, abandono, tempo médio de atendimento), dados abertos disponíveis e a tecnologia de voz/IA usada; [ÂNGULO DE DADOS E IA]
* priorize fontes como acórdãos do TCU, relatórios da CGU, resoluções do CODEFAT, Portal da Transparência e Diário Oficial (contratos), Fala.BR, Consumidor.gov.br e Reclame Aqui; [FONTES]
* cite fontes verificáveis com link, separando fato de inferência, e não invente contratos, números ou nomes: se não encontrar algo, diga que não encontrou; [CRITÉRIO DE QUALIDADE]
* entregue em markdown, com uma tabela de atores, e termine com uma lista de lacunas e incertezas e de perguntas em aberto para a sessão de entrevista. [FORMATO]
