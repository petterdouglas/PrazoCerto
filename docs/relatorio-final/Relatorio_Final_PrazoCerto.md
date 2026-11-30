# 📘 Relatório Final Consolidado — PrazoCerto

> **Instruções para o Grupo:**  
> Este é o **documento oficial unificado do Relatório Final** (Seção 19 do Edital `Tp_Empreendedorismo_2026_2.pdf`), estruturado **exatamente na ordem obrigatória dos 45 tópicos** exigidos pelo Prof. Johnatan Oliveira.  
> * Os tópicos do **Petter Douglas** (**1 a 6, 13 a 18, 22, 30, 31, 32, 33 e 40**) **já estão 100% preenchidos e revisados** neste arquivo.  
> * **Gabriel, Heitor e Lucas:** basta substituir os blocos marcados com `[PREENCHER — Responsável: ...]` pelos seus respectivos textos e, ao final, exportar este documento para PDF na pasta `docs/relatorio-final/`.

---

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

O **PrazoCerto** é uma plataforma web *mobile-first* comercializada no modelo *Software as a Service* (SaaS B2B *Freemium*) concebida para resolver uma das dores mais recorrentes e custosas do pequeno varejo alimentício (mercearias, mercados de bairro, padarias e lojas de conveniência): **o prejuízo financeiro causado pelo vencimento despercebido de mercadorias perecíveis nas prateleiras**. Enquanto o controle manual em cadernos ou inspeções visuais falha pela falta de alertas proativos e os sistemas de gestão tradicionais (ERPs) são caros, burocráticos e focados apenas em faturamento fiscal, o **PrazoCerto** atua diretamente na rotina de gôndola. Por meio de um cadastro simplificado de lotes em poucos segundos e de um motor automatizado de cálculo de criticidade (**Sistema de "Farol"** — Verde, Amarelo e Vermelho) com antecedência configurável pela loja, o software destaca visualmente quais itens exigem retirada imediata e quais devem entrar em promoção relâmpago antes que vençam. Validado em campo com comerciantes reais e testado por meio de um MVP funcional construído em Node.js, Express, MySQL e Bootstrap, o empreendimento estrutura-se juridicamente como uma **Sociedade Limitada (LTDA)** de porte **Microempresa (ME)**, optante pelo **Simples Nacional (Anexo III via Fator R)**, combinando um **Plano Gratuito** (até 50 lotes ativos) para aquisição sem atrito e um **Plano Pro** por assinatura mensal recorrente.

---

## 3. Introdução

O setor de varejo alimentar de pequeno porte representa um pilar essencial da economia local brasileira, abastecendo diariamente bairros e comunidades com produtos de alta rotatividade, como laticínios, frios, panificados e bebidas. Apesar de sua relevância econômica, esses estabelecimentos operam com margens de lucro estreitas e equipes enxutas, nas quais o próprio proprietário acumula funções de compras, atendimento e controle de estoque.

Nesse cenário, a perda de mercadorias por expiração do prazo de validade constitui um dreno invisível e constante na rentabilidade do comerciante. Este relatório consolida a trajetória completa de desenvolvimento do **PrazoCerto** ao longo da disciplina de Empreendedorismo em Sistemas de Informação — desde a identificação e validação empírica do problema junto a varejistas reais, passando pela modelagem de negócio e construção de um Mínimo Produto Viável (MVP) de software, até os testes de usabilidade com representantes do público-alvo, a análise de viabilidade e a simulação completa de sua formalização empresarial em Lavras (MG).

---

## 4. Problema e Contexto

Em pequenos estabelecimentos alimentícios, o acompanhamento das datas de validade de centenas de itens perecíveis ainda depende de **inspeções visuais manuais exaustivas** nas gôndolas ou de anotações informais em cadernos e planilhas que rapidamente ficam desatualizadas. Na rotina corrida de reposição e atendimento no balcão, lotes mais antigos frequentemente ficam esquecidos no fundo das prateleiras e só são descobertos quando já estão vencidos.

Por outro lado, os softwares de gestão tradicionais disponíveis no mercado (ERPs de retaguarda e sistemas de frente de caixa/PDV) foram desenhados para processos contáebis e emissão de notas fiscais em computador de mesa. Eles exigem cadastros extensos, treinamento complexo e alto custo de implantação, além de não oferecerem alertas visuais ágeis no celular para quem está circulando pelos corredores da loja.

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
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Objetivo da validação da Entrega 2, metodologia aplicada (entrevistas semiestruturadas presenciais e questionário Google Forms), perfil dos participantes entrevistados e roteiro utilizado (com base em `docs/entrega-02/PrazoCerto-Entrega-2.pdf`).

---

## 8. Evidências e Aprendizados
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Síntese das entrevistas e respostas do formulário, principais achados, padrões identificados, hipóteses confirmadas/refinadas, personas representativas e decisão do grupo de prosseguir para o MVP.

---

## 9. Concorrentes e Alternativas
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Comparativo das 5 alternativas/concorrentes diretos e indiretos analisados na Entrega 2 (solução, público, funcionalidades, preço, pontos fortes, limitações e oportunidade percebida para o PrazoCerto).

---

## 10. Proposta de Valor
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Segmento prioritário, problema prioritário, necessidade central, declaração da proposta de valor, benefício principal, diferenciais e justificativa baseada nas evidências da Entrega 2 (com base na Entrega 3).

---

## 11. Modelo de Negócio (Business Model Canvas)
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Os **9 blocos completos do Business Model Canvas** (1. Segmentos de Clientes; 2. Proposta de Valor; 3. Canais; 4. Relacionamento com Clientes; 5. Fontes de Receita — Freemium/Pro; 6. Recursos-Chave; 7. Atividades-Chave; 8. Parceiros-Chave; 9. Estrutura de Custos) + imagem/tabela visual do quadro Canvas.

---

## 12. Personal Business Model Canvas
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Reflexão do Personal BMC da equipe de 4 integrantes relacionando: competências, recursos disponíveis, conhecimentos, rede de contatos, limitações, apoios, benefícios esperados e esforços necessários.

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
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Metodologia e resultados dos **5 testes de usabilidade com representantes do público-alvo** (Objetivo, Tarefa solicitada, Observação da utilização, Dificuldade encontrada, Comentário do participante, Percepção de valor, Sugestão e Decisão do grupo) e métricas observadas.

---

## 20. Alterações Realizadas Após a Validação
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Descrever as melhorias aplicadas a partir dos testes de usabilidade: (1) manutenção e destaque dos botões de clique rápido (7, 10 e 15 dias) para operação com uma única mão nos corredores; (2) refatoração da rota de baixa (`/api/produtos/:id/baixa`) para exigir quantidade explícita e suportar **baixa parcial de lotes**; e (3) integração visual do Dashboard do Farol no front-end mobile.

---

## 21. Viabilidade Mercadológica
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Análise da demanda recorrente no pequeno varejo alimentício, disposição de uso observada nas validações e diferencial competitivo frente aos sistemas tradicionais.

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

## 23. Viabilidade Operacional
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Como a equipe de 4 sócios manterá a operação do SaaS no dia a dia (onboarding self-service, suporte enxuto via WhatsApp, monitoramento e evolução da plataforma).

---

## 24. Viabilidade Financeira Inicial
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Custos fixos mensais estimados (hospedagem cloud, banco MySQL, domínio, contabilidade), projeção de receita no 1º ano (R$ 120.000,00/ano — R$ 10.000,00/mês) e cálculo do Ponto de Equilíbrio (*Break-even*).

---

## 25. Formalização Empresarial Simulada
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Contextualização da constituição da **PrazoCerto Sistemas Ltda.** em Lavras (MG), porte **ME (Microempresa)** e motivos legais pelos quais a startup não pode ser MEI (Anexo XI da Resolução CGSN nº 140/2018, pluralidade de 4 sócios, teto de faturamento e fase atual do PLP 25/2026 na CFT da Câmara dos Deputados).

---

## 26. Estrutura Empresarial Escolhida e Justificativa
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Escolha da **Sociedade Limitada (LTDA)** (arts. 1.052 a 1.087 do Código Civil), justificativa (pluralidade de sócios, proteção patrimonial limitada ao capital social e adesão ao Simples Nacional) e tabela comparativa com EI, SLU e S.A.

---

## 27. Quadro Societário e Capital Social Simulado
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Divisão igualitária de quotas entre os **4 sócios** (Gabriel Coelho Costa — 25%, Heitor Ramos Vieira Rocha — 25%, Lucas Reis Silvino — 25%, Petter Douglas Rodrigues Araújo — 25%), capital social inicial simulado de R$ 4.000,00 e síntese das regras do Contrato Social e do Acordo de Fundadores.

---

## 28. Objeto Social e CNAEs
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Objeto social e códigos CNAE de 7 dígitos pesquisados no IBGE/CONCLA: Principal **`6203-1/00`** (*Desenvolvimento e licenciamento de programas de computador não-customizáveis*) e Secundários **`6202-3/00`**, **`6319-4/00`** e **`6209-1/00`**.

---

## 29. Fluxo Pesquisado para Abertura da Empresa
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* As 8 etapas ordenadas de abertura em Lavras/MG via Redesim e JUCEMG (1. Consulta de Viabilidade → 2. DBE → 3. Contrato Social assinado via `gov.br` e DAE na JUCEMG → 4. Emissão automática do CNPJ → 5. Dispensa de Inscrição Estadual → 6. Inscrição Municipal/ISS e NFS-e na Prefeitura de Lavras → 7. Alvará/Dispensa de Baixo Risco → 8. Opção pelo Simples Nacional e Conta PJ).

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
   * Termos isolados como *"Prazo"* ou *"Certo"* são de uso comum, mas a expressão composta **"PrazoCerto"** aplicada especificamente a software de monitoramento preventivo de validade no pequeno varejo alimentício apresenta **distintividade suficiente** nas Classes 09 e 42 (não se confundindo com marcas de serviços financeiros ou jurídicos em outras classes, pelo **Princípio da Especialidade**).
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
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Escolha do **Simples Nacional**, comparação com Lucro Presumido e Lucro Real, cálculo detalhado do **Fator R** ($\text{Folha R\$ 38.904,00} \div \text{Receita R\$ 120.000,00} = 32{,}42\% \ge 28\% \Rightarrow$ **Anexo III com alíquota de 6,0%**), discussão da economia gerada pelo planejamento do pró-labore (R$ 771,69/mês ou R$ 9.260,28/ano) e distribuição isenta de lucros.

---

## 35. Precificação e Modelo de Cobrança
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Detalhamento da estratégia *Freemium* (Plano Gratuito limitado a 50 lotes ativos vs. Plano Pro por assinatura mensal recorrente de R$ 49,90/mês).

---

## 36. Simulação da Primeira Operação Comercial
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Simulação financeira da venda das primeiras assinaturas do Plano Pro (emissão de NFS-e em Lavras/MG, receita bruta, desconto de 6,0% do DAS no Anexo III, taxa de meio de pagamento e margem líquida por cliente).

---

## 37. Estratégia Inicial de Entrada no Mercado
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Estratégia *Go-to-Market* para conquistar os primeiros 10 a 20 pequenos varejos em Lavras/MG (visitas presenciais com demonstração no celular, entrada via Plano Gratuito e parcerias locais).

---

## 38. Métricas
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Indicadores de desempenho do negócio (CAC, LTV, Churn Rate, Taxa de Conversão Gratuito $\rightarrow$ Pro e perdas evitadas pelos lojistas).

---

## 39. Riscos e Limitações
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Principais riscos mercadológicos, operacionais e técnicos do MVP e ações de mitigação.

---

## 40. Privacidade, Segurança, Acessibilidade e Ética

1. **Segurança da Informação Aplicada ao Código:**
   * **Criptografia de Senhas:** Utilização do algoritmo `bcryptjs` com geração de *salt* aleatório de 10 rodadas no momento do registro (`authController.js`), tornando inviável a recuperação da senha original mesmo em caso de vazamento do banco.
   * **Autenticação *Stateless* com JWT:** Sessões autenticadas por tokens JSON Web Token assinados com chave secreta de ambiente (`process.env.JWT_SECRET`) e tempo de expiração definido (`expiresIn: '8h'`), compatível com a jornada de um turno de trabalho no varejo.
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
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Informar: (1) ferramentas de IA generativa utilizadas como apoio; (2) finalidade; (3) atividades em que foram utilizadas (apoio na estruturação de código, revisão textual e organização documental); (4) forma de revisão humana realizada pela equipe; e (5) limitações percebidas, reafirmando que todas as entrevistas e testes foram conduzidos pela equipe sem fabricação de dados.

---

## 42. Próximos Passos
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Roadmap pós-MVP: leitura de código de barras via câmera do smartphone, notificações ativas automatizadas via WhatsApp, dashboard financeiro de perdas evitadas em reais (R$) e importação simplificada de notas fiscais (XML).

---

## 43. Conclusão
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Síntese final conectando o problema validado, a proposta de valor testada pelo MVP PrazoCerto, os aprendizados obtidos com os lojistas e a viabilidade real do empreendimento.

---

## 44. Referências
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Fontes oficiais e bibliográficas consultadas ao longo do trabalho (Osterwalder & Pigneur — *Business Model Generation*; ABRAS; Sebrae; IBGE/CONCLA; Lei Complementar nº 123/2006; Lei nº 9.609/1998 — Lei do Software; Lei nº 13.709/2018 — LGPD; Câmara dos Deputados — PLP 25/2026; JUCEMG; Receita Federal/Redesim).

---

## 45. Apêndices (Registro das Contribuições Individuais e Link do Vídeo Pitch)
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:*  
> 1. **Link do Vídeo da Apresentação Final / Pitch no YouTube:** `[INSERIR LINK DO YOUTUBE AQUI]`  
> 2. **Tabela de Registro das Contribuições Individuais dos 4 Integrantes (Item 18.2.21 do Edital):** Detalhando as entregas, módulos de código, entrevistas/testes e seções do dossiê/relatório produzidos por **Gabriel Coelho Costa**, **Heitor Ramos Vieira Rocha**, **Lucas Reis Silvino** e **Petter Douglas Rodrigues Araújo**.
