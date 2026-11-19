

# TEMPLATE DE PROJETO III

## Ações de Extensão + Produto Educacional + Solução + Plano de Negócios

**Instituição:** IFPR Campus Pinhais

**Curso:** Tecnologia em Gestão da TI

**Semestre:** 2026/2

---

# 1. INFORMAÇÕES DO PROJETO

| Campo | Detalhamento |
| --- | --- |
| **Nome do Projeto** | ACHOU! — Plataforma Digital Georreferenciada voltada à Economia de Proximidade |
| **Equipe** | Mary Ana Carvalhais Carneiro e Yedda Maria Carvalhais |
| **Professores Orientadores** | Lauriana Paludo e Fabricio Cerutti |
| **Comunidade/Público-Alvo** | Microempreendedores, prestadores de serviços, entidades coletivas (associações, cooperativas, centros comerciais) e moradores, trabalhadores e estudantes do Arranjo Produtivo Local (APL) de Pinhais - PR |
| **Data de Início** | Agosto/2025 (Semestre 2025/2 — Fase 1) |
| **Data de Conclusão Prevista** | Dezembro/2026 (Semestre 2026/2 — V WIPEX 2026) |
| **Principais Palavras-chave** | Economia de Proximidade, Comércio Figital, Hiperlocalismo, Inclusão Digital, Geolocalização |
| **ODS Relacionado(s)** | ODS 8 (Trabalho Decente e Crescimento Econômico), ODS 9 (Indústria, Inovação e Infraestrutura), ODS 10 (Redução das Desigualdades) e ODS 11 (Cidades e Comunidades Sustentáveis) |

---

# 2. PROBLEMA (Contexto de Extensão)

## 2.1 Contexto e Comunidade

O município de Pinhais (PR) abriga um dinâmico Arranjo Produtivo Local (APL) composto por mais de 25.000 empresas ativas, com forte predominância de micro e pequenas empresas e cerca de 15.000 Microempreendedores Individuais (MEIs). Embora o padrão atual de consumo valorize as lojas de bairro e a jornada híbrida (física e digital), os empreendedores locais enfrentam barreiras de baixo letramento digital, restrição orçamentária e pouca disponibilidade de tempo para gerenciar canais digitais complexos.

## 2.2 O Problema Identificado

O comércio de bairro e os prestadores de serviços locais sofrem com a **invisibilidade digital**. As soluções de mercado existentes (marketplaces tradicionais, aplicativos de entrega e software houses) cobram altas taxas por transação ou custos elevados de desenvolvimento e manutenção, além de exigirem gestão duplicada de estoques e operações, o que afasta o pequeno empreendedor.

## 2.3 Evidências/Dados

* **Dados do Sebrae:** Vendas intermediadas por ferramentas digitais representam mais de **40% do faturamento** dos pequenos negócios.
* **Perfil de Inclusão Tecnológica (DataSebrae/Exame):** Aproximadamente **30% dos pequenos negócios** ainda não digitalizaram seu modelo de negócio, perdendo metade de seu potencial de faturamento por falta de infraestrutura e vitrines digitais adequadas.
* **Mercado Local (IBGE/Sebrae):** Mais de 25.000 empresas ativas em Pinhais (~15.000 MEIs) com alto índice de imaturidade digital.

---

# 3. SOLUÇÃO (Produto/Modelo/Processo)

## 3.1 Nome e Descrição do Produto

**ACHOU!:** Plataforma tecnológica hiperlocal voltada para a economia de proximidade que promove a convergência entre o ambiente físico e o digital (*comércio figital*), conectando moradores, trabalhadores e estudantes aos microempreendedores e prestadores de serviços de Pinhais em um raio de 500 m a 8 km, sem intermediários financeiros ou complexidade operacional.

## 3.2 Características Principais

1. **Ausência de Comissões:** Operação com previsibilidade de custos fixos e isenção de taxas sobre vendas.
2. **Conexão Direta:** Contato imediato entre cliente e lojista (via WhatsApp/canal direto) e rota no mapa, sem retenção de fluxo ou controle de precificação.
3. **Baixa Barreira de Entrada:** Cadastro simplificado que promove a inclusão digital de empreendedores com variados níveis de maturidade tecnológica.
4. **Simplicidade Operacional:** Integração natural à rotina do lojista, eliminando a duplicação de canais e estoques.
5. **Busca Flexível e Segurança:** Pesquisa georreferenciada (500 m a 8 km), sistema de favoritos, denúncias e moderação administrativa de anúncios.

## 3.3 Diferenciais

Diferente de marketplaces tradicionais e desenvolvimento customizado (que custam entre R$ 8 mil e R$ 30 mil+ com mensalidades de R$ 300 a R$ 1.200), o **ACHOU!** opera em **React Native Web** (dispensando instalação de APK), possui arquitetura otimizada de custo operacional reduzido (Geohashing + fórmula de Haversine para contenção de leituras no Firebase Firestore, otimização de imagens via Cloudinary e hospedagem Edge via Cloudflare Pages) e oferece **fricção zero**, funcionando como extensão natural da loja física.

---

# 4. PILOTO E RESULTADOS

## 4.1 Como foi Testado?

O projeto foi validado em ciclos iterativos ao longo de três fases:

* **Fase 1 (2025.2 — Piloto com a Comunidade):** Testado por empreendedores locais e participantes do evento WIPEX 2025 para coleta de impressões qualificadas.
* **Fase 2 (2026.1 — MVP e Testes de Aceite de Usuário / UAT):** Painel Comunitário de Validação com cidadãos de Pinhais e usuários externos, utilizando metodologia de Testes de Caixa Preta ao longo do semestre.
* **Fase 3 (Revisão e Planejamento):** Pesquisas de mercado, validação de percepção de valor e escuta ativa da comunidade (incluindo a Associação dos Moradores do Jardim Graciosa).

## 4.2 Resultados, Produto Educacional e Aprendizados

* **Resultados do Piloto:** Homologação do fluxo de governança, moderação e denúncias; validação de acessibilidade para usuários com baixo letramento digital ao eliminar a necessidade de instalar aplicativos.
* **Produtos Educacionais Gerados:**
1. *Tutorial 1 — Guia para Padronização de Registros e Gerenciamento de Backlog:* Criação de issues estruturadas em quadro Kanban no GitHub para auditoria de sprints.
2. *Tutorial 2 — Guia de Deploy: Expo Web – Cloudflare Pages via GitHub Actions:* Passo a passo de integração e entrega contínua (CI/CD) com injeção segura de variáveis de ambiente.
3. *Minicurso / Apostila — PORTFOLIO-4.0:* Introdução à organização de projetos, versionamento e visibilidade acadêmica/profissional com GitHub.



## 4.3 Ajustes Realizados

* **Segurança e Governança:** Implementação de pipeline de moderação de anúncios e controle de acesso baseado em papéis (RBAC) para evitar conteúdos impróprios.
* **Mudança Arquitetural:** Migração de aplicativo nativo (devido ao receio de instalar APKs e restrições no iOS) para **React Native Web**, hospedado na **Cloudflare Pages** (resolvendo erros 404 de roteamento SPA encontrados anteriormente no GitHub Pages).
* **Usabilidade e Navegação:** Aprimoramento da interface web e refinamento do roteamento (correção do comportamento do botão "voltar").

---

# 5. MODELO DE NEGÓCIO

## 5.1 Modelo Canvas Simplificado

| PROBLEMA | SOLUÇÃO | VALOR |
| --- | --- | --- |
| **O que falta?** | **Como resolvemos?** | **Qual é o benefício?** |
| Falta de visibilidade digital e de alternativas viáveis para pequenos empreendedores locais, dado que as plataformas atuais impõem altas taxas sobre vendas e complexidade operacional. | Plataforma tecnológica hiperlocal voltada à economia de proximidade (comércio figital), conectando oferta e demanda local sem interferência financeira ou operacional. | Convergência entre físico e digital, inclusão digital simplificada, isenção de taxas por transação, autonomia do lojista e fortalecimento da economia local de Pinhais. |

## 5.2 Como Ganhar Dinheiro?

Modelo híbrido de monetização escalável:

* **Modelo Freemium (Anunciantes Individuais):** Acesso gratuito às funcionalidades básicas de divulgação, com opção de assinatura Premium no valor de **R$ 29,90/mês** (contrato anual) para recursos avançados.
* **Licenciamento SaaS B2B (Entidades Coletivas):** Taxa única de setup/implantação de **R$ 2.000,00** + mensalidade recorrente de **R$ 1.500,00/mês** (contratos anuais) para associações comerciais, cooperativas e centros comerciais integrarem seus associados.

---

# 6. VIABILIDADE FINANCEIRA

## 6.1 Investimento Necessário

*(Nota: A arquitetura técnica foi desenhada com ferramentas em nuvem otimizadas — Firebase, Cloudinary, GitHub Actions e Cloudflare Pages — mantendo custos operacionais enxutos, enquanto o capital inicial contempla estruturação legal, equipamentos e capital de giro).*

| Item | Valor | Descrição |
| --- | --- | --- |
| **Desenvolvimento e Setup** | R$ 23.735,00 *(Capital Inicial Total)* | Aquisição de equipamentos, ferramentas, despesas de abertura da empresa (LTDA/alvará), conformidade legal (LGPD) e capital de giro inicial. |
| **Infraestrutura** | Otimizada (Nível Free/Escalável) | Hospedagem Edge CDN (Cloudflare Pages), banco NoSQL (Firebase Firestore com Geohashing) e API Cloudinary. |
| **Suporte / Ponto de Equilíbrio** | R$ 7.561,00 / mês | Faturamento mensal mínimo para cobrir 100% dos custos fixos operacionais e pró-labores (atingido com **5 grupos B2B ativos**). |
| **INVESTIMENTO INICIAL TOTAL** | **R$ 23.735,00** | **Montante total para abertura e estruturação do negócio** |

## 6.2 Projeção de Receita (3 Anos)

*(Projeção baseada na evolução gradual partindo de 1 grupo B2B + 50 assinantes Premium no início até atingir 30 grupos B2B + 150 assinantes Premium no Ano 3).*

| Ano | Quantidade Estimada | Preço Unitário (Referência) | Receita Total Projetada |
| --- | --- | --- | --- |
| **Ano 1** | Evolução até 15 grupos B2B + 50 assinantes Premium | B2B: R$ 2.000 (setup) + R$ 1.500/mês<br>

<br>Premium: R$ 29,90/mês | **R$ 44.250,00** *(Margem Líq.: 38,79%)* |
| **Ano 2** | Expansão até 30 grupos B2B + base Premium | B2B: R$ 1.500/mês (recorrência) + novos setups<br>

<br>Premium: R$ 29,90/mês | **R$ 118.470,00** *(Margem Líq.: 66,94%)* |
| **Ano 3** | Consolidação de 30 grupos B2B + 150 assinantes Premium | B2B: R$ 1.500/mês<br>

<br>Premium: R$ 29,90/mês | **R$ 143.940,00** *(Margem Líq.: 69,11%)* |

**Indicadores-Chave de Viabilidade (Scorecard):**

* **ROI (Eficiência do Capital):** 72,33% ao ano (~R$ 72 de retorno anual para cada R$ 100 investidos).
* **Payback Simples:** 5º Mês.
* **Ponto de Equilíbrio Operacional:** 5 Grupos B2B ativos (ou R$ 7.561,00/mês).

---

# 7. IMPACTO DE EXTENSÃO

## 7.1 Beneficiários Diretos

* Microempreendedores e prestadores de serviços locais do APL de Pinhais (potencial de alcance em um universo de +25.000 empresas ativas e ~15.000 MEIs).
* Entidades coletivas locais (associações de moradores, associações comerciais e cooperativas, como a Associação dos Moradores do Jardim Graciosa).
* Equipes de software, desenvolvedores front-end e estudantes de TI beneficiados pelos 3 Produtos Educacionais (tutoriais e apostila *PORTFOLIO-4.0*).

## 7.2 Beneficiários Indiretos

* Moradores, trabalhadores e estudantes que transitam por Pinhais e passam a encontrar produtos e serviços de proximidade com facilidade.
* Famílias dos microempreendedores locais, beneficiadas pelo aumento da geração de renda e autonomia financeira.
* Comunidade acadêmica, instituições de ensino e mercado de trabalho de tecnologia, impactados pela capacitação técnica e portfólios estruturados pelos estudantes.

## 7.3 Métricas de Impacto

* **Adoção e Inclusão Digital de Negócios Locais:** Número de empreendedores individuais cadastrados (meta inicial de 1.000 usuários ativos e 50 assinantes Premium no Ano 1) e grupos B2B integrados (meta de 15 grupos no Ano 1 e 30 no Ano 2).
* **Conexões Locais Geradas:** Volume de buscas georreferenciadas (500 m a 8 km) e cliques em contato direto/rotas realizados pelos consumidores na plataforma.
* **Alcance Educacional e Técnico:** Número de downloads, acessos e aplicações práticas dos tutoriais de Kanban/CI-CD e da apostila *PORTFOLIO-4.0* por estudantes e equipes de TI.

---

# 8. PRÓXIMOS PASSOS

## 8.1 Curto Prazo (0–3 meses) — Foco: Conformidade e Estruturação

1. Realizar o registro jurídico da empresa (LTDA) e obter o alvará municipal de funcionamento em Pinhais.
2. Elaborar os Contratos de Licença SaaS B2B para entidades coletivas.
3. Revisar e publicar os Termos de Uso e a Política de Privacidade em conformidade com a LGPD.

## 8.2 Médio Prazo (3–12 meses) — Foco: Tração e Consolidação

1. Captar e integrar os primeiros grupos B2B (meta do Ano 1: **15 grupos B2B** ativos).
2. Converter **50 assinantes Premium** (equivalente a 5% da base inicial planejada de 1.000 usuários ativos).
3. Atingir o ponto de equilíbrio operacional (5 grupos B2B) e o *payback* do investimento inicial no 5º mês de operação.

## 8.3 Longo Prazo (1–3 anos) — Foco: Escalonamento Regional

1. Dobrar a base corporativa no Ano 2, atingindo **30 grupos B2B** ativos.
2. Alcançar **150 assinantes Premium** (conversão de 5% sobre uma base expandida de 6.000 usuários) e receita anual de R$ 143.940,00 no Ano 3.
3. Expandir a capacidade operacional e replicar a arquitetura validada para outros municípios da Região Metropolitana de Curitiba.

---

# 9. CHECKLIST DE APRESENTAÇÃO

* [x] **Todas as seções deste template preenchidas** (Dados extraídos da apresentação oficial V WIPEX 2026 e documentação técnica).
* [x] **Dados reais (pesquisa, validação, piloto)** (Sebrae, CNDL, IBGE, DataSebrae, Testes UAT e pilotos de 2025.2/2026.1 incluídos).
* [x] **Projeção financeira clara e realista** (Investimento de R$ 23.735,00, Payback no 5º mês, ROI de 72,33% a.a. e projeção de 3 anos detalhada).
* [x] **Conexão com ODS destacada** (ODS 8, 9, 10 e 11 alinhados aos Direitos Humanos).
* [x] **Próximos passos bem definidos** (Horizontes de curto, médio e longo prazo estruturados).
* [ ] **Roteiro escrito e ensaiado (>20 minutos)** *(Validar com a equipe antes da banca)*.
* [ ] **Imagens de alta qualidade do protótipo/comunidade** *(Disponíveis nos slides da apresentação)*.
* [ ] **Depoimento de usuário (áudio/vídeo 20-30 seg)** *(Inserir ou deixar pronto para exibição na banca)*.
* [ ] **Slide completo e Demo funcionando** *(Links do ACHOU! Web, Produtos Educacionais e Repositórios prontos no slide final)*.