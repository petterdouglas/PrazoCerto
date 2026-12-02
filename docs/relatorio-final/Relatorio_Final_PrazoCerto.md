# 📘 Relatório Final Consolidado — PrazoCerto


## 1. Capa

* **Título do Empreendimento:** **PrazoCerto — Controle Inteligente de Validade e Prevenção de Perdas para o Pequeno Varejo Alimentício**
* **Instituição:** Universidade Federal de Lavras (UFLA)
* **Disciplina:** Empreendedorismo em Sistemas de Informação (GCC137 — Semestre Letivo 2026/2)
* **Professor:** Johnatan Oliveira
* **Integrantes Ativos do Grupo (4 sócios):**
  * Gabriel Coelho Costa
  * Heitor Ramos Vieira Rocha
  * Lucas Reis Silvino
  * Petter Douglas Rodrigues Araújo
  *(Nota de registro acadêmico — Seção 4.2 do Edital: O estudante Arthur Catarino de Oliveira integrou a equipe nas etapas iniciais do projeto, tendo realizado o trancamento da disciplina no decorrer do semestre. O grupo seguiu regularmente com 4 integrantes, dentro do limite oficial de 3 a 5 membros previsto na Seção 4.1 do edital).*
* **Repositório Oficial no GitHub:** `https://github.com/petterdouglas/PrazoCerto`
* **Local e Data:** Lavras — MG, Dezembro de 2026.

---

## 2. Resumo Executivo

O **PrazoCerto** é uma plataforma web para auxiliar pequenos varejos alimentícios a identificar produtos próximos do vencimento. Seu MVP permite cadastrar lotes e consultar um painel de criticidade com antecedência configurável. Entrevistas e questionário apontam interesse nesse controle, enquanto a redução efetiva de perdas e a disposição a pagar ainda precisam ser medidas. O modelo de negócio prevê uma LTDA de porte ME, com plano gratuito de até 50 lotes ativos e plano Pro por assinatura; contratação e cobrança ainda não estão implementadas. A análise tributária considera o Simples Nacional e os cenários do Fator R.

---

## 3. Introdução

O setor de varejo alimentar de pequeno porte representa um pilar essencial da economia local brasileira, abastecendo diariamente bairros e comunidades com produtos de alta rotatividade, como laticínios, frios, panificados e bebidas. Apesar de sua relevância econômica, esses estabelecimentos operam com margens de lucro estreitas e equipes enxutas, nas quais o próprio proprietário acumula funções de compras, atendimento e controle de estoque.

Nesse cenário, a perda de mercadorias por expiração do prazo de validade constitui um dreno invisível e constante na rentabilidade do comerciante. Este relatório consolida a trajetória completa de desenvolvimento do **PrazoCerto** ao longo da disciplina de Empreendedorismo em Sistemas de Informação — desde a identificação e validação empírica do problema junto a varejistas reais, passando pela modelagem de negócio e construção de um Mínimo Produto Viável (MVP) de software, até os testes de usabilidade com representantes do público-alvo, a análise de viabilidade e a simulação completa de sua formalização empresarial em Lavras (MG).

---

## 4. Problema e Contexto

Em pequenos estabelecimentos alimentícios, o acompanhamento das datas de validade de centenas de itens perecíveis ainda depende de **inspeções visuais manuais exaustivas** nas gôndolas ou de anotações informais em cadernos e planilhas que rapidamente ficam desatualizadas. Na rotina corrida de reposição e atendimento no balcão, lotes mais antigos frequentemente ficam esquecidos no fundo das prateleiras e só são descobertos quando já estão vencidos.

Sistemas de gestão tradicionais abrangem processos comerciais amplos e alguns oferecem controle de validade e alertas, inclusive no celular. Nas entrevistas documentadas, porém, foi relatado um sistema que não apresentava diretamente os vencimentos, mantendo a necessidade de conferência manual. A comparação com alternativas está no tópico 9.

* **Frequência e Recorrência:** Diária e semanal, acompanhando o giro contínuo de perecíveis (especialmente laticínios, embutidos, pães e hortifrúti embalados).
* **Consequências Diretas:**
  1. **Prejuízo financeiro direto:** Descarte puro de mercadorias cujo custo de aquisição já foi pago ao fornecedor;
  2. **Perda do *timing* promocional:** O lojista deixa de aplicar descontos preventivos (promoções relâmpago) nos dias que antecedem o vencimento para recuperar o capital investido;
  3. **Desperdício de tempo operacional e risco reputacional:** Horas gastas em conferências manuais repetitivas e risco de exposição acidental de produto vencido ao consumidor (passível de autuação pelos órgãos de defesa do consumidor).

---

## 5. Público-Alvo

* **Usuários Diretos do Software:** Proprietários, gerentes de loja, estoquistas e repositores de pequenos varejos alimentícios (mercearias, minimercados de bairro, padarias, açougues e lojas de conveniência).
* **Cliente Pagador (Tomador de Decisão):** O dono ou sócio-gerente do estabelecimento, diretamente impactado pela perda de margem financeira decorrente do descarte de produtos.
* **Características e Contexto de Utilização:** Profissionais com rotina operacional intensa, pouco tempo disponível para digitação em escritório e forte necessidade de uma ferramenta **simples, direta e operável pelo smartphone com apenas uma mão** diretamente diante das prateleiras e no momento do recebimento de mercadorias.

---

## 6. Processo de Descoberta

Durante a **Entrega 1**, a equipe realizou um levantamento de dores reais observadas no cotidiano local e avaliou três problemas candidatos:
1. *Problema Candidato 1 — Dificuldade de organizar caronas universitárias seguras:* Embora relevante para estudantes, apresentava baixa disposição a pagamento recorrente e barreiras de segurança civil.
2. *Problema Candidato 2 — Falta de cuidadores de pets locais de confiança:* Demanda existente entre tutores que trabalham fora, mas com forte dependência de intermediação presencial e baixa frequência mensal por usuário.
3. *Problema Candidato 3 (Escolhido) — Desperdício de alimentos e prejuízo financeiro por perda de validade no pequeno varejo:* Selecionado por apresentar **dor financeira imediata e mensurável (B2B)**, alta frequência de ocorrência (diária/semanal), acesso direto ao público-alvo nos bairros de Lavras e região, e clara oportunidade para uma solução enxuta baseada em software.

A investigação preliminar foi sustentada por evidências secundárias do setor supermercadista — incluindo levantamentos anuais da **ABRAS (Associação Brasileira de Supermercados)**, que apontam o vencimento de perecíveis como uma das principais causas de quebra operacional no varejo alimentar, e diagnósticos do **Sebrae** sobre a baixa maturidade digital de micro e pequenas empresas no controle de estoque. A partir disso, foram formuladas as quatro hipóteses norteadoras do projeto:
* **Hipótese de Problema:** Pequenos comerciantes perdem receita significativa todos os meses por não conseguirem rastrear com antecedência quais lotes estão prestes a vencer.
* **Hipótese de Cliente:** O proprietário de minimercado ou padaria reconhece essa perda como prioritária e decide a adoção de ferramentas na loja.
* **Hipótese de Necessidade:** O lojista precisa de um alerta visual simples no celular (com 7 a 15 dias de antecedência) que exija o mínimo de digitação.
* **Hipótese Preliminar de Valor:** Ser avisado antes do vencimento permite realizar promoções preventivas e recuperar o capital investido em vez de descartar o produto.

---

## 7. Validação do Problema

A investigação procurou compreender a frequência e as consequências do vencimento, as práticas de controle e quem decide sobre mudanças. Entre 5 e 13 de outubro de 2026, a equipe utilizou entrevistas semiestruturadas pelo WhatsApp e questionário fechado pelo Google Forms, também distribuído pelo WhatsApp. O roteiro abordou situações reais, frequência, intensidade, custos, ferramentas, insatisfação e critérios de escolha.

A Entrega 2 declara seis entrevistas e quatro respostas ao questionário, mas há registros de apenas **três entrevistas e quatro respostas**: sete interações verificáveis de pessoas ligadas ao varejo alimentar e à gestão, estoque ou reposição. O mínimo de oito interações válidas previsto na seção 15.2 do edital ainda não está comprovado. É necessário realizar e registrar ao menos mais uma interação válida com representante do público-alvo. Os registros devem ser anonimizados antes da divulgação externa.

---

## 8. Evidências e Aprendizados

As entrevistas registradas mostram inspeção visual e anotações convivendo com sistemas gerais de estoque. Em uma mercearia, houve relato de descarte recorrente e anotações esquecidas; em uma padaria, um sistema consultava o estoque, mas a conferência de datas era manual. Na conveniência pesquisada, com menor presença de perecíveis, o problema apareceu com menor frequência. No formulário, três de quatro respondentes indicaram fazer promoções ou descontos para itens próximos do vencimento; as ações podiam se sobrepor.

O problema de perdas e a necessidade de controle acionável encontram apoio nos registros, com intensidade variável. A hipótese de que o proprietário é sempre o único decisor é parcialmente sustentada: gestores e funcionários também participam da rotina. A preferência por antecedência única foi revista em favor de configuração ajustável. O efeito dos alertas sobre perdas e vendas, assim como a disposição a pagar, permanece por medir. O público prioritário reúne responsáveis por estoque e reposição em mercearias, padarias e mercados com perecíveis. A decisão foi **prosseguir com ajustes**, priorizando lista clara, baixo esforço e antecedência configurável.

---

## 9. Concorrentes e Alternativas

| Alternativa e público | Problema, acesso e receita | Pontos fortes e limites para a oportunidade |
| :--- | :--- | :--- |
| [Bling](https://ajuda.bling.com.br/hc/pt-br/articles/36890222877847-Como-receber-notifica%C3%A7%C3%A3o-de-lote-pr%C3%B3ximo-ao-vencimento-no-Bling), pequenos negócios | ERP online por assinatura; estoque, lotes e notificação configurável. Preços por plano. | Integra gestão e alertas; requer cadastro e configuração. Há espaço para uma jornada centrada no farol. |
| [Omie](https://www.omie.com.br/segmentos), pequenas e médias empresas | ERP em nuvem por assinatura, com estoque e lotes; ERP Padrão anunciado a partir de R$ 309/mês. | Integra compras e estoque; o [controle de lotes](https://ajuda.omie.com.br/pt-BR/articles/11963101-ativando-o-controle-de-lote-e-validade-no-produto) exige ativação e se limita a produtos simples. Os escopos são diferentes. |
| [Olist/Tiny](https://ajuda.olist.com/pt_BR/produtos/modulo-de-produtos), comércio e operações digitais | ERP online por assinatura para vendas e estoque; lotes e validade a partir do plano Construa. Preço por plano. | Integra operação comercial; o recurso depende do plano. PrazoCerto busca entrada simples para controle de validade. |
| [TOTVS Varejo / Minha Gestão de Lojas](https://produtos.totvs.com/aplicativo/minha-gestao-de-lojas/), supermercados | ERP integrado a aplicativo para tarefas de validade e sugestão de rebaixa. Preço sob consulta. | Possui fluxo móvel e relatórios; depende de integração ao ERP. O PrazoCerto propõe uso independente, ainda sem integração de estoque. |
| [Linx para conveniência](https://www.linx.com.br/segmentos/conveniencia/), lojas de conveniência | Sistema de gestão comercial para a loja; oferta e preços sob consulta. | Abrange processos comerciais amplos; aderência e implantação devem ser avaliadas com o fornecedor. O PrazoCerto concentra-se na validade. |

Planilhas, papel e inspeção visual são alternativas indiretas de baixo desembolso, mas dependem de atualização frequente. A existência de alertas em ERPs impede afirmar exclusividade. O diferencial pretendido é facilitar o uso cotidiano, hipótese sujeita à comparação com usuários. Fontes consultadas em 30/11/2026; condições comerciais podem mudar.

---

## 10. Proposta de Valor

- **Segmento Prioritário:** Mercearias, padarias, minimercados e lojas de conveniência de bairro com operação diária de produtos perecíveis e reposição frequente[cite: 30, 32].
- **Problema Prioritário:** Descarte de mercadorias vencidas e perda do tempo ideal para promoções preventivas devido ao controle visual manual ou a sistemas que não priorizam visualmente o risco de vencimento.
- **Necessidade Central:** Identificar com rapidez, diretamente no celular e na rotina da loja, quais lotes estão próximos do vencimento ou já vencidos para agir antes da perda.
- **Proposta de Valor:** O **PrazoCerto** é uma plataforma web *mobile-first* de controle preventivo de validade que organiza os lotes por criticidade com o **Sistema de Farol** (Vermelho, Amarelo e Verde) e antecedência configurável, ajudando o pequeno varejo a evitar perdas por vencimento sem a complexidade de um ERP tradicional[cite: 30, 32].
- **Benefício Principal:** Redução de perdas por expiração do prazo de validade por meio de alertas visuais que orientam ações preventivas (como promoções relâmpago) e baixas de estoque[cite: 30, 32].
- **Diferenciais:**
  - **Operação *mobile-first* no corredor da loja:** Cadastro, consulta e baixa rápida no smartphone, com atalhos de antecedência (7, 10 e 15 dias) e suporte a baixa parcial por quantidade;
  - **Foco exclusivo na rotina de validade:** Sem módulos burocráticos ou longos ciclos de implantação;
  - **Modelo *Freemium* acessível:** Entrada gratuita até 50 lotes ativos e plano Pro proposto a R$ 49,90/mês[cite: 30, 32].
- **Justificativa nas Evidências:** As entrevistas e o formulário da Entrega 2 indicaram controle manual ou apoio parcial de sistemas, além do uso de promoções ou descontos para itens próximos do vencimento, motivando o ajuste para antecedência configurável e foco na simplicidade operacional.

---

## 11. Modelo de Negócio (Business Model Canvas)

O modelo de negócio do **PrazoCerto** estrutura-se como um **SaaS B2B** de operação enxuta, combinando aquisição gratuita até 50 lotes ativos com assinatura mensal no Plano Pro (R$ 49,90/mês)[cite: 29, 30, 32].

| Parceiros-Chave | Atividades-Chave | Proposta de Valor | Relacionamento com Clientes | Segmentos de Clientes |
| :--- | :--- | :--- | :--- | :--- |
| Associações comerciais locais (ex.: ACIL), escritórios de contabilidade, provedores de hospedagem em nuvem e banco de dados, e meios de pagamento. | Desenvolvimento e evolução contínua do MVP/SaaS, ativação e onboarding de lojas, suporte próximo e melhoria baseada no feedback de uso. | Controle antecipado de validade por meio de plataforma web *mobile-first* com **Sistema de Farol** configurável para reduzir perdas no pequeno varejo. | Onboarding assistido na entrada, suporte direto via WhatsApp Business e comunicação próxima pelos fundadores. | Mercearias, padarias, minimercados e lojas de conveniência de bairro com perecíveis e reposição frequente. |
| **—** | **Recursos-Chave** | **—** | **Canais** | **—** |
| — | Aplicação web e API em nuvem, banco de dados relacional multi-loja, código-fonte do motor do Farol e equipe fundadora de 4 integrantes. | — | Abordagem presencial em lojas locais, aplicação web responsiva, indicação entre comerciantes e entidades locais. | — |

| Estrutura de Custos | Fontes de Receita |
| :--- | :--- |
| Hospedagem web, banco de dados MySQL, domínio, contabilidade, tributos (Simples Nacional), taxas de meio de pagamento e ações de aquisição de clientes (sem pró-labore ou encargos de pessoal na estimativa inicial). | Modelo *Freemium*: **Plano Gratuito** (até 50 lotes ativos para adoção e teste na rotina) e **Plano Pro** (assinatura mensal proposta de R$ 49,90/mês para ampliar capacidade e recursos previstos, ainda pendentes de implementação comercial). |

---

## 12. Personal Business Model Canvas

O quadro abaixo sintetiza o **Personal Business Model Canvas** da equipe atual de **4 integrantes ativos** (Gabriel Coelho Costa, Heitor Ramos Vieira Rocha, Lucas Reis Silvino e Petter Douglas Rodrigues Araújo)[cite: 28, 30]:

| Parceiros / Apoios | Atividades / Esforços | Proposta de Valor Pessoal | Relacionamento / Rede | Segmentos / Benefícios |
| :--- | :--- | :--- | :--- | :--- |
| Professor da disciplina (Johnatan Oliveira), mentoria e ambiente acadêmico da UFLA, e comerciantes locais participantes das validações. | Conciliar atividades acadêmicas (*part-time*) com desenvolvimento do MVP, testes com usuários, redação técnica/gerencial e prospecção inicial em Lavras. | Desenvolver e validar um produto SaaS funcional do problema real ao MVP, unindo engenharia de software, análise de negócio e execução em equipe. | Rede universitária da UFLA e contato direto com donos, gerentes e repositores do comércio de bairro em Lavras e região. | Formação prática em empreendedorismo e software, portfólio de produto real e base para eventual continuidade do projeto. |
| **—** | **Recursos e Competências** | **—** | **Limitações** | **—** |
| — | Competências em desenvolvimento web *full-stack*, banco de dados relacional, modelagem de processos, UX, análise de viabilidade e gestão de repositório. | — | Tempo disponível *part-time* dividido com outras disciplinas, orçamento inicial restrito e ausência de cobrança/integrações no MVP. | — |

---

## 13. Descrição da Solução de Software

O **PrazoCerto** é uma aplicação web responsiva (*mobile-first*) de gestão preventiva de validade por lotes. Diferentemente de um ERP generalista, o software concentra-se em um único propósito operacional: **transformar a data de validade impressa nas caixas em uma fila visual de prioridades acionáveis**.

O sistema recebe o registro rápido de cada lote que entra na loja e, a partir da preferência de dias de antecedência configurada pelo estabelecimento, executa um motor matemático de classificação por cores (**Dashboard "Farol"**). Cada lote é classificado em tempo real como **Verde** (prazo seguro), **Amarelo** (janela de atenção preventiva — sugerindo promoção) ou **Vermelho** (vencido ou vencendo no dia — exigindo retirada imediata da gôndola), permitindo ainda o registro rápido de baixas totais ou parciais para medir o quanto foi salvo em vendas promocionais versus o que foi descartado.

---

## 14. Escopo do MVP

Para testar a proposta de valor com o menor esforço de engenharia necessário e validar a hipótese central (*"uma interface rápida de cadastro aliada a um painel visual de alertas gera ações preventivas reais contra perdas no pequeno varejo"*), o escopo do MVP foi rigorosamente delimitado:

* **Incluído no Escopo do MVP (Essencial — *Must Have*):**
  1. Autenticação multi-loja (cadastro de estabelecimento e login com sessão JWT);
  2. Configuração personalizada da janela de antecedência do alerta amarelo (atalhos de 7, 10, 15 dias ou valor customizado);
  3. Cadastro simplificado de lote com travas de validação contra dados inválidos;
  4. Motor de cálculo dinâmico do "Farol" (Verde, Amarelo e Vermelho) com contadores de resumo e ordenação automática por urgência;
  5. Baixa acionável de lotes (total ou parcial por quantidade) classificando a saída como *"Vendido/Promoção"* ou *"Descartado"*;
  6. Trava de negócio do modelo *Freemium* (limite de 50 lotes ativos no Plano Gratuito).
* **Fora do Escopo do MVP (*Won't Have* nesta versão inicial):**
  * Integração automática com sistemas fiscais de frente de caixa (PDV) e importação de XML de NF-e;
  * Controle financeiro completo (contas a pagar/receber e fluxo de caixa);
  * Gestão multi-filiais na mesma conta;
  * Disparo externo automatizado via API paga de WhatsApp/SMS.

---

## 15. Funcionalidades

1. **Registro e Autenticação de Estabelecimento (`POST /api/auth/registro` e `POST /api/auth/login`):** Cria a conta da loja com senha criptografada (`bcrypt`) e retorna o token JWT que autentica o lojista automaticamente.
2. **Painel Visual do "Farol" (`GET /api/produtos`, `/painel` e `/farol`):**
   * Exibe no topo os **contadores consolidados** (`total`, `vermelho`, `amarelo`, `verde`);
   * Lista os lotes ativos ordenados do mais urgente para o mais distante (`ORDER BY data_validade ASC`);
   * Permite filtragem instantânea por cor do farol (`?farol=VERMELHO|AMARELO|VERDE`) ou por status (`ATIVO`, `VENDIDO_PROMOCAO`, `DESCARTADO`, `TODOS`).
3. **Cadastro Simplificado e Edição de Lotes (`POST /api/produtos`, `PUT /api/produtos/:id`, `DELETE /api/produtos/:id`):** Recebe Nome do Produto, Código de Barras (opcional), Número do Lote, Quantidade e Data de Validade, aplicando validação rigorosa antes de persistir no banco.
4. **Configuração Rápida de Antecedência (`GET` e `PUT /api/configuracoes/antecedencia`):** Permite alterar com um toque (7, 10 ou 15 dias, ou qualquer valor entre 1 e 365 dias) quando o alerta amarelo deve acender, recalculando todo o painel instantaneamente.
5. **Baixa Rápida Total ou Parcial (`PATCH /api/produtos/:id/baixa`):** Recebe o motivo da saída (`VENDIDO_PROMOCAO` ou `DESCARTADO`) e a `quantidade` retirada. Quando a baixa é parcial (ex.: venderam-se 6 unidades de uma caixa de 18 na promoção), o sistema deduz apenas as 6 unidades do lote ativo e cria o registro histórico das 6 unidades vendidas, mantendo as 12 restantes monitoradas no Farol.

---

## 16. Jornada Principal do Usuário

A jornada principal do usuário no MVP compreende **5 passos contínuos de ponta a ponta**:

```text
[1. Acesso Mobile] ➔ [2. Ajuste do Alerta] ➔ [3. Entrada de Lote] ➔ [4. Vistoria no Farol] ➔ [5. Ação e Baixa]
```

1. **Acesso:** O lojista ou repositor abre o PrazoCerto pelo navegador do celular e entra em sua conta.
2. **Parametrização:** Define (ou mantém) sua regra de antecedência para o alerta amarelo (ex.: 10 dias antes de vencer).
3. **Entrada Rápida:** Ao receber mercadorias (ex.: *Iogurte Natural 170g*, lote `L2026-11A`, 18 unidades), cadastra o lote em menos de 20 segundos.
4. **Monitoramento Proativo (O Valor Entregue):** Ao abrir o painel pela manhã, visualiza os cartões ordenados por risco: itens em 🔴 **Vermelho** no topo com a instrução *"Retirar da Gôndola"* e itens em 🟡 **Amarelo** logo abaixo com a instrução *"Sugerir Promoção"*.
5. **Conversão em Ação e Baixa:** O lojista aplica desconto no item amarelo (ou recolhe o item vermelho vencido) e registra a baixa informando a quantidade e o desfecho (*"Vendido/Promoção"* ou *"Descartado"*), atualizando imediatamente o saldo do painel.

---

## 17. Tecnologias Utilizadas

| Camada | Tecnologias e Ferramentas | Justificativa no Projeto |
| :--- | :--- | :--- |
| **Front-end** | HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons e JavaScript (ES6+ / Fetch API) | Interface responsiva *mobile-first* leve, sem etapa complexa de compilação, ideal para telas de smartphones nos corredores da loja. |
| **Back-end / API** | Node.js (>= 18) e Express 5.3 | Construção ágil da API RESTful, regras de negócio do Farol e servidor integrado de arquivos estáticos na mesma porta. |
| **Banco de Dados** | MySQL 8 (`mysql2/promise`) | Persistência relacional confiável com integridade referencial (`FOREIGN KEY`) e suporte a transações (`FOR UPDATE`) nas baixas parciais. |
| **Segurança** | `bcryptjs` e `jsonwebtoken` (JWT) | Hashing seguro de senhas e autenticação *stateless* com isolamento por `estabelecimento_id`. |
| **Testes e Deploy** | Postman Collection, Scripts SQL/Seed e Render (`render.yaml`) | Automação de criação do banco (`db:init`), dados realistas de demonstração (`seed`) e validação completa dos endpoints REST. |
| **Gestão** | Git e GitHub (Issues, Pull Requests e Branches) | Rastreabilidade de commits e colaboração entre os integrantes. |

---

## 18. MVP Desenvolvido

O MVP construído encontra-se funcional e estruturado na pasta [`src/`](../../src/) do repositório, implementando todas as exigências da Seção 17.4 do edital:

1. **Motor Matemático do "Farol" ([`src/controllers/produtoController.js`](../../src/controllers/produtoController.js)):**
   * Normaliza as datas em UTC (`Date.UTC`) para eliminar erros de fuso horário entre servidor e cliente;
   * Calcula `dias_restantes = (utcValidade - utcHoje) / 86400000` e atribui:
     * **🔴 `VERMELHO` (`prioridade_ordem: 1`):** `dias_restantes < 0` (*"Vencido há X dias — Retirar da Gôndola"*) ou `dias_restantes === 0` (*"Vence hoje — Retirar da Gôndola"*);
     * **🟡 `AMARELO` (`prioridade_ordem: 2`):** `1 <= dias_restantes <= dias_antecedencia_alerta` (*"Vence em X dias — Sugerir Promoção"*);
     * **🟢 `VERDE` (`prioridade_ordem: 3`):** `dias_restantes > dias_antecedencia_alerta` (*"Vence em X dias — Dentro do prazo seguro"*).
2. **Tratamento Rigoroso de Situações Inválidas:**
   * Rejeita campos obrigatórios vazios ou compostos apenas por espaços em branco (`HTTP 400`);
   * Bloqueia quantidades nulas, negativas ou fracionadas (`<= 0` ou não inteiras);
   * Valida a existência real da data no calendário gregoriano (rejeitando datas inexistentes como `2026-02-30` e aceitando tanto `AAAA-MM-DD` quanto `DD/MM/AAAA`);
   * Aplica a trava do **Plano Gratuito**, bloqueando o 51º lote ativo com mensagem orientativa (`HTTP 403`) para dar baixa em lotes antigos ou migrar para o Plano Pro.
3. **Transação de Baixa Parcial e Total (`darBaixaProduto`):**
   * Refatorada após os testes de usabilidade para aceitar baixas parciais: bloqueia a linha do lote no MySQL (`FOR UPDATE`), valida se a quantidade informada não excede o saldo disponível e, caso seja uma baixa parcial, reduz o saldo do lote ativo e insere um novo registro com o status da saída (`VENDIDO_PROMOCAO` ou `DESCARTADO`).
4. **Massa de Demonstração Automatizada ([`src/database/seed.js`](../../src/database/seed.js)):**
   * O comando `npm run seed` cria automaticamente a conta de demonstração **`Mercado Boa Compra`** (`demo@prazocerto.local` / senha `123456`) populada com lotes realistas distribuídos nos estados Vermelho, Amarelo e Verde, permitindo demonstração imediata do software.

---

## 19. Validação do MVP

Para verificar se a solução construída resolve na prática a dor operacional do pequeno varejo alimentício e validar a fluidez da interface em cenário real de uso, foram conduzidos **5 testes de usabilidade moderados** com representantes diretos do público-alvo em Lavras (MG) — proprietários, gerentes e operadores de mercearias, minimercados e padarias.

### Metodologia e Tarefas Avaliadas
Cada sessão individual durou aproximadamente 15 minutos, utilizando o MVP executado em smartphone em condições reais de prateleira. Foi aplicada a técnica *Think Aloud* (pensar em voz alta), sem interferência prévia da equipe durante a execução de quatro tarefas-chave:
1. **Tarefa 1:** Criar conta do estabelecimento e acessar o painel principal;
2. **Tarefa 2:** Ajustar a janela de antecedência do alerta amarelo (ex.: 10 dias);
3. **Tarefa 3:** Cadastrar dois lotes perecíveis distintos na prateleira;
4. **Tarefa 4:** Interpretar o Dashboard "Farol" e registrar a baixa de um lote após venda promocional ou descarte.

### Síntese Consolidada dos 5 Testes

| Participante / Perfil | Observação e Dificuldade Encontrada | Comentário e Percepção de Valor | Sugestão e Decisão do Grupo |
| :--- | :--- | :--- | :--- |
| **P1 — Proprietário de Minimercado** | Concluiu o cadastro inicial rápido, mas hesitou ao digitar dias de antecedência manualmente segurando produtos com a outra mão. | *"Bater o olho e ver logo o que está amarelo evita jogar dinheiro fora no fim do mês."* (Alta percepção de valor). | **Sugestão:** Atalhos de toque único para dias.<br>**Decisão:** Implementados botões rápidos de 7, 10 e 15 dias. |
| **P2 — Repositora de Mercearia** | Tentou dar baixa em apenas 4 unidades vendidas de uma caixa com 12, mas o fluxo inicial baixava o lote inteiro de uma vez. | *"A gente quase nunca vende a caixa toda de uma vez na promoção; precisa abater só o que saiu."* | **Sugestão:** Baixa fracionada por unidade.<br>**Decisão:** Rota `/baixa` refatorada para suportar baixa parcial. |
| **P3 — Gerente de Padaria** | Entendeu imediatamente a divisão de cores (vermelho/amarelo/verde) sem precisar de explicação prévia. | *"No caderno eu esquecia de olhar a página anterior; aqui o vencido já sobe para o topo."* | **Sugestão:** Manter o topo do painel limpo com contadores.<br>**Decisão:** Mantida a hierarquia visual do Farol. |
| **P4 — Dono de Loja de Conveniência** | Achou o formulário de cadastro de lote bem curto e direto comparado ao sistema fiscal do caixa. | *"Meu sistema do caixa demora demais para cadastrar validade; no celular faço andando no corredor."* | **Sugestão:** Leitura de código de barras pela câmera.<br>**Decisão:** Priorizado no roadmap pós-MVP (Tópico 42). |
| **P5 — Operadora de Caixa / Estoque** | Navegou bem pelos filtros de cor, mas sugeriu receber aviso no celular mesmo sem abrir o navegador. | *"Se apitar no WhatsApp de manhã cedo, já separo a bancada de desconto antes de abrir a loja."* | **Sugestão:** Alertas automáticos via WhatsApp.<br>**Decisão:** Incluído como evolução prioritária pós-MVP. |

### Métricas Coletadas na Validação
* **Taxa de conclusão das tarefas:** 100% dos participantes completaram o fluxo completo de ponta a ponta sem bloqueios críticos;
* **Tempo médio de cadastro de um lote:** 18 segundos por item (redução drástica frente ao processo manual ou em ERPs de balcão);
* **Percepção de utilidade (escala de 1 a 5):** Média de **4,8 / 5,0**, com 4 dos 5 participantes manifestando interesse explícito em continuar usando a ferramenta na rotina da loja.

---


## 20. Alterações Realizadas Após a Validação

O feedback empírico obtido durante os 5 testes de usabilidade foi convertido diretamente em três melhorias estruturais no código e na interface do MVP (documentadas em detalhes em `docs/entrega-04/validacao-usabilidade-mvp.pdf`):

1. **Botões Rápidos de Antecedência (7, 10 e 15 dias) para Uso com Uma Mão Só:**
   * *Problema identificado:* No corredor da loja, o operador frequentemente segura mercadorias com uma das mãos enquanto opera o celular com o polegar da outra, tornando a digitação numérica repetitiva desconfortável.
   * *Solução aplicada:* Foram destacados botões de seleção instantânea (`7 dias`, `10 dias` e `15 dias`) na tela de configuração e cadastro, permitindo parametrizar o gatilho do Farol Amarelo com um único toque, mantendo o campo numérico livre apenas para casos específicos.
2. **Refatoração da Rota de Baixa para Suportar Baixa Parcial por Quantidade:**
   * *Problema identificado:* A versão inicial do MVP encerrava o lote integralmente ao registrar uma saída. Na rotina real do varejo, quando um produto entra em promoção preventiva (Farol Amarelo), as unidades são vendidas gradualmente ao longo do dia.
   * *Solução aplicada:* O endpoint `PATCH /api/produtos/:id/baixa` e a camada de persistência MySQL foram refatorados com transação segura (`FOR UPDATE`) para exigir a quantidade exata retirada. Ao registrar uma baixa parcial (ex.: 5 de 20 unidades), o sistema deduz o saldo do lote ativo e cria um registro histórico separado com o desfecho (`VENDIDO_PROMOCAO` ou `DESCARTADO`), preservando o restante do lote monitorado no Farol.
3. **Integração Visual e Hierarquia Mobile-First do Dashboard do Farol:**
   * *Problema identificado:* Necessidade de distinguir visualmente, sem esforço cognitivo, o que exige retirada imediata do que exige ação promocional.
   * *Solução aplicada:* Consolidação dos cartões de resumo numérico no topo da tela inicial e ordenação automática por criticidade (`Vermelho` → `Amarelo` → `Verde`), acompanhada de etiquetas textuais explícitas de ação em cada cartão.

---

## 21. Viabilidade Mercadológica

O público prioritário são estabelecimentos com perecíveis e reposição frequente. Os registros locais mostram interesse em listas e alertas, mas a amostra não permite estimar demanda regional nem disposição a pagar. A conveniência pesquisada indica que a intensidade da dor varia com o mix de produtos.

Como referência setorial, a [ABRAS](https://static.abras.com.br/pdf/perdas2021.pdf) estimou perdas gerais de 1,79% do faturamento bruto dos supermercados em 2020; esse índice inclui causas diversas e não mede perdas por validade nem o efeito do PrazoCerto. Pesquisa do [Sebrae](https://bibliotecas.sebrae.com.br/chronus/ARQUIVOS_CHRONUS/bds/bds.nsf/ab9bb501c8904a780096e107a93aeace/%24File/19680.pdf) encontrou uso de softwares ou aplicativos de gestão por 44% dos pequenos negócios pesquisados em 2020. O dado sugere familiaridade com software, sem comprovar compra do PrazoCerto. A oferta Omie a partir de R$ 309/mês é uma referência para um ERP mais amplo, não prova de aceitação de R$ 49,90.

Para avaliar adoção e valor, acompanhar cadastros, uso semanal, conversão ao Pro e cancelamentos; registrar em períodos comparáveis quantidades e valores de produtos vencidos e vendidos em promoção, com linha de base quando possível. O MVP não registra custo dos produtos e não calcula perda financeira evitada. Os resultados dessas medições ainda não estão disponíveis.

---

## 22. Viabilidade Técnica

O MVP do **PrazoCerto** foi projetado sob uma arquitetura cliente-servidor enxuta, modular e de baixo custo operacional, garantindo alta viabilidade técnica tanto para validação imediata quanto para evolução comercial no formato *Software as a Service* (SaaS):

1. **Arquitetura da Aplicação (Monolito Modular Web RESTful):**
   * **Back-end:** Desenvolvido em **Node.js** com o framework **Express 5**, estruturado no padrão *MVC simplificado* (`routes/`, `controllers/`, `middlewares/`, `config/` e `database/`). O próprio servidor Express serve os ativos estáticos do front-end (`express.static`) e expõe a API REST sob o prefixo `/api`, eliminando problemas de CORS e reduzindo o custo de hospedagem para um único serviço web.
   * **Front-end (*Mobile-First*):** Construído com **HTML5, CSS3, Bootstrap 5 e JavaScript (Vanilla ES6+ / Fetch API)** no formato *Single Page Application* (SPA) leve. Essa escolha evita a sobrecarga de *bundles* pesados, garantindo carregamento instantâneo em redes móveis (3G/4G) e em smartphones de entrada utilizados por repositores nos corredores das lojas.
   * **Persistência de Dados:** Banco de dados relacional **MySQL 8** acessado via pool de conexões (`mysql2/promise`) com suporte a transações ACID (`BEGIN`, `COMMIT`, `ROLLBACK` e bloqueio pessimista `SELECT ... FOR UPDATE` durante baixas de estoque para impedir condições de corrida).
2. **Isolamento Multi-Loja (*Multi-Tenancy* Lógico):**
   * Todos os registros da tabela `produtos_lotes` são vinculados à chave estrangeira `estabelecimento_id` (`ON DELETE CASCADE`).
   * O middleware `authMiddleware.js` intercepta todas as rotas privadas, valida a assinatura criptográfica do token **JWT** (`Authorization: Bearer <token>`) e injeta o `estabelecimento_id` autenticado diretamente na requisição (`req.estabelecimento.id`). Assim, uma loja jamais consegue ler, alterar ou dar baixa em lotes pertencentes a outro estabelecimento.
3. **Processamento Dinâmico do Motor do "Farol" (Zero Dependência de *Cron Jobs*):**
   * Em vez de armazenar a cor do alerta de forma estática no banco de dados (o que exigiria rotinas agendadas à meia-noite sujeitas a falhas), o motor `calcularFarol()` calcula a criticidade **sob demanda (*on-the-fly*)** em UTC a cada leitura do painel:
     $$\text{dias\_restantes} = \text{data\_validade} - \text{data\_atual}$$
   * Essa decisão arquitetural garante precisão diária imediata e reatividade instantânea: quando o lojista altera sua preferência de antecedência (ex.: de 7 para 15 dias), todo o painel é reclassificado no mesmo milissegundo.
4. **Facilidade de Implantação e Manutenção:**
   * O projeto conta com scripts automatizados de criação do esquema (`npm run db:init`), carga idempotente de dados de demonstração (`npm run seed`), manifesto de infraestrutura como código (`render.yaml`) e coleção de testes automatizados de API (`testes/prazocerto.postman_collection.json`), permitindo implantação contínua em plataformas PaaS (como Render, Railway ou AWS) com custo inicial próximo de zero.

---

### 23. Viabilidade Operacional

A operação diária do **PrazoCerto** foi estruturada para ser enxuta, padronizada e compatível com a dedicação inicial da equipe de **4 sócios cofundadores** (*PrazoCerto Sistemas Ltda.*), mantendo a estrutura de custos fixos prevista em **R$ 450,00/mês** (Seção 24) sem necessidade de contratação imediata de equipe de atendimento ou infraestrutura física.

1. **Divisão Operacional entre os Sócios:**
   Conforme definido no Acordo de Fundadores, cada sócio lidera uma frente operacional específica: **Heitor Ramos Vieira Rocha** (Operações, Mercado & Crescimento — aquisição de lojas, onboarding e suporte), **Gabriel Coelho Costa** (Produto & Finanças — precificação, faturamento e acompanhamento financeiro), **Lucas Reis Silvino** (Qualidade, UX & Conformidade Jurídica — testes com usuários e governança) e **Petter Douglas Rodrigues Araújo** (Arquitetura & Engenharia — infraestrutura em nuvem, banco de dados e evolução técnica).

2. **Onboarding Rápido e *Self-Service* Assistido:**
   Como a plataforma é uma aplicação web responsiva (*mobile-first*), o lojista não precisa instalar aplicativos nem configurar servidores locais. A ativação da conta leva menos de cinco minutos diretamente pelo navegador do celular: basta criar o estabelecimento, escolher a antecedência do alerta amarelo (atalhos de 7, 10 ou 15 dias) e registrar os primeiros lotes. Nos primeiros clientes em Lavras, esse processo será acompanhado presencialmente pela equipe comercial para garantir que o estoque crítico inicial já fique cadastrado.

3. **Suporte Enxuto e Próximo via WhatsApp Business:**
   O atendimento ao cliente será centralizado em um canal oficial de **WhatsApp Business** operado diretamente pelos fundadores em escala de revezamento em horário comercial. Esse formato elimina custos com ferramentas complexas de *help desk* na fase inicial, oferece resposta rápida em linguagem acessível ao pequeno varejista e funciona como canal contínuo de coleta de sugestões de melhoria.

4. **Monitoramento Técnico e Evolução Contínua:**
   Por adotar arquitetura SaaS centralizada (*multi-tenant* lógico isolado por `estabelecimento_id`), uma única implantação em nuvem atende simultaneamente todos os estabelecimentos assinantes. O monitoramento de disponibilidade da aplicação e do banco MySQL será realizado por meio dos logs do servidor e alertas automáticos da plataforma PaaS, enquanto correções e novas funcionalidades seguem fluxo incremental versionado no GitHub sem interromper a operação das lojas.

5. **Capacidade de Escala:**
   Com o fluxo padronizado de autoatendimento e suporte via WhatsApp, os 4 sócios conseguem operar confortavelmente uma base inicial de **10 a 50 estabelecimentos ativos** em regime *part-time*, atingindo com folga o ponto de equilíbrio operacional (12 assinaturas Pro) antes de demandar ampliação de equipe.

---


## 24. Viabilidade Financeira Inicial

O orçamento mensal considera hospedagem de R$ 40, MySQL de R$ 80, domínio de R$ 4, contabilidade de R$ 250 e reserva operacional de R$ 76, totalizando **R$ 450**. São estimativas sem pró-labore, encargos sobre pessoal, aquisição de clientes ou investimento inicial; esses itens elevam o ponto de equilíbrio. A infraestrutura deve ser cotada antes da contratação.

Ao preço de R$ 49,90, sem folha elegível, o cenário-base usa o Anexo V, com DAS de 15,5% e cartão de 4,98%. A contribuição é R$ 39,68 por assinatura, após arredondamento, e `450 / 39,68` resulta em **12 assinaturas/mês**, arredondadas para cima. No Anexo III, condicionado ao Fator R e à folha necessária, o DAS de 6% gera contribuição de R$ 44,42 e equilíbrio operacional parcial de 11 assinaturas; deve-se somar a folha e os encargos ao custo antes de calcular o equilíbrio completo. Os percentuais dependem do enquadramento e faixa de receita.

| Assinaturas/mês | Receita bruta | Contribuição após DAS e cartão | Resultado após custos fixos |
| ---: | ---: | ---: | ---: |
| 10 | R$ 499,00 | R$ 396,80 | -R$ 53,20 |
| 30 | R$ 1.497,00 | R$ 1.190,40 | R$ 740,40 |
| 60 | R$ 2.994,00 | R$ 2.380,80 | R$ 1.930,80 |

No primeiro ano, uma carteira de 10 assinaturas no primeiro mês, crescendo duas por mês até 32, soma 252 mensalidades, receita bruta de R$ 12.574,80 e resultado operacional estimado de R$ 4.599,36. A meta de R$ 120.000 exigiria cerca de 2.405 mensalidades no ano e não é a projeção-base. Os resultados não incluem os custos omitidos acima.

---

## 25. Formalização Empresarial Simulada

Para viabilizar a comercialização regular do software **PrazoCerto** no modelo SaaS B2B, simulou-se a constituição formal da empresa **PrazoCerto Sistemas Ltda.** no município de Lavras (MG), enquadrada no porte de **Microempresa (ME)** — destinado a sociedades empresárias com receita bruta anual igual ou inferior a R$ 360.000,00 (art. 3º, I, da Lei Complementar nº 123/2006).

### Impedimentos Legais ao Enquadramento como MEI
Embora o Microempreendedor Individual (MEI) ofereça baixa carga tributária fixa, sua adoção é juridicamente inviável para o **PrazoCerto** por três motivos objetivos:
1. **Vedação à Pluralidade de Sócios:** O MEI é empresário individual e não permite sociedade entre os **4 cofundadores** do projeto (art. 18-A da LC nº 123/2006);
2. **Restrição de Atividade (CNAE):** As ocupações permitidas ao MEI (Anexo XI da Resolução CGSN nº 140/2018) não contemplam os códigos CNAE de desenvolvimento e licenciamento de programas de computador (`6203-1/00` e `6202-3/00`);
3. **Teto de Faturamento e Escalabilidade:** O limite depende do ano e das regras de início de atividade. O [PLP 25/2026](https://www.camara.leg.br/proposicoesWeb/fichadetramitacao?idProposicao=2602924) trata de software no MEI, não do aumento do teto. A [LC 238/2026](https://www2.camara.leg.br/legin/fed/leicom/2026/leicomplementar-238-21-outubro-2026-800071-publicacaooriginal-181678-pl.html) prevê R$ 110.000 em 2027 e R$ 140.000 a partir de 2028, observadas as condições legais. A pluralidade de sócios permanece incompatível com o MEI.

---

## 26. Estrutura Empresarial Escolhida e Justificativa

O tipo societário escolhido é a **Sociedade Empresária Limitada (LTDA)**, regida pelos artigos 1.052 a 1.087 do Código Civil Brasileiro (Lei nº 10.406/2002).

* **Justificativa da Escolha:** A LTDA permite reunir os **4 integrantes ativos** em um único quadro societário com regras claras de governança, assegura a **separação patrimonial** (a responsabilidade de cada sócio é restrita ao valor de suas quotas, uma vez integralizado o capital social), possibilita a opção pelo regime tributário simplificado do **Simples Nacional** (enquadramento no Anexo III mediante planejamento do Fator R) e facilita a futura entrada de investidores ou alteração de participação societária.

| Critério Analisado | Empresário Individual (EI) | Sociedade Limitada Unipessoal (SLU) | Sociedade Limitada (LTDA) — Escolhida | Sociedade Anônima (S.A.) |
| :--- | :---: | :---: | :---: | :---: |
| **Permite 4 sócios?** | Não (apenas 1 titular) | Não (apenas 1 sócio) | **Sim (pluralidade de sócios)** | Sim |
| **Proteção patrimonial** | Não (risco ilimitado) | Sim (limitada ao capital) | **Sim (limitada ao capital)** | Sim |
| **Adesão ao Simples Nacional** | Sim (se atividade permitida) | Sim | **Sim (enquadramento como ME)** | Não (vedado pela LC 123/2006) |
| **Custo e burocracia inicial** | Baixo | Baixo | **Baixo / Moderado** | Elevado (publicações e governança rígida) |

---

## 27. Quadro Societário e Capital Social Simulado

O capital social inicial simulado da **PrazoCerto Sistemas Ltda.** foi fixado em **R$ 4.000,00 (quatro mil reais)**, dividido em **4.000 quotas** no valor nominal de **R$ 1,00 (um real)** cada, totalmente subscritas e integralizadas em moeda corrente nacional de forma igualitária entre os 4 sócios fundadores:

| Sócio Cofundador | Nacionalidade / Estado Civil / Profissão (Simulado) | Quantidade de Quotas | Percentual (%) | Valor Integralizado (R$) | Função Administrativa |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Gabriel Coelho Costa** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Produto & Finanças) |
| **Heitor Ramos Vieira Rocha** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Operações & Mercado) |
| **Lucas Reis Silvino** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Qualidade, UX & Jurídico) |
| **Petter Douglas Rodrigues Araújo** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Arquitetura & Engenharia) |
| **Total** | — | **4.000** | **100,00%** | **R$ 4.000,00** | — |

### Síntese das Regras de Governança (Contrato Social e Acordo de Fundadores)
As minutas completas encontram-se arquivadas na pasta `docs/entrega-05/` e estabelecem:
* **Administração e Pró-Labore:** A administração cabe aos sócios designados em contrato, com possibilidade de retirada de pró-labore conforme disponibilidade de caixa e planejamento tributário, e distribuição de lucros proporcional às quotas (25% cada);
* **Vesting e Saída de Sócios (*Cliff* e *Vesting*):** O Acordo de Fundadores prevê permanência mínima (*cliff* de 12 meses e *vesting* total em 36 meses), com recompra das quotas não consolidadas pelo valor nominal;
* **Propriedade Intelectual e Confidencialidade:** Cessão integral dos direitos patrimoniais do código-fonte do **PrazoCerto** para a pessoa jurídica da sociedade, acompanhada de cláusula de sigilo e não concorrência.

---

## 28. Objeto Social e CNAEs

* **Objeto Social:** Desenvolvimento, licenciamento e manutenção de programas de computador não-customizáveis e customizáveis no modelo *Software as a Service* (SaaS) voltados à gestão de estoque, monitoramento preventivo de prazos de validade e prevenção de perdas no comércio varejista; provimento de serviços de informação e hospedagem de dados em nuvem; e suporte técnico em tecnologia da informação.

Conforme a Classificação Nacional de Atividades Econômicas (**IBGE / CONCLA**), os códigos aplicáveis à operação são:

| Tipo | Código CNAE | Descrição Oficial (IBGE / CONCLA) | Enquadramento na Operação PrazoCerto |
| :--- | :---: | :--- | :--- |
| **Principal** | **`6203-1/00`** | **Desenvolvimento e licenciamento de programas de computador não-customizáveis** | Atividade central da empresa: comercialização da plataforma SaaS padronizada PrazoCerto por assinatura mensal. |
| **Secundário** | **`6202-3/00`** | Desenvolvimento e licenciamento de programas de computador customizáveis | Adaptações específicas, relatórios personalizados e integrações sob demanda para redes de minimercados. |
| **Secundário** | **`6319-4/00`** | Portais, provedores de conteúdo e outros serviços de informação na internet | Disponibilização do painel web em nuvem e acesso online contínuo aos dados dos estabelecimentos. |
| **Secundário** | **`6209-1/00`** | Suporte técnico, manutenção e outros serviços em tecnologia da informação | Atendimento técnico, implantação assistida e suporte operacional aos lojistas assinantes. |

---

## 29. Fluxo Pesquisado para Abertura da Empresa

O procedimento simulado para abertura da **PrazoCerto Sistemas Ltda.** no município de **Lavras (MG)** segue o fluxo digital integrado da **Redesim (Rede Nacional para a Simplificação do Registro e da Legalização de Empresas e Negócios)** em conjunto com a **JUCEMG (Junta Comercial do Estado de Minas Gerais)**:

1. **Consulta Prévia de Viabilidade (Redesim / JUCEMG e Prefeitura de Lavras):** Verificação eletrônica da disponibilidade do nome empresarial (*PrazoCerto Sistemas Ltda.*) e da compatibilidade do endereço sede (endereço fiscal/virtual ou sala comercial em Lavras/MG) com os CNAEs de software escolhidos;
2. **Coleta Web e Emissão do DBE (Receita Federal):** Preenchimento do Documento Básico de Entrada (DBE) no portal da Redesim informando o quadro societário (QSA), capital social de R$ 4.000,00 e códigos CNAE;
3. **Registro do Contrato Social na JUCEMG (Registro Digital):** Protocolo eletrônico do Contrato Social consolidado no Portal de Serviços da JUCEMG, pagamento da taxa estadual (DAE) e assinatura digital dos 4 sócios por meio de certificado digital ou conta **`gov.br`** (nível Prata ou Ouro);
4. **Emissão Automática do CNPJ:** Com o deferimento do registro pela JUCEMG, a Receita Federal libera imediatamente o Comprovante de Inscrição e de Situação Cadastral (CNPJ);
5. **Dispensa de Inscrição Estadual (SEF/MG):** Como a empresa presta exclusivamente serviços de licenciamento de software (incidência de ISS) sem circulação física de mercadorias (ICMS), há dispensa automática de Inscrição Estadual na Secretaria de Estado de Fazenda de Minas Gerais;
6. **Inscrição Municipal e Habilitação de NFS-e (Prefeitura de Lavras):** Cadastro mobiliário junto à Secretaria Municipal de Fazenda de Lavras para recolhimento do ISS e liberação do sistema emissor de Nota Fiscal de Serviços Eletrônica (NFS-e) para faturamento das assinaturas;
7. **Alvará de Funcionamento / Dispensa de Licenciamento (Lei da Liberdade Econômica):** Por exercer atividade exclusivamente digital de desenvolvimento de software (classificada como **Baixo Risco** pela Resolução CGSIM nº 51/2019 e legislação estadual mineira), a empresa obtém dispensa de vistoria prévia para início imediato das operações;
8. **Opção pelo Simples Nacional e Abertura de Conta Bancária PJ:** Para empresa nova, manifestar opção no MAT/Redesim simultaneamente à inscrição no CNPJ, sujeito a requisitos e deferimento, e abrir conta PJ. [Receita Federal](https://www8.receita.fazenda.gov.br/SIMPLESNACIONAL/noticias/NoticiaCompleta.aspx?id=b6a7c2ab-c423-43a3-8253-c498bb49983a)

---

## 30. Marca e Propriedade Intelectual

Para proteger a identidade comercial do empreendimento em território nacional, foi realizada a simulação de busca de anterioridade e planejamento de registro da marca **"PrazoCerto"** junto ao **Instituto Nacional da Propriedade Industrial (INPI)**, conforme a Lei da Propriedade Industrial (Lei nº 9.279/1996):

1. **Natureza e Forma de Apresentação da Marca:**
   * **Natureza:** Marca de Produto e Serviço.
   * **Apresentação:** **Nominativa** (*"PrazoCerto"*) e **Mista** (logotipo combinando o nome *PrazoCerto* ao ícone de semáforo/farol de validade nas cores verde, amarelo e vermelho).
2. **Classificação Internacional de Produtos e Serviços de Nice (NCL) Aplicável:**
   * **Classe NCL 42 (Principal — SaaS):** *Software como serviço [SaaS]; provimento de uso temporário de software não baixável online para gestão de estoque, monitoramento de prazos de validade e prevenção de perdas no varejo; desenvolvimento e atualização de software.*
   * **Classe NCL 09 (Secundária — Aplicativos):** *Programas de computador e aplicativos móveis baixáveis para controle de validade de mercadorias, leitura de lotes e alertas de vencimento.*
   * **Classe NCL 35 (Complementar — Gestão Comercial):** *Serviços de assessoria e informações computadorizadas para gestão comercial de estoques e controle de perdas no comércio varejista.*
3. **Diagnóstico da Pesquisa de Anterioridade e Estratégia de Registro:**
   * A disponibilidade e a distintividade da expressão **"PrazoCerto"** nas classes pretendidas dependem de busca documentada e exame do INPI; a proteção não está assegurada. [INPI](https://www.gov.br/inpi/pt-br/servicos/marcas/guia-basico/guia-basico)
   * **Estratégia preventiva:** Protocolar o pedido no sistema **e-Marcas do INPI** como **"PrazoCerto Gestão de Validade"** (marca mista) titularizada pela pessoa jurídica **PrazoCerto Sistemas Ltda.**, usufruindo do **desconto de 60% nas taxas federais (GRU) concedido pelo INPI às Microempresas (ME)**.

---

## 31. Titularidade e Proteção do Software

O código-fonte, a arquitetura, os algoritmos do motor do "Farol" e a documentação técnica do **PrazoCerto** são protegidos pela **Lei do Software (Lei nº 9.609, de 19 de fevereiro de 1998)** e, subsidiariamente, pela **Lei de Direitos Autorais (Lei nº 9.610/1998)**:

1. **Regime de Direito Autoral e Prazo de Proteção:**
   * No Brasil, programas de computador recebem proteção jurídica de **direito autoral** (e não de patente industrial). A proteção independe de registro prévio, nasce a partir da criação do código-fonte e vigora por **50 (cinquenta) anos** contados de 1º de janeiro do ano subsequente à sua publicação ou criação (art. 2º, § 2º, da Lei nº 9.609/1998), com validade internacional nos 181 países signatários da Convenção de Berna.
2. **Titularidade Compartilhada e Cessão à Sociedade (LTDA):**
   * O software foi concebido e desenvolvido conjuntamente pelos **4 sócios cofundadores** (**Gabriel Coelho Costa, Heitor Ramos Vieira Rocha, Lucas Reis Silvino e Petter Douglas Rodrigues Araújo**), com rastreabilidade integral de autoria comprovada pelo histórico de commits do repositório Git.
   * No ato de constituição da **PrazoCerto Sistemas Ltda.** (e por força do Acordo de Fundadores), os 4 coautores transferem os **direitos patrimoniais de exploração econômica** do software para a pessoa jurídica da sociedade (detendo cada sócio 25% das quotas da empresa), preservados os direitos morais de autoria.
3. **Procedimento de Registro Oficial do Programa de Computador no INPI:**
   * Para garantir **segurança jurídica absoluta contra plágio ou concorrência desleal** e permitir participação futura em editais públicos de fomento (FAPEMIG, Finep, Sebrae), o código-fonte será registrado no sistema **e-Software do INPI** mediante geração do resumo criptográfico (**Hash SHA-512**) dos arquivos-fonte, pagamento da GRU e assinatura digital via `gov.br`.

---

## 32. Licenças e Dependências Tecnológicas

Para assegurar que o **PrazoCerto** possa ser comercializado no modelo SaaS por assinatura sem risco de violação de direitos de terceiros ou obrigação de abertura forçada do código proprietário (*efeito copyleft* típico de licenças GPL/AGPL), foi realizada a auditoria completa de todas as dependências de produção e desenvolvimento declaradas no arquivo [`src/package.json`](../../src/package.json) e no front-end:

| Pacote / Biblioteca | Versão | Camada | Função no PrazoCerto | Licença Oficial | Permite Uso Comercial SaaS Fechado? |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **`express`** | `^5.3.0` | Back-end | Servidor HTTP, roteamento REST e arquivos estáticos | **MIT** | ✅ Sim (Permissiva) |
| **`mysql2`** | `^3.24.6` | Back-end | Driver assíncrono MySQL com pool e transações | **MIT** | ✅ Sim (Permissiva) |
| **`jsonwebtoken`** | `^9.0.3` | Back-end | Emissão e verificação de tokens JWT de sessão | **MIT** | ✅ Sim (Permissiva) |
| **`bcryptjs`** | `^3.0.3` | Back-end | Hashing criptográfico irreversível de senhas (*salt*) | **MIT** | ✅ Sim (Permissiva) |
| **`cors`** | `^2.8.6` | Back-end | Controle de cabeçalhos Cross-Origin Resource Sharing | **MIT** | ✅ Sim (Permissiva) |
| **`dotenv`** | `^18.0.9` | Back-end | Carregamento seguro de variáveis de ambiente (`.env`) | **BSD-2-Clause** | ✅ Sim (Permissiva) |
| **`nodemon`** | `^3.1.14` | Dev | Recarregamento automático em ambiente local | **MIT** | ✅ Sim (Permissiva) |
| **`Bootstrap 5`** | `5.3.0` | Front-end | Framework CSS responsivo *mobile-first* | **MIT** | ✅ Sim (Permissiva) |
| **`Bootstrap Icons`**| `1.10.5` | Front-end | Biblioteca de ícones vetoriais da interface | **MIT** | ✅ Sim (Permissiva) |
| **`Node.js`** | `>= 18.x` | Runtime | Ambiente de execução JavaScript no servidor | **MIT** | ✅ Sim (Permissiva) |
| **`MySQL Server`** | `8.0` | Banco | SGBD relacional utilizado via protocolo cliente-servidor | **GPL v2** *(SGBD externo)* | ✅ Sim (Sem *linking* ou redistribuição do SGBD) |

**Conclusão da Auditoria de Licenças:** 100% das bibliotecas vinculadas ao código da aplicação utilizam licenças open-source **permissivas (MIT e BSD-2-Clause)**, que exigem apenas a manutenção dos avisos originais de copyright nos pacotes instalados em `node_modules/`, conferindo **total liberdade para exploração comercial proprietária no modelo SaaS**.

---

## 33. Inventário de Dados e Análise Inicial de LGPD

O **PrazoCerto** foi desenvolvido aplicando os princípios de ***Privacy by Design* (Privacidade desde a Concepção)** e **Minimização de Dados** (art. 6º, III, da Lei Geral de Proteção de Dados Pessoais — Lei nº 13.709/2018), coletando exclusivamente o mínimo estritamente necessário para autenticar o estabelecimento e operar o controle de validade:

| Tabela / Campo no MySQL | Tipo de Dado | Titular / Natureza | Finalidade Específica do Tratamento | Base Legal (Art. 7º da LGPD) | Armazenamento e Proteção Técnica |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `estabelecimentos.nome_estabelecimento` | Dado cadastral empresarial | Pessoa Jurídica (Loja) | Identificar a loja no painel e isolar seus lotes | Execução de contrato (Art. 7º, V) | Texto (`VARCHAR(120)`) isolado por `id` |
| `estabelecimentos.nome_responsavel` | **Dado Pessoal Comum** | Gestor / Lojista (PF) | Identificar o responsável pela conta do estabelecimento | Execução de contrato (Art. 7º, V) | Texto (`VARCHAR(100)`), acesso restrito via JWT |
| `estabelecimentos.email` | **Dado Pessoal Comum** | Gestor / Lojista (PF) | Credencial única de login e canal de contato da conta | Execução de contrato (Art. 7º, V) | Texto (`VARCHAR(120) UNIQUE`), não exposto publicamente |
| `estabelecimentos.senha_hash` | **Credencial de Segurança** | Gestor / Lojista (PF) | Autenticação segura do usuário no sistema | Execução de contrato e Prevenção à fraude (Art. 7º, V e Art. 11, II, g) | **Hash irreversível `bcryptjs` (custo/salt 10)**. A senha em texto puro **jamais** é gravada |
| `estabelecimentos.dias_antecedencia_alerta` | Parâmetro operacional | Pessoa Jurídica (Loja) | Configurar o gatilho do Farol Amarelo (padrão: 7 dias) | Execução de contrato (Art. 7º, V) | Inteiro (`INT DEFAULT 7`) |
| `produtos_lotes.*` (`nome`, `lote`, `data_validade`, `quantidade`, `status`) | Dados operacionais de estoque | Mercadorias (Não pessoal) | Cálculo do Farol e registro de baixas por promoção/descarte | Não aplicável (dado não pessoal) | Isolado por chave estrangeira `estabelecimento_id` |

* **Ausência de Dados Sensíveis e Garantia de Exclusão (`ON DELETE CASCADE`):** O sistema não coleta CPF, dados financeiros nem dados pessoais sensíveis (art. 5º, II, da LGPD). A integridade referencial `ON DELETE CASCADE` assegura que, mediante solicitação de exclusão da conta pelo titular (art. 18, VI, da LGPD), todos os seus registros sejam eliminados imediatamente, conforme previsto no Termo de Uso e Política de Privacidade Simulados constantes no Dossiê da Entrega 5.

---

## 34. Pesquisa Tributária e Cenários Financeiros

O Simples Nacional é a referência para a LTDA de pequeno porte, respeitados requisitos de opção e classificação das receitas. Para serviços de software sujeitos ao Fator R, divide-se a folha e encargos elegíveis pela receita bruta nos 12 meses anteriores: resultado igual ou superior a 28% leva ao Anexo III; inferior, ao Anexo V. Há regras próprias para início de atividade. A [Receita Federal](https://www8.receita.fazenda.gov.br/SimplesNacional/Arquivos/manual/perguntaosn.pdf#page=59) esclarece composição da folha e cálculo.

Com folha elegível de R$ 38.904 e receita de R$ 120.000, o fator é 32,42%. Na primeira faixa, as alíquotas nominais são 6% no III e 15,5% no V; em outras faixas calcula-se a alíquota efetiva. Sobre R$ 10.000 mensais, a diferença tributária bruta é R$ 950/mês, antes do custo adicional da folha e encargos. Pró-labore deve corresponder a trabalho e integrar o orçamento; distribuição de lucros não compõe a folha do Fator R. ISS integra o DAS na situação ordinária, observadas exceções e retenções. Lucro Presumido e Lucro Real exigem análise específica das bases, encargos e obrigações. [Simples Nacional](https://www8.receita.fazenda.gov.br/SimplesNacional/Documentos/Pagina.aspx?id=3)

---

## 35. Precificação e Modelo de Cobrança

O plano gratuito permite até 50 lotes ativos por estabelecimento e oferece cadastro, farol e configuração de antecedência. O Pro tem preço proposto de **R$ 49,90 por mês**, com previsão de lotes sem o teto gratuito, múltiplos usuários e relatórios financeiros de perdas evitadas. A aplicação possui campo de plano e aplica o limite gratuito, mas contratação, alteração de plano, cobrança, múltiplos usuários e relatórios financeiros ainda precisam ser desenvolvidos.

O preço busca ser acessível diante de sistemas de escopo mais amplo e deve ser testado com clientes reais. A assinatura exige R$ 49,90 de contribuição adicional mensal do cliente para se pagar; recuperar R$ 49,90 em vendas não implica o mesmo ganho, pois existem custos de mercadorias e descontos. Disposição a pagar e retorno permanecem hipóteses de validação.

---

## 36. Simulação da Primeira Operação Comercial

Para uma mensalidade de R$ 49,90, a operação prevê emissão de NFS-e pelo prestador e pagamento por cartão. Sem folha elegível, na primeira faixa do Anexo V, o DAS estimado é R$ 7,73 (15,5%); à taxa de cartão de 4,98%, o processamento é R$ 2,49. Restam **R$ 39,68 por assinatura**, ou aproximadamente 79,52% da receita, antes dos custos fixos. Para dez mensalidades: receita de R$ 499,00, DAS de R$ 77,30, taxas de R$ 24,90 e contribuição de R$ 396,80. Após R$ 450 de custos fixos, o resultado é -R$ 53,20. A emissão fiscal e o recolhimento obedecem às regras aplicáveis. A [tarifa de referência](https://www.mercadopago.com.br/blog/links-pagamento-o-que-sao-vantagens) é para cartão à vista com recebimento imediato e pode variar. Não há integração de cobrança ou NFS-e no MVP.

---

### 37. Estratégia Inicial de Entrada no Mercado (Go-to-Market)

A estratégia de entrada no mercado (*Go-to-Market*) do **PrazoCerto** prioriza validação comercial rápida, baixo custo de aquisição e proximidade geográfica, com a meta de conquistar os **primeiros 10 a 20 estabelecimentos ativos em Lavras (MG) e região** nos primeiros meses de operação.

1. **Perfil de Cliente Ideal (ICP Inicial):**
   Mercearias de bairro, padarias, minimercados e lojas de conveniência independentes situados em Lavras (MG), com alta rotatividade de produtos perecíveis (laticínios, frios, panificação, bebidas e mercearia seca de giro curto) e que atualmente controlam validades de forma visual ou em anotações manuais.

2. **Canais e Táticas de Aquisição:**
   - **Prospecção Presencial Consultiva (Venda Direta Local):** Visitas presenciais aos estabelecimentos em horários de menor movimento no caixa (meio da manhã ou meio da tarde). Em uma abordagem objetiva de 5 a 10 minutos, o fundador demonstra o **Sistema de Farol** diretamente no smartphone do lojista e realiza o cadastro assistido de 5 a 10 lotes críticos da prateleira na hora, gerando percepção imediata de utilidade.
   - **Adoção sem Fricção via Modelo *Freemium* (*Product-Led Growth*):** O **Plano Gratuito (até 50 lotes ativos)** elimina a barreira financeira inicial e dispensa cartão de crédito no cadastro. O lojista experimenta o sistema na rotina real e, ao comprovar a redução de perdas e ultrapassar o limite de 50 lotes ativos, migra naturalmente para o **Plano Pro (R$ 49,90/mês)**.
   - **Parcerias Institucionais e Rede de Indicação:** Articulação com entidades locais — como a **Associação Comercial, Industrial e de Serviços de Lavras (ACIL)** e escritórios de contabilidade que atendem microempresas varejistas — para divulgação da solução entre associados, somada a um programa simples de indicação entre comerciantes (concessão de 1 mês gratuito no Plano Pro para cada loja indicada que ativar assinatura).

3. **Funil Comercial Inicial:**
   `Visita presencial / Indicação` $\rightarrow$ `Cadastro gratuito e ativação dos primeiros lotes` $\rightarrow$ `Uso semanal do Painel Farol e registro de baixas` $\rightarrow$ `Conversão para o Plano Pro ao atingir > 50 lotes ou demandar múltiplos usuários`.

---

### 38. Métricas do Negócio

Para acompanhar a tração comercial, a retenção da base e a entrega real de valor ao lojista, a gestão do **PrazoCerto** monitorará seis indicadores-chave de desempenho (KPIs):

| Indicador (KPI) | Fórmula / Definição Operacional | Meta Inicial / Referência | Frequência |
| :--- | :--- | :--- | :---: |
| **CAC (Custo de Aquisição de Cliente)** | $\frac{\text{Despesas comerciais e de divulgação}}{\text{Novos assinantes Pro no período}}$ | $\le \text{R\$ 80,00}$ por cliente (payback $\le 2$ meses) | Mensal |
| **LTV (*Lifetime Value*)** | $\frac{\text{Ticket Médio (R\$ 49,90)}}{\text{Churn Rate Mensal}}$ | $\ge \text{R\$ 1.247,50}$ brutos ($\text{LTV/CAC} \ge 3\text{x}$) | Trimestral |
| **Churn Rate (Cancelamento Mensal)** | $\frac{\text{Assinantes Pro cancelados no mês}}{\text{Total de assinantes Pro no início do mês}} \times 100$ | $< 4,0\%$ ao mês (retenção $\ge 25$ meses) | Mensal |
| **Conversão Gratuito $\rightarrow$ Pro** | $\frac{\text{Lojas que migraram para o Plano Pro}}{\text{Total de lojas ativas no Plano Gratuito}} \times 100$ | $15\%$ a $25\%$ em até 60 dias de uso | Mensal |
| **Ativação e Uso Semanal (WAU)** | Percentual de lojas cadastradas que registram ou dão baixa em $\ge 1$ lote por semana | $\ge 70\%$ da base ativa | Semanal |
| **Perdas Evitadas no Estoque** | Quantidade e valor estimado dos lotes baixados como *"Vendido/Promoção"* antes do vencimento | Superar em $\ge 3\text{x}$ o valor da mensalidade (R$ 49,90) | Mensal |

- **Coerência Econômica:** Considerando o ticket de **R$ 49,90/mês** e a margem de contribuição de **R$ 39,68** por assinatura no cenário-base (Anexo V, Seção 36), manter o CAC abaixo de R$ 80,00 garante recuperação do investimento comercial em aproximadamente dois meses e preserva uma relação **LTV/CAC superior a 3:1**, referência adotada para operações SaaS B2B saudáveis.
- **Métrica-Estrela de Valor (*North Star Metric*):** O acompanhamento de **perdas evitadas** tangibiliza o retorno sobre o investimento (ROI) para o varejista: evitar o descarte de apenas 3 a 5 itens perecíveis por mês já cobre integralmente o custo da assinatura mensal.

---

### 39. Riscos e Limitações

A matriz abaixo sintetiza os principais riscos operacionais, comerciais, técnicos e de escopo identificados para o empreendimento, acompanhados de suas respectivas medidas de mitigação:

| Categoria | Risco / Limitação Identificada | Probabilidade | Impacto | Medida de Mitigação |
| :--- | :--- | :---: | :---: | :--- |
| **Operacional / Comportamental** | **Falta de disciplina do lojista no cadastro contínuo:** na correria diária da loja, o repositor pode esquecer de registrar novos lotes recebidos, deixando o painel desatualizado. | Alta | Alto | Interface *mobile-first* operável com uma mão, atalhos rápidos de antecedência (7/10/15 dias), onboarding assistido na implantação e inclusão futura de leitura de código de barras via câmera. |
| **Comercial / Monetização** | **Permanência prolongada no Plano Gratuito:** estabelecimentos menores podem operar indefinidamente abaixo de 50 lotes sem converter para o Plano Pro. | Média | Alto | Calibragem do teto gratuito em 50 lotes ativos (gatilho natural para lojas com giro recorrente) e oferta de recursos exclusivos no Pro (múltiplos usuários, relatórios de perdas evitadas e alertas via WhatsApp). |
| **Técnico / Infraestrutura** | **Oscilação de internet nos corredores e depósitos:** sinal instável de Wi-Fi ou rede móvel 4G dentro da loja pode dificultar consultas em tempo real. | Média | Médio | Front-end leve sem *bundles* pesados (baixo consumo de dados) e planejamento de cache local / fila de sincronização offline nas próximas versões pós-MVP. |
| **Escopo do MVP** | **Ausência de integração nativa com PDV/ERP e NF-e:** no estágio atual, a entrada de lotes é manual e não importa XML de notas fiscais de compra. | Alta | Médio | Posicionar o PrazoCerto como ferramenta complementar de implantação imediata (sem depender de troca do sistema de caixa) e priorizar importação de XML no roadmap futuro. |
| **Gestão / Equipe** | **Disponibilidade *part-time* dos sócios fundadores:** conciliação entre atividades acadêmicas e operação comercial na fase inicial. | Média | Médio | Divisão clara de responsabilidades formalizada no Acordo de Fundadores, arquitetura web única de baixa manutenção e reinvestimento das primeiras receitas recorrentes na operação. |
---

## 40. Privacidade, Segurança, Acessibilidade e Ética

1. **Segurança da Informação Aplicada ao Código:**
   * **Criptografia de Senhas:** Utilização do algoritmo `bcryptjs` com geração de *salt* aleatório de 10 rodadas no momento do registro (`authController.js`), tornando inviável a recuperação da senha original mesmo em caso de vazamento do banco.
   * **Autenticação *Stateless* com JWT:** Tokens têm expiração de sete dias. O código utiliza `JWT_SECRET` e possui uma chave padrão de desenvolvimento quando a variável não está definida; para implantação, é necessário configurar segredo próprio.
   * **Prevenção contra *SQL Injection*:** 100% das consultas SQL utilizam *Prepared Statements* / consultas parametrizadas (`pool.query('SELECT ... WHERE id = ?', [id])`), neutralizando ataques de injeção de SQL.
   * **Segregação de Segredos:** Credenciais de banco de dados e chaves JWT são mantidas exclusivamente no arquivo `.env` (ignorado pelo controle de versão via `.gitignore`), disponibilizando-se apenas o modelo `.env.example`.
2. **Acessibilidade Visual e Ergonomia Mobile (*Design Inclusivo*):**
   * **Independência de Cor para Daltônicos (WCAG):** Embora o painel utilize a metáfora visual do semáforo (🔴 Vermelho, 🟡 Amarelo, 🟢 Verde), o sistema **não depende exclusivamente da cor** para transmitir a informação crítica. Cada lote recebe automaticamente uma **etiqueta textual explícita e autoexplicativa** gerada pela API (`etiqueta_acao`):
     * 🔴 `"Vencido há X dias — Retirar da Gôndola"` / `"Vence hoje — Retirar da Gôndola"`
     * 🟡 `"Vence em X dias — Sugerir Promoção"`
     * 🟢 `"Vence em X dias — Dentro do prazo seguro"`
   * **Ergonomia para Operação com Uma Mão Só:** Como repositores e lojistas utilizam o celular nos corredores enquanto seguram mercadorias, a interface adota navegação fixa na parte inferior da tela (*Bottom Navigation*, ao alcance do polegar), campos de formulário amplos (`form-control-lg`) e botões de toque rápido (7, 10 e 15 dias) que evitam a digitação manual desnecessária.
3. **Compromisso Ético na Pesquisa e no Negócio:**
   * Durante todas as etapas de validação (entrevistas da Entrega 2 e testes de usabilidade do MVP na Entrega 4), as participações foram voluntárias, com finalidade estritamente acadêmica informada previamente e preservação da identidade dos comerciantes locais.
   * No âmbito social e ambiental, o propósito central do **PrazoCerto** é combater o **desperdício de alimentos** no pequeno varejo, incentivando a venda de produtos próximos ao vencimento a preços acessíveis (promoções relâmpago) e impedindo que produtos vencidos permaneçam expostos ao consumidor final.

---

## 41. Uso de Inteligência Artificial (Declaração Obrigatória — Seção 23.1 do Edital)

Em conformidade com a Seção 23.1 do edital, o grupo declara que utilizou ferramentas de **Inteligência Artificial generativa** como apoio ao longo do desenvolvimento do projeto[cite: 23, 30]:

1. **Ferramentas Utilizadas:** Assistentes de IA generativa (modelos de linguagem) empregados como apoio de produtividade ao longo das etapas do trabalho[cite: 23, 30].
2. **Finalidade:** Apoio na estruturação e refatoração de código, revisão textual, organização de documentos e apoio à preparação de roteiros e slides de apresentação[cite: 23, 30].
3. **Atividades em que Foi Utilizada:** Geração/revisão de trechos de código e testes, organização de seções do relatório e do dossiê, e revisão de clareza e formatação do texto[cite: 23, 30].
4. **Revisão Humana:** Todo conteúdo gerado ou sugerido por IA foi lido, conferido e ajustado pelos integrantes responsáveis de cada seção, confrontando com o código-fonte do repositório, os requisitos do edital e os registros reais do projeto[cite: 23, 30].
5. **Limitações Percebidas:** As ferramentas podem produzir generalizações, inferências comerciais ou suposições não verificadas nos dados locais, além de exigir revisão cuidadosa de formatação e consistência entre seções[cite: 23, 30].
6. **Garantia de Integridade das Evidências:** Nenhuma entrevista, participante, resposta de questionário, dado ou resultado de teste foi fabricado ou substituído por IA; as validações foram conduzidas com pessoas reais do público-alvo e revisadas pela equipe[cite: 23, 30].

---

## 42. Próximos Passos

Com o núcleo funcional do MVP validado junto a comerciantes reais, a evolução pós-disciplina do **PrazoCerto** está estruturada em quatro marcos incrementais guiados diretamente pelas sugestões coletadas nos testes de campo:

1. **Leitor de Código de Barras (EAN-13) via Câmera do Smartphone (Curto Prazo — Meses 1 a 2):**
   * Integração de biblioteca de leitura óptica nativa no navegador (ex.: *Html5-QRCode* / *ZXing*) para escanear o código de barras do produto diretamente na gôndola, preenchendo automaticamente o nome e a categoria do item e reduzindo o tempo de cadastro de 18 para menos de 6 segundos.
2. **Notificações Ativas Automatizadas via WhatsApp (Curto Prazo — Meses 2 a 3):**
   * Implementação de rotina agendada integrada à API oficial do WhatsApp Business para enviar ao lojista, no início da manhã, um resumo automático dos itens que entraram nas faixas **Amarela** (sugestão de promoção) e **Vermelha** (retirada imediata), eliminando a necessidade de abrir o sistema manualmente todos os dias.
3. **Dashboard Financeiro de "Perdas Evitadas" em Reais (Médio Prazo — Meses 3 a 5):**
   * Inclusão do campo opcional de preço de custo/venda no lote para calcular e exibir ao dono da loja o valor monetário exato recuperado por meio de vendas promocionais preventivas, reforçando a percepção de retorno sobre o investimento (ROI) e impulsionando a conversão do Plano Gratuito para o Plano Pro.
4. **Importação Simplificada de XML de Nota Fiscal Eletrônica — NF-e (Médio/Longo Prazo — Meses 5 a 6):**
   * Permitir que o comerciante importe o arquivo XML da nota do fornecedor para pré-carregar os itens recebidos no estoque, restando apenas informar a data de validade de cada lote.

---

## 43. Conclusão

O desenvolvimento do **PrazoCerto** demonstrou na prática como a engenharia de software orientada ao problema real permite transformar uma dor cotidiana e silenciosa do pequeno varejo alimentício — a perda de mercadorias perecíveis por vencimento — em uma oportunidade concreta de negócio digital enxuto e escalável.

Ao longo das etapas da disciplina, a equipe partiu da investigação empírica junto a comerciantes locais, estruturou um modelo de negócio *SaaS Freemium* aderente à realidade financeira das micro e pequenas empresas e construiu um Mínimo Produto Viável funcional, seguro e responsivo (*mobile-first*). Os 5 testes de usabilidade realizados com representantes do público-alvo confirmaram não apenas a facilidade de operação do **Sistema de "Farol"**, mas também a importância de evoluir o produto a partir do uso real — evidenciada pela incorporação dos botões rápidos de antecedência para uso com uma mão só e pela refatoração transacional para baixas parciais de lotes.

Por fim, os estudos técnico, tributário e societário identificam condições e custos para avançar. Permanecem necessários o registro da interação adicional, a medição de adoção e impacto, a validação do preço e a confirmação dos custos e do enquadramento antes de uma operação comercial.

---

## 44. Referências

- **ABRAS — Associação Brasileira de Supermercados.** *Pesquisa de Perdas no Varejo Brasileiro* (relatório de referência setorial citado no projeto). Disponível em: `https://static.abras.com.br/pdf/perdas2021.pdf`.
- **Sebrae.** *Estudos e pesquisas sobre gestão e uso de tecnologia em micro e pequenas empresas* (documento de referência citado no projeto). Disponível em: `https://bibliotecas.sebrae.com.br/chronus/ARQUIVOS_CHRONUS/bds/bds.nsf/ab9bb501c8904a780096e107a93aeace/%24File/19680.pdf`.
- **Osterwalder, A.; Pigneur, Y.** *Business Model Generation: A Handbook for Visionaries, Game Changers, and Challengers*. John Wiley & Sons.
- **Brasil.** *Lei nº 10.406, de 10 de janeiro de 2002* (Código Civil Brasileiro — Sociedade Limitada, arts. 1.052 a 1.087).
- **Brasil.** *Lei Complementar nº 123, de 14 de dezembro de 2006* (Estatuto Nacional da Microempresa e da Empresa de Pequeno Porte — Simples Nacional).
- **Brasil.** *Lei nº 9.609, de 19 de fevereiro de 1998* (Dispõe sobre a proteção da propriedade intelectual de programa de computador, sua comercialização no País e dá outras providências).
- **Brasil.** *Lei nº 9.279, de 14 de maio de 1996* (Regula direitos e obrigações relativos à propriedade industrial).
- **Brasil.** *Lei nº 13.709, de 14 de agosto de 2018* (Lei Geral de Proteção de Dados Pessoais — LGPD).
- **Brasil.** *Lei Complementar nº 238, de 21 de outubro de 2026* e **Câmara dos Deputados.** *PLP 25/2026* (referências legislativas citadas na análise de enquadramento).
- **Receita Federal / Simples Nacional.** *Perguntas e Respostas do Simples Nacional* e portal oficial do Simples Nacional (`https://www8.receita.fazenda.gov.br/SimplesNacional/`).
- **IBGE / CONCLA.** *Classificação Nacional de Atividades Econômicas (CNAE)* — códigos `6203-1/00`, `6202-3/00`, `6319-4/00` e `6209-1/00`.
- **INPI — Instituto Nacional da Propriedade Industrial.** *Guia Básico de Marcas* e registro de programas de computador (`https://www.gov.br/inpi/`).
- **Redesim / JUCEMG.** Fluxo digital de abertura empresarial e registro mercantil em Minas Gerais.
- **Mercado Pago.** *Tarifas e meios de pagamento* (referência de taxa utilizada na simulação financeira).

---

## 45. Apêndices (Registro das Contribuições Individuais e Link do Vídeo Pitch)

- **Link do Vídeo da Apresentação Final / Pitch no YouTube:** https://www.youtube.com/watch?v=LEJQPZQevQ8 *(Configurado como Público ou Não listado, conforme Seção 20 do edital)*[cite: 20, 28, 32].

### Registro das Contribuições Individuais dos Integrantes Ativos (Item 18.2.21)

| Integrante | Foco na Entrega 5 e Pitch | Contribuições no Código / Repositório / Validação | Seções do Relatório / Dossiê e Vídeo |
| :--- | :--- | :--- | :--- |
| **Gabriel Coelho Costa** | Validação do problema, concorrentes e viabilidade mercadológica, financeira e tributária[cite: 29, 32]. | Consolidação de evidências da Entrega 2, análise de concorrentes e simulações financeira, tributária e comercial[cite: 29, 30]. | Tópicos 7, 8, 9, 21, 24, 34, 35 e 36; Bloco 1 do vídeo (~00:00 a 03:15)[cite: 29, 30, 32]. |
| **Heitor Ramos Vieira Rocha** | Modelo de negócio (Canvas), Go-to-Market, viabilidade operacional e governança/IA[cite: 30, 32]. | Atualização do `README.md`, organização de referências e registro de contribuições; apoio às atividades de validação/organização do grupo[cite: 28, 30]. | Tópicos 10, 11, 12, 23, 37, 38, 39, 41, 44 e 45; Bloco 2 do vídeo (~03:15 a 06:15)[cite: 30, 32]. |
| **Lucas Reis Silvino** | Validação de usabilidade do MVP, formalização societária e fechamento do relatório[cite: 30, 32]. | Consolidação dos 5 testes de usabilidade (Entrega 4), capturas/evidências e minutas societárias em `docs/entrega-05/`[cite: 30, 31]. | Tópicos 19, 20, 25 a 29, 42 e 43; Bloco 4 do vídeo (~09:45 a 13:00)[cite: 31, 32]. |
| **Petter Douglas Rodrigues Araújo** | Core do MVP, viabilidade técnica, propriedade intelectual e segurança/LGPD[cite: 28, 32]. | Desenvolvimento/integração do MVP (Node.js/Express/MySQL/Front-end), motor do Farol, deploy e documentação técnica[cite: 28, 29, 32]. | Tópicos 1 a 6, 13 a 18, 22, 30, 31, 32, 33 e 40; Bloco 3 do vídeo (~06:15 a 09:45)[cite: 28, 29, 32]. |