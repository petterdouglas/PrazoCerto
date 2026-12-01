# 📁 Dossiê de Formalização Empresarial, Viabilidade e Governança (Entrega 5)

> **Empreendimento:** PrazoCerto Sistemas Ltda. — Controle Inteligente de Validade para o Pequeno Varejo  
> **Disciplina:** Empreendedorismo em Sistemas de Informação (GCC137 — 2026/2) — UFLA  
> **Professor:** Johnatan Oliveira  
> **Integrantes Ativos (4 sócios):** Gabriel Coelho Costa, Heitor Ramos Vieira Rocha, Lucas Reis Silvino e Petter Douglas Rodrigues Araújo  
> **Referência no Edital:** Seção 18.2 (Itens 11 a 18 do Pacote Final) e Seção 19 (Tópicos 21 a 40)

---

## Parte 1 — Análise de Viabilidade do Empreendimento (Item 18.2.11)

### 21. Viabilidade Mercadológica

O público prioritário são mercearias, padarias e mercados com perecíveis e reposição frequente. As três entrevistas documentadas relatam controle manual, inclusive junto a sistemas de estoque, e apontam intensidade menor em uma conveniência com poucos perecíveis. Das quatro respostas ao formulário, três indicam promoções ou descontos para produtos próximos do vencimento. Os sete registros verificáveis não permitem generalizar a demanda regional ou estimar disposição a pagar; resta documentar ao menos mais uma interação válida para atingir o mínimo de oito do edital.

A [ABRAS](https://static.abras.com.br/pdf/perdas2021.pdf) estimou perdas gerais de 1,79% do faturamento bruto dos supermercados em 2020, índice que inclui causas além do vencimento. Pesquisa do [Sebrae](https://bibliotecas.sebrae.com.br/chronus/ARQUIVOS_CHRONUS/bds/bds.nsf/ab9bb501c8904a780096e107a93aeace/%24File/19680.pdf) encontrou uso de software ou aplicativos de gestão em 44% dos pequenos negócios pesquisados em 2020. São indicadores de contexto, não resultados do PrazoCerto. Alertas também existem em concorrentes; a oportunidade proposta é uma rotina simples e centrada na validade. Medir uso semanal, conversão, cancelamentos e perdas em períodos comparáveis antes de atribuir redução ao produto.

---

### 22. Viabilidade Técnica *(Concluído — Petter Douglas)*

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

### 24. Viabilidade Financeira Inicial

O orçamento mensal prevê hospedagem R$ 40, MySQL R$ 80, domínio R$ 4, contabilidade R$ 250 e reserva R$ 76: **R$ 450/mês**. São estimativas sem pró-labore, encargos de pessoal, aquisição de clientes ou investimento inicial; esses custos aumentam o equilíbrio. Os preços efetivos de infraestrutura devem ser cotados.

Sem folha elegível, o cenário-base usa o Anexo V: com mensalidade de R$ 49,90, DAS de 15,5% e cartão de 4,98%, a contribuição é R$ 39,68 por assinatura e o equilíbrio é **12 assinaturas/mês**. No Anexo III, condicionado ao Fator R, o DAS de 6% gera contribuição de R$ 44,42 e equilíbrio operacional parcial de 11 assinaturas; a folha e os encargos necessários devem ser somados aos custos antes do cálculo completo.

| Assinaturas/mês | Receita bruta | Contribuição após DAS e cartão | Resultado após fixos |
| ---: | ---: | ---: | ---: |
| 10 | R$ 499,00 | R$ 396,80 | -R$ 53,20 |
| 30 | R$ 1.497,00 | R$ 1.190,40 | R$ 740,40 |
| 60 | R$ 2.994,00 | R$ 2.380,80 | R$ 1.930,80 |

Uma carteira de 10 assinaturas no primeiro mês, crescendo duas por mês até 32, soma 252 mensalidades no ano, receita bruta de R$ 12.574,80 e resultado operacional estimado de R$ 4.599,36, antes dos custos omitidos. A meta de R$ 120.000 exigiria cerca de 2.405 mensalidades no ano e não é a projeção-base.

---

## Parte 2 — Formalização Empresarial Simulada e Documentos Societários (Itens 18.2.12 a 18.2.15)

### 25 e 26. Formalização Empresarial Simulada e Estrutura Escolhida

Para viabilizar a comercialização regular da plataforma **PrazoCerto** no modelo *Software as a Service* (SaaS B2B), simulou-se a constituição formal da empresa **PrazoCerto Sistemas Ltda.** no município de **Lavras (MG)**, enquadrada no porte de **Microempresa (ME)** — regime destinado a sociedades empresárias com receita bruta anual igual ou inferior a R$ 360.000,00 (art. 3º, I, da Lei Complementar nº 123/2006).

#### Impedimentos Legais ao Enquadramento como MEI
Embora o Microempreendedor Individual (MEI) ofereça carga tributária reduzida e simplificação burocrática, sua adoção é juridicamente inviável para o **PrazoCerto** por três motivos objetivos:
1. **Vedação à Pluralidade de Sócios:** O MEI é empresário individual e não permite sociedade entre os **4 cofundadores** do projeto (art. 18-A da LC nº 123/2006);
2. **Restrição de Atividade (CNAE):** O rol de ocupações permitidas ao MEI (Anexo XI da Resolução CGSN nº 140/2018) não contempla os códigos CNAE de desenvolvimento e licenciamento de programas de computador (`6203-1/00` e `6202-3/00`);
3. **Teto de Faturamento e Escalabilidade:** O limite anual depende do ano e das regras de início de atividade. O [PLP 25/2026](https://www.camara.leg.br/proposicoesWeb/fichadetramitacao?idProposicao=2602924) trata de programação e desenvolvimento de software no MEI, não do aumento do teto. A [LC 238/2026](https://www2.camara.leg.br/legin/fed/leicom/2026/leicomplementar-238-21-outubro-2026-800071-publicacaooriginal-181678-pl.html) prevê R$ 110.000 em 2027 e R$ 140.000 a partir de 2028, observadas as condições legais. A pluralidade de sócios permanece incompatível com o MEI.

#### Justificativa da Sociedade Empresária Limitada (LTDA)
O tipo societário escolhido é a **Sociedade Empresária Limitada (LTDA)**, regida pelos artigos 1.052 a 1.087 do Código Civil Brasileiro (Lei nº 10.406/2002), por reunir os seguintes atributos:
* **Pluralidade de Sócios e Governança:** Permite formalizar os 4 integrantes ativos no quadro societário com divisão clara de quotas e regras internas de gestão;
* **Proteção Patrimonial:** Separa o patrimônio pessoal dos sócios do patrimônio da empresa, limitando a responsabilidade de cada integrante ao valor de suas quotas após a integralização do capital social;
* **Enquadramento Tributário Favorável:** Permite o enquadramento como Microempresa (ME) e a opção pelo **Simples Nacional** (tributação no Anexo III mediante planejamento do Fator R), reduzindo a carga tributária inicial;
* **Escalabilidade Societária:** Facilita a futura entrada de investidores-anjo, aceleradoras ou novos sócios sem necessidade de transformação imediata do tipo jurídico.

| Critério Analisado | Empresário Individual (EI) | Sociedade Limitada Unipessoal (SLU) | Sociedade Limitada (LTDA) — Escolhida | Sociedade Anônima (S.A.) |
| :--- | :---: | :---: | :---: | :---: |
| **Permite 4 sócios?** | Não (apenas 1 titular) | Não (apenas 1 sócio) | **Sim (pluralidade de sócios)** | Sim |
| **Proteção patrimonial** | Não (risco ilimitado) | Sim (limitada ao capital) | **Sim (limitada ao capital)** | Sim |
| **Adesão ao Simples Nacional** | Sim (se atividade permitida) | Sim | **Sim (enquadramento como ME)** | Não (vedado pela LC 123/2006) |
| **Custo e burocracia inicial** | Baixo | Baixo | **Baixo / Moderado** | Elevado (publicações e governança rígida) |

---

### 27. Quadro Societário e Capital Social Simulado

O capital social inicial simulado da **PrazoCerto Sistemas Ltda.** foi definido em **R$ 4.000,00 (quatro mil reais)**, dividido em **4.000 (quatro mil) quotas** no valor nominal de **R$ 1,00 (um real)** cada, totalmente subscritas e integralizadas em moeda corrente nacional de forma igualitária entre os 4 sócios fundadores:

| Sócio Cofundador | Qualificação Profissional (Simulada) | Quotas Subscritas | Participação (%) | Valor Integralizado (R$) | Liderança Executiva Inicial |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Gabriel Coelho Costa** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Produto & Finanças) |
| **Heitor Ramos Vieira Rocha** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Operações & Mercado) |
| **Lucas Reis Silvino** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Qualidade, UX & Jurídico) |
| **Petter Douglas Rodrigues Araújo** | Brasileiro, Estudante / Desenvolvedor | 1.000 | 25,00% | R$ 1.000,00 | Sócio-Administrador (Arquitetura & Engenharia) |
| **Total** | — | **4.000** | **100,00%** | **R$ 4.000,00** | — |

---

### 28. Objeto Social e Pesquisa de CNAEs

* **Objeto Social:** Desenvolvimento, licenciamento e manutenção de programas de computador não-customizáveis e customizáveis no modelo *Software as a Service* (SaaS) voltados à gestão de estoque, monitoramento preventivo de prazos de validade e prevenção de perdas no comércio varejista; provimento de serviços de informação e hospedagem de dados em nuvem; e suporte técnico em tecnologia da informação.

Conforme pesquisa oficial na Classificação Nacional de Atividades Econômicas (**IBGE / CONCLA**), os códigos de 7 dígitos aplicáveis ao empreendimento são:

| Classificação | Código CNAE | Descrição Oficial (IBGE / CONCLA) | Aplicação na Operação PrazoCerto |
| :--- | :---: | :--- | :--- |
| **Principal** | **`6203-1/00`** | **Desenvolvimento e licenciamento de programas de computador não-customizáveis** | Atividade principal: comercialização da plataforma SaaS padronizada PrazoCerto por assinatura mensal recorrente. |
| **Secundário** | **`6202-3/00`** | Desenvolvimento e licenciamento de programas de computador customizáveis | Adaptações específicas, relatórios personalizados e integrações sob demanda para redes de minimercados. |
| **Secundário** | **`6319-4/00`** | Portais, provedores de conteúdo e outros serviços de informação na internet | Disponibilização do painel web em nuvem e acesso online contínuo aos dados dos estabelecimentos. |
| **Secundário** | **`6209-1/00`** | Suporte técnico, manutenção e outros serviços em tecnologia da informação | Atendimento técnico, implantação assistida e suporte operacional aos lojistas assinantes. |

---

### 29. Fluxo Pesquisado para Abertura da Empresa em Lavras (MG)

O processo simulado de abertura e legalização da **PrazoCerto Sistemas Ltda.** em **Lavras (MG)** segue o fluxo digital integrado da **Redesim (Rede Nacional para a Simplificação do Registro e da Legalização de Empresas e Negócios)** e da **JUCEMG (Junta Comercial do Estado de Minas Gerais)**, estruturado em 8 etapas ordenadas:

1. **Consulta Prévia de Viabilidade (Redesim / JUCEMG e Prefeitura de Lavras):** Verificação eletrônica da disponibilidade do nome empresarial (*PrazoCerto Sistemas Ltda.*) e da compatibilidade do endereço sede (escritório/endereço fiscal em Lavras/MG) com o zoneamento municipal e os CNAEs de software escolhidos;
2. **Coleta Web e Emissão do DBE (Receita Federal):** Preenchimento do Documento Básico de Entrada (DBE) no portal da Redesim informando o Quadro de Sócios e Administradores (QSA), capital social de R$ 4.000,00 e códigos CNAE;
3. **Registro Digital do Contrato Social na JUCEMG:** Protocolo eletrônico do Contrato Social no Portal de Serviços da JUCEMG, recolhimento da taxa estadual (DAE) e assinatura digital dos 4 sócios mediante certificado digital ou conta **`gov.br`** (nível Prata ou Ouro);
4. **Emissão Automática do CNPJ:** Com o deferimento do arquivamento pela JUCEMG, a Receita Federal libera imediatamente o Comprovante de Inscrição e de Situação Cadastral (CNPJ);
5. **Dispensa de Inscrição Estadual (SEF/MG):** Por exercer exclusivamente prestação de serviços de licenciamento de software (incidência de ISS) sem circulação física de mercadorias (ICMS), há dispensa automática de Inscrição Estadual na Secretaria de Estado de Fazenda de Minas Gerais;
6. **Inscrição Municipal e Liberação de NFS-e (Prefeitura de Lavras):** Cadastro mobiliário junto à Secretaria Municipal de Fazenda de Lavras para recolhimento do ISS e habilitação no sistema emissor de Nota Fiscal de Serviços Eletrônica (NFS-e) para faturamento das assinaturas;
7. **Alvará de Funcionamento / Dispensa de Licenciamento (Lei da Liberdade Econômica):** Por atuar exclusivamente com desenvolvimento de software (atividade classificada como **Baixo Risco** pela Resolução CGSIM nº 51/2019 e legislação estadual mineira), a empresa obtém dispensa de vistoria prévia para início imediato das operações;
8. **Opção pelo Simples Nacional e Abertura de Conta Bancária PJ:** Para empresa em início de atividade, manifestar a opção pelo Simples no MAT/Redesim simultaneamente à inscrição no CNPJ, sujeito aos requisitos e deferimento; abrir conta PJ para recebimentos. [Receita Federal](https://www8.receita.fazenda.gov.br/SIMPLESNACIONAL/noticias/NoticiaCompleta.aspx?id=b6a7c2ab-c423-43a3-8253-c498bb49983a)

---

### Anexo Societário A — Contrato Social Acadêmico Simulado (Item 18.2.13)

> **CONTRATO SOCIAL DE CONSTITUIÇÃO DE SOCIEDADE EMPRESÁRIA LIMITADA**  
> **PRAZOCERTO SISTEMAS LTDA.**  
> *(Minuta elaborada exclusivamente para fins acadêmicos — Disciplina GCC137/UFLA — 2026/2)*
>
> **QUALIFICAÇÃO DOS SÓCIOS:**  
> 1. **GABRIEL COELHO COSTA**, brasileiro, solteiro, estudante universitário e desenvolvedor de sistemas, portador do RG nº [00.000.000-0 SSP/MG] e CPF nº [000.000.000-00], residente e domiciliado em Lavras — MG;  
> 2. **HEITOR RAMOS VIEIRA ROCHA**, brasileiro, solteiro, estudante universitário e desenvolvedor de sistemas, portador do RG nº [00.000.000-0 SSP/MG] e CPF nº [000.000.000-00], residente e domiciliado em Lavras — MG;  
> 3. **LUCAS REIS SILVINO**, brasileiro, solteiro, estudante universitário e desenvolvedor de sistemas, portador do RG nº [00.000.000-0 SSP/MG] e CPF nº [000.000.000-00], residente e domiciliado em Lavras — MG;  
> 4. **PETTER DOUGLAS RODRIGUES ARAÚJO**, brasileiro, solteiro, estudante universitário e desenvolvedor de sistemas, portador do RG nº [00.000.000-0 SSP/MG] e CPF nº [000.000.000-00], residente e domiciliado em Lavras — MG.
>
> **CLÁUSULA 1ª — Denominação, Porte e Sede:** A sociedade gira sob o nome empresarial **PRAZOCERTO SISTEMAS LTDA.**, nome fantasia **PrazoCerto**, enquadrada como **Microempresa (ME)**, com sede e foro na cidade de **Lavras, Estado de Minas Gerais**, com prazo de duração indeterminado.
>
> **CLÁUSULA 2ª — Objeto Social:** O objeto social consiste no desenvolvimento e licenciamento de programas de computador não-customizáveis (CNAE `6203-1/00`) e customizáveis (CNAE `6202-3/00`), portais, provedores de conteúdo e serviços de informação na internet (CNAE `6319-4/00`) e suporte técnico e manutenção em tecnologia da informação (CNAE `6209-1/00`).
>
> **CLÁUSULA 3ª — Capital Social e Responsabilidade:** O capital social é de **R$ 4.000,00 (quatro mil reais)**, dividido em **4.000 quotas** de **R$ 1,00** cada, totalmente integralizado em moeda corrente e distribuído igualmente à razão de **1.000 quotas (25% / R$ 1.000,00)** para cada um dos 4 sócios. A responsabilidade de cada sócio é restrita ao valor de suas quotas, respondendo todos solidariamente pela integralização do capital (art. 1.052 do Código Civil).
>
> **CLÁUSULA 4ª — Administração e Representação:** A administração da sociedade cabe aos sócios administradores designados, que a representarão ativa e passivamente, judicial e extrajudicialmente, isoladamente para atos de gestão ordinária e em conjunto de, no mínimo, 2 (dois) administradores para movimentação financeira relevante e contratação de obrigações superiores a R$ 2.000,00, sendo vedado o uso da denominação social em negócios estranhos ao objeto social.
>
> **CLÁUSULA 5ª — Pró-Labore e Distribuição de Lucros:** Os sócios administradores poderão retirar pró-labore mensal fixado de comum acordo. Ao final de cada exercício social (31 de dezembro), será levantado o balanço patrimonial e os lucros líquidos apurados serão distribuídos proporcionalmente às quotas (**25% cada**) ou destinados a reserva de reinvestimento por deliberação majoritária.
>
> **CLÁUSULA 6ª — Sucessão e Continuidade da Sociedade (Art. 1.028 do Código Civil):** Em caso de falecimento, incapacidade superveniente ou retirada de qualquer sócio, **a sociedade não será dissolvida**, continuando suas atividades com os sócios remanescentes. As quotas do sócio falecido ou retirante serão liquidadas com base em balanço patrimonial especial levantado na data do evento e pagas aos herdeiros ou ao retirante em até 12 (doze) parcelas mensais, salvo se os sócios remanescentes optarem por adquirir as quotas ou admitir os sucessores mediante acordo expresso.
>
> **CLÁUSULA 7ª — Propriedade Intelectual e Foro:** Todos os softwares, códigos-fonte, marcas e ativos digitais desenvolvidos para o *PrazoCerto* pertencem exclusivamente à pessoa jurídica da sociedade. Fica eleito o foro da Comarca de Lavras — MG para dirimir quaisquer questões oriundas deste contrato.
>
> *Lavras — MG, Dezembro de 2026. Espaço destinado às assinaturas dos quatro sócios fundadores.*

---

### Anexo Societário B — Acordo de Fundadores Simulado (Item 18.2.14)

> **ACORDO DE FUNDADORES (MEMORANDO DE ENTENDIMENTOS SOCIETÁRIOS)**  
> **PRAZOCERTO SISTEMAS LTDA.**  
> *(Instrumento complementar ao Contrato Social — Disciplina GCC137/UFLA — 2026/2)*
>
> **1. Papéis e Responsabilidades Executivas:**  
> Para assegurar eficiência operacional, cada sócio lidera uma frente específica sem prejuízo da igualdade societária (25% cada):
> * **Gabriel Coelho Costa (Produto & Finanças):** Planejamento financeiro, gestão tributária, precificação e roadmap funcional;
> * **Heitor Ramos Vieira Rocha (Operações, Mercado & Crescimento):** Aquisição de clientes (*Go-to-Market*), relacionamento comercial, suporte e métricas de retenção;
> * **Lucas Reis Silvino (Qualidade, UX & Conformidade Jurídica):** Pesquisa e testes de usabilidade com usuários, interface mobile, governança societária e adequação à LGPD;
> * **Petter Douglas Rodrigues Araújo (Arquitetura & Engenharia):** Infraestrutura cloud, segurança da informação, desenvolvimento back-end/API e banco de dados.
>
> **2. Cláusula de *Cliff* e *Vesting* (Permanência Mínima):**  
> As 1.000 quotas de cada fundador sujeitam-se a um cronograma de aquisição progressiva (*vesting*) de **36 (trinta e seis) meses**, com período de carência (*cliff*) de **12 (doze) meses**:
> * Caso um sócio se desligue voluntariamente ou seja excluído por abandono injustificado antes de completar 12 meses (*cliff*), suas quotas serão transferidas aos sócios remanescentes pelo valor nominal integralizado (R$ 1,00/quota);
> * Após o 12º mês, o fundador consolida **33,33%** de suas quotas, adquirindo os **66,67%** restantes à razão mensal de **1/24 avos** até o 36º mês. Em caso de saída entre o 12º e o 36º mês, mantém as quotas já consolidadas (*vested*) e revende as não consolidadas (*unvested*) aos remanescentes pelo valor nominal.
>
> **3. Direito de Preferência e Critério de Avaliação (*Valuation*):**  
> * **Direito de Preferência:** Qualquer intenção de alienação de quotas consolidadas deverá ser notificada por escrito aos demais sócios, que terão **30 (trinta) dias** de preferência para aquisição proporcional;
> * **Critério de *Valuation*:** Na hipótese de saída amigável após o período de *vesting* ou exercício de compra entre sócios, o valor das quotas será apurado pelo maior critério entre: (i) o **Patrimônio Líquido Contábil** apurado em balanço especial na data do evento; ou (ii) o múltiplo de **2,5x a Receita Recorrente Anual (ARR)** verificada nos últimos 12 meses, descontadas as dívidas líquidas da sociedade.
>
> **4. Não Concorrência e Confidencialidade:**  
> Durante a vigência da sociedade e pelo prazo de **12 (doze) meses** após seu desligamento, nenhum fundador poderá desenvolver, gerir ou prestar consultoria para produto concorrente direto no nicho de gestão de validade para o varejo alimentício, obrigando-se ainda ao sigilo permanente sobre código-fonte, métricas e base de clientes.
>
> **5. Resolução de Impasses (*Deadlock*) e Quóruns:**  
> * Decisões estratégicas exigem aprovação de **maioria simples (3 de 4 sócios)**; decisões estruturais (alteração contratual, venda da empresa ou entrada de investidor) exigem **unanimidade (4 de 4 sócios)**;
> * Em caso de empate persistente (2 a 2) em deliberação estratégica que paralise a operação por mais de 15 dias, os sócios submeterão a questão a um **mediador técnico/empresarial externo** (ex.: mentor de incubadora/Sebrae em Lavras) antes de qualquer medida judicial, ficando eleito o foro da Comarca de Lavras — MG.
>
> *Lavras — MG, Dezembro de 2026. Espaço destinado às assinaturas dos quatro cofundadores.*

---

## Parte 3 — Propriedade Intelectual, Marca, Software e Licenças (Item 18.2.16)

### 30. Marca e Propriedade Intelectual *(Concluído — Petter Douglas)*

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

### 31. Titularidade e Proteção do Software *(Concluído — Petter Douglas)*

O código-fonte, a arquitetura, os algoritmos do motor do "Farol" e a documentação técnica do **PrazoCerto** são protegidos pela **Lei do Software (Lei nº 9.609, de 19 de fevereiro de 1998)** e, subsidiariamente, pela **Lei de Direitos Autorais (Lei nº 9.610/1998)**:

1. **Regime de Direito Autoral e Prazo de Proteção:**
   * No Brasil, programas de computador recebem proteção jurídica de **direito autoral** (e não de patente industrial). A proteção independe de registro prévio, nasce a partir da criação do código-fonte e vigora por **50 (cinquenta) anos** contados de 1º de janeiro do ano subsequente à sua publicação ou criação (art. 2º, § 2º, da Lei nº 9.609/1998), com validade internacional nos 181 países signatários da Convenção de Berna.
2. **Titularidade Compartilhada e Cessão à Sociedade (LTDA):**
   * O software foi concebido e desenvolvido conjuntamente pelos **4 sócios cofundadores** (**Gabriel Coelho Costa, Heitor Ramos Vieira Rocha, Lucas Reis Silvino e Petter Douglas Rodrigues Araújo**), com rastreabilidade integral de autoria comprovada pelo histórico de commits do repositório Git.
   * No ato de constituição da **PrazoCerto Sistemas Ltda.** (e por força do Acordo de Fundadores), os 4 coautores transferem os **direitos patrimoniais de exploração econômica** do software para a pessoa jurídica da sociedade (detendo cada sócio 25% das quotas da empresa), preservados os direitos morais de autoria.
3. **Procedimento de Registro Oficial do Programa de Computador no INPI:**
   * Para garantir **segurança jurídica absoluta contra plágio ou concorrência desleal** e permitir participação futura em editais públicos de fomento (FAPEMIG, Finep, Sebrae), o código-fonte será registrado no sistema **e-Software do INPI**:
     1. Geração do resumo digital criptográfico (**Hash SHA-512**) do pacote contendo os arquivos-fonte (`src/server.js`, `controllers/`, `routes/`, `middlewares/`, `database/` e `frontend/`);
     2. Emissão e pagamento da GRU de registro eletrônico de software;
     3. Declaração de veracidade assinada digitalmente via certificado digital / `gov.br`, resultando na emissão do **Certificado de Registro de Programa de Computador** pelo INPI em até 10 dias.

---

### 32. Licenças e Dependências Tecnológicas *(Concluído — Petter Douglas)*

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

## Parte 4 — Privacidade, LGPD, Segurança e Acessibilidade (Item 18.2.17)

### 33. Inventário de Dados e Análise Inicial de LGPD *(Concluído — Petter Douglas)*

O **PrazoCerto** foi desenvolvido aplicando os princípios de ***Privacy by Design* (Privacidade desde a Concepção)** e **Minimização de Dados** (art. 6º, III, da Lei Geral de Proteção de Dados Pessoais — Lei nº 13.709/2018), coletando exclusivamente o mínimo estritamente necessário para autenticar o estabelecimento e operar o controle de validade:

#### 33.1. Inventário de Dados Pessoais e Empresariais Tratados

| Tabela / Campo no MySQL | Tipo de Dado | Titular / Natureza | Finalidade Específica do Tratamento | Base Legal (Art. 7º da LGPD) | Armazenamento e Proteção Técnica |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `estabelecimentos.nome_estabelecimento` | Dado cadastral empresarial | Pessoa Jurídica (Loja) | Identificar a loja no painel e isolar seus lotes | Execução de contrato (Art. 7º, V) | Texto (`VARCHAR(120)`) isolado por `id` |
| `estabelecimentos.nome_responsavel` | **Dado Pessoal Comum** | Gestor / Lojista (PF) | Identificar o responsável pela conta do estabelecimento | Execução de contrato (Art. 7º, V) | Texto (`VARCHAR(100)`), acesso restrito via JWT |
| `estabelecimentos.email` | **Dado Pessoal Comum** | Gestor / Lojista (PF) | Credencial única de login e canal de contato da conta | Execução de contrato (Art. 7º, V) | Texto (`VARCHAR(120) UNIQUE`), não exposto publicamente |
| `estabelecimentos.senha_hash` | **Credencial de Segurança** | Gestor / Lojista (PF) | Autenticação segura do usuário no sistema | Execução de contrato e Prevenção à fraude (Art. 7º, V e Art. 11, II, g) | **Hash irreversível `bcryptjs` (custo/salt 10)**. A senha em texto puro **jamais** é gravada |
| `estabelecimentos.dias_antecedencia_alerta` | Parâmetro operacional | Pessoa Jurídica (Loja) | Configurar o gatilho do Farol Amarelo (padrão: 7 dias) | Execução de contrato (Art. 7º, V) | Inteiro (`INT DEFAULT 7`) |
| `produtos_lotes.*` (`nome`, `lote`, `data_validade`, `quantidade`, `status`) | Dados operacionais de estoque | Mercadorias (Não pessoal) | Cálculo do Farol e registro de baixas por promoção/descarte | Não aplicável (dado não pessoal) | Isolado por chave estrangeira `estabelecimento_id` |

#### 33.2. Conformidade com os Direitos dos Titulares (Art. 18 da LGPD)
* **Ausência de Dados Pessoais Sensíveis:** O sistema **não coleta** dados sensíveis (art. 5º, II, da LGPD — origem racial, convicção religiosa, saúde, biometria) nem coleta CPF, endereço residencial ou dados de cartões de crédito no MVP.
* **Eliminação e Portabilidade (`ON DELETE CASCADE`):** A estrutura do banco MySQL implementa a cláusula `FOREIGN KEY (estabelecimento_id) REFERENCES estabelecimentos(id) ON DELETE CASCADE`, garantindo que, caso o titular solicite o encerramento e exclusão de sua conta (art. 18, VI, da LGPD), todos os registros vinculados sejam eliminados de forma íntegra e imediata.

#### 33.3. Documento Simulado — Termo de Uso e Política de Privacidade (LGPD)

> **TERMO DE USO E POLÍTICA DE PRIVACIDADE — PLATAFORMA PRAZOCERTO**  
> *Controladora:* **PrazoCerto Sistemas Ltda.** (Sede simulada: Lavras/MG).  
> **1. Dados Coletados e Finalidade:** Para criação e uso da conta, coletamos exclusivamente: (i) Nome do Estabelecimento, (ii) Nome do Responsável, (iii) E-mail de login e (iv) Senha de acesso (armazenada exclusivamente como *hash* criptográfico irreversível `bcrypt`). Os dados de lotes cadastrados destinam-se unicamente ao cálculo de alertas de vencimento ("Farol") do próprio estabelecimento.  
> **2. Compartilhamento e Isolamento:** A PrazoCerto Sistemas Ltda. não vende, aluga ou compartilha dados pessoais ou informações de estoque com terceiros. Cada estabelecimento possui ambiente lógico isolado por token autenticado.  
> **3. Direitos do Titular (Art. 18 da LGPD):** O responsável pode solicitar a qualquer momento o acesso, a correção ou a exclusão definitiva de sua conta e de todos os lotes vinculados.

---

### 40. Privacidade, Segurança, Acessibilidade e Ética *(Concluído — Petter Douglas)*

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

## Parte 5 — Simulação Financeira, Tributária, Comercial e Go-to-Market (Item 18.2.18)

### 34. Pesquisa Tributária e Cenários Financeiros

O Simples Nacional é a referência, observados requisitos e atividade efetivamente exercida. Para serviços de software sujeitos ao Fator R, folha e encargos elegíveis divididos pela receita bruta dos 12 meses anteriores determinam o anexo: pelo menos 28% leva ao III; abaixo disso, ao V. Para início de atividade há regras próprias. [Receita Federal](https://www8.receita.fazenda.gov.br/SimplesNacional/Arquivos/manual/perguntaosn.pdf#page=59)

Folha elegível de R$ 38.904 e receita de R$ 120.000 resultam em 32,42%. Na primeira faixa, as alíquotas nominais são 6% no III e 15,5% no V; outras faixas exigem alíquota efetiva. Sobre R$ 10.000 mensais, a diferença tributária bruta seria R$ 950/mês, antes de custos adicionais de folha. Pró-labore exige orçamento e remunera trabalho; distribuição de lucros não compõe a folha do fator. O ISS integra o DAS na situação ordinária, observadas exceções e retenções. Lucro Presumido e Lucro Real requerem análise específica de bases, encargos e obrigações. [Simples Nacional](https://www8.receita.fazenda.gov.br/SimplesNacional/Documentos/Pagina.aspx?id=3)

---

### 35. Precificação e Modelo de Cobrança

O Gratuito permite até 50 lotes ativos por estabelecimento, com cadastro, farol e antecedência configurável. O Pro tem preço proposto de **R$ 49,90/mês** e previsão de remover o teto e oferecer múltiplos usuários e relatórios financeiros. O código possui campo de plano e limite gratuito; contratação, mudança de plano, pagamento, múltiplos usuários e relatórios financeiros ainda precisam ser desenvolvidos. O preço e a disposição a pagar devem ser testados com clientes reais. Para cobrir a mensalidade, o cliente precisaria obter R$ 49,90 de contribuição adicional, considerada a margem após custos e descontos.

---

### 36. Simulação da Primeira Operação Comercial

Para uma mensalidade de R$ 49,90, a operação prevê emissão de NFS-e pelo prestador e pagamento por cartão. Sem folha elegível, na primeira faixa do Anexo V, DAS de 15,5% representa R$ 7,73; cartão a 4,98% representa R$ 2,49. A contribuição é **R$ 39,68 por assinatura**, ou aproximadamente 79,52%, antes de custos fixos. Para dez mensalidades: receita de R$ 499,00, DAS de R$ 77,30, taxas de R$ 24,90 e contribuição de R$ 396,80. Após R$ 450 de custos fixos, o resultado é -R$ 53,20. A [tarifa de referência](https://www.mercadopago.com.br/blog/links-pagamento-o-que-sao-vantagens) é para cartão à vista com recebimento imediato e pode variar. Não há integração de cobrança nem emissão fiscal no MVP.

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