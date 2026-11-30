# 📁 Dossiê de Formalização Empresarial, Viabilidade e Governança (Entrega 5)

> **Empreendimento:** PrazoCerto Sistemas Ltda. — Controle Inteligente de Validade para o Pequeno Varejo  
> **Disciplina:** Empreendedorismo em Sistemas de Informação (GCC137 — 2026/2) — UFLA  
> **Professor:** Johnatan Oliveira  
> **Integrantes Ativos (4 sócios):** Gabriel Coelho Costa, Heitor Ramos Vieira Rocha, Lucas Reis Silvino e Petter Douglas Rodrigues Araújo  
> **Referência no Edital:** Seção 18.2 (Itens 11 a 18 do Pacote Final) e Seção 19 (Tópicos 21 a 40)

---

## Parte 1 — Análise de Viabilidade do Empreendimento (Item 18.2.11)

### 21. Viabilidade Mercadológica
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Demonstrar que existe demanda real e recorrente no pequeno varejo alimentício com base nos dados coletados nas entrevistas semiestruturadas e questionários da Entrega 2, além do espaço de mercado deixado pelos ERPs tradicionais.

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
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Explicar como a equipe de 4 sócios manterá a operação do SaaS no dia a dia (onboarding self-service simples, suporte enxuto via WhatsApp, monitoramento e evolução da plataforma).

---

### 24. Viabilidade Financeira Inicial
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Apresentar estimativa de custos fixos mensais (hospedagem cloud, banco de dados MySQL, domínio, contador), projeção de receitas e cálculo do Ponto de Equilíbrio (*Break-even* — quantos assinantes do Plano Pro cobrem o custo mensal da operação).

---

## Parte 2 — Formalização Empresarial Simulada e Documentos Societários (Itens 18.2.12 a 18.2.15)

### 25 e 26. Formalização Empresarial Simulada e Estrutura Escolhida
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Justificar a escolha pela **Sociedade Limitada (LTDA)** enquadrada no porte de **Microempresa (ME)** — comparando com EI, SLU e S.A., e explicando por que o MEI não permite sociedade entre 4 sócios nem contempla CNAEs de desenvolvimento/licenciamento de software (incluindo menção ao PLP 25/2026). *(Dica: consultar o arquivo `Plano_Formalizacao_PrazoCerto.pdf` já gerado nesta pasta).*

---

### 27. Quadro Societário e Capital Social Simulado
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Tabela com os **4 sócios** (Gabriel Coelho Costa, Heitor Ramos Vieira Rocha, Lucas Reis Silvino e Petter Douglas Rodrigues Araújo), participação igualitária de **25% das quotas sociais para cada um** e capital social inicial simulado (ex.: R$ 4.000,00 dividido em 4.000 quotas de R$ 1,00).

---

### 28. Objeto Social e Pesquisa de CNAEs
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Redação do objeto social da *PrazoCerto Sistemas Ltda.* e detalhamento do **CNAE Principal `6203-1/00`** (*Desenvolvimento e licenciamento de programas de computador não-customizáveis*) e dos **CNAEs Secundários** (`6202-3/00`, `6319-4/00` e `6209-1/00`).

---

### 29. Fluxo Pesquisado para Abertura da Empresa em Lavras (MG)
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Passo a passo ordenado das 8 etapas de abertura via Redesim, JUCEMG, Receita Federal (CNPJ) e Prefeitura Municipal de Lavras (Inscrição Municipal/ISS, NFS-e e Alvará/Dispensa de Baixo Risco).

---

### Anexo Societário A — Contrato Social Acadêmico Simulado (Item 18.2.13)
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Minuta do Contrato Social da **PrazoCerto Sistemas Ltda.** contendo qualificação dos 4 sócios, sede em Lavras/MG, objeto social (CNAEs), capital social (R$ 4.000,00 — 25% cada), cláusula de administração, distribuição de lucros e cláusula de sucessão/continuidade (art. 1.028 do Código Civil).

---

### Anexo Societário B — Acordo de Fundadores Simulado (Item 18.2.14)
> **[PREENCHER — Responsável: Lucas Reis]**  
> *O que inserir aqui:* Regras internas entre os 4 cofundadores: papéis e responsabilidades de cada sócio, cláusula de *vesting* / permanência mínima, direito de preferência na venda de quotas, critério de avaliação (*valuation*), não-concorrência e resolução de impasses.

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
   * Termos isolados como *"Prazo"* ou *"Certo"* são de uso comum, mas a expressão composta **"PrazoCerto"** aplicada especificamente a software de monitoramento preventivo de validade no pequeno varejo alimentício apresenta **distintividade suficiente** nas Classes 09 e 42 (não se confundindo com marcas de serviços financeiros ou jurídicos em outras classes, pelo **Princípio da Especialidade**).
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

## Parte 5 — Simulação Financeira, Tributária, Comercial e Go-to-Market (Item 18.2.18)

### 34. Pesquisa Tributária e Cenários Financeiros
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Enquadramento no **Simples Nacional**, cálculo do **Fator R** ($\ge 28\% \rightarrow$ **Anexo III com alíquota de 6,0%** vs. $< 28\% \rightarrow$ Anexo V com 15,5%), discussão estratégica do pró-labore e incidência de ISS municipal. *(Dica: consultar a Seção 5 do `Plano_Formalizacao_PrazoCerto.pdf`).*

---

### 35. Precificação e Modelo de Cobrança
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Estrutura do modelo *Freemium*: **Plano Gratuito** (até 50 lotes ativos para validação e aquisição sem barreira) e **Plano Pro** (assinatura mensal recorrente — ex.: R$ 49,90/mês com lotes ilimitados, múltiplos usuários e relatórios de perdas evitadas).

---

### 36. Simulação da Primeira Operação Comercial
> **[PREENCHER — Responsável: Gabriel Coelho]**  
> *O que inserir aqui:* Simulação passo a passo da primeira venda de assinatura do Plano Pro: valor bruto faturado, emissão da Nota Fiscal de Serviços Eletrônica (NFS-e) na Prefeitura de Lavras, desconto do tributo (6,0% no Anexo III do Simples Nacional), taxa do meio de pagamento (PIX/cartão) e margem líquida resultante.

---

### 37. Estratégia Inicial de Entrada no Mercado (Go-to-Market)
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Plano de aquisição dos primeiros 10 a 20 estabelecimentos em Lavras e região (visita presencial a mercearias e padarias de bairro com demonstração ao vivo no celular, onboarding no Plano Gratuito e parceria com associações comerciais locais).

---

### 38. Métricas do Negócio
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Indicadores acompanhados pela startup: CAC (Custo de Aquisição de Cliente), LTV (Lifetime Value), Churn Rate (Taxa de Cancelamento), Taxa de Conversão Gratuito $\rightarrow$ Pro e volume financeiro de perdas evitadas pelos lojistas.

---

### 39. Riscos e Limitações
> **[PREENCHER — Responsável: Heitor Vieira]**  
> *O que inserir aqui:* Matriz de riscos técnicos, operacionais e mercadológicos (ex.: resistência ou esquecimento do lojista em cadastrar novos lotes manualmente) e respectivas estratégias de mitigação.
