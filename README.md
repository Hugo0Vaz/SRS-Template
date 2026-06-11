# Especificação de Requisitos de Software em Markdown (MSRS)

Um template moderno e prático de **Especificação de Requisitos de Software (SRS)** em markdown, alinhado com a **IEEE 830** e a **ISO/IEC/IEEE 29148:2011/2017**. Enfatiza requisitos verificáveis, rastreabilidade, atributos de qualidade e separação clara entre "o quê" (requisitos) e "como" (design)—deixando este último para artefatos complementares como o [Markdown Software Design Description (MSDD)](https://github.com/jam01/SDD-Template).

Este template de SRS **baseia-se em padrões formais**, com a organização e linguagem dos requisitos não funcionais fundamentadas na taxonomia de requisitos não funcionais de van Lamsweerde (Requirements Engineering), e **incorpora requisitos modernos de componentes de software**—entrega contínua, observabilidade e IA/ML.

Projetado para ser:
- Legível, amigável para desenvolvedores e interpretável por IA
- Abrangente com estruturação intuitiva—focado nas necessidades essenciais do projeto, com objetivos de seção claros, padrões sensatos e pontos de extensibilidade para que as seções possam ser preenchidas, ignoradas ou removidas

## Destaques

- **Alinhado com padrões:** IEEE 830, ISO/IEC/IEEE 29148
- **Estrutura abrangente** com padrões de requisitos claros e testáveis
- Seções dedicadas para Qualidade de Serviço, Conformidade e IA/ML
- **Orientações, dicas e checklists integrados** para cada seção
- **Pronto para rastreabilidade** com esquema de IDs de requisitos e matriz de verificação
- Adequado para contextos regulados e corporativos

## Quem Deve Usar

- **Gerentes de produto e analistas de negócio** definindo escopo e resultados
- **Arquitetos e engenheiros** projetando soluções a partir de requisitos estáveis
- **Equipes de QA e SRE** planejando verificação e SLAs/SLOs
- **Equipes de segurança, conformidade e governança de dados**

## Início Rápido

1. Copie o arquivo de template para o seu repositório (ex.: `docs/srs.md`).
2. Preencha os metadados (versão, autor, organização, data).
3. Complete a Seção 1 para estabelecer contexto, glossário, referências e convenções.
4. Elabore a Seção 2 com o contexto e restrições do produto antes de escrever requisitos detalhados.
5. Capture requisitos testáveis na Seção 3 com IDs únicos e critérios de aceitação.
6. Defina a verificação na Seção 4 e mantenha a matriz de rastreabilidade.
7. Mantenha o histórico de revisões atualizado e alinhado com os releases do seu VCS.

## Estrutura do Template (Visão Geral)

1. Introdução: Propósito, escopo, glossário, referências e convenções do documento
2. Visão Geral do Produto: Contexto, funções, restrições, usuários, premissas, alocação
3. Requisitos:
    - Interfaces Externas (IU, hardware, software)
    - Requisitos Funcionais (comportamentos externamente observáveis)
    - Qualidade de Serviço (desempenho, segurança, confiabilidade, disponibilidade, observabilidade)
    - Conformidade (obrigações regulatórias/contratuais)
    - Restrições de Design e Implementação (instalação, build/entrega, distribuição, manutenibilidade, reusabilidade, portabilidade, custo, prazos, POCs, gestão de mudanças)
    - IA/ML (especificações de modelo, gestão de dados, guardrails, ética, human-in-the-loop, ciclo de vida)
4. Verificação: Métodos, ambientes, artefatos e rastreabilidade
5. Apêndices: Materiais de apoio não normativos

## Fluxos de Trabalho

* [srs-template.md](srs-template.md) — SRS guiado com explicações e dicas.
* [srs-template-bare.md](srs-template-bare.md) — Estrutura SRS mínima.
* [req-template.md](req-template.md) — Template de requisito guiado com orientações e dicas para SRS não monolítico.
* [req-template-bare.md](req-template-bare.md) — Template de requisito mínimo para SRS não monolítico.

#### Documento único (one-shot)

  * Preencha `srs-template.md`.
  * Exporte para PDF/HTML (ex.: pandoc) e compartilhe.

#### SRS de longa duração no VCS
  * Mantenha `srs-template.md` como `docs/srs.md`.
  * Adicione/modifique requisitos incrementalmente.
  * Exporte nos releases para as partes interessadas.
  * Trate `docs/srs.md` como a fonte da verdade.
  * Mantenha os templates disponíveis no repositório para padronizar linguagem e estrutura.
  * Forneça os templates guiados de SRS e requisitos como contexto para um LLM.

#### Arquivos separados (inspirado no MADR)

  * Mantenha um SRS mais arquivos de requisitos separados em `docs/requirements/`.
  * Use `req-template.md` ou `req-template-bare.md` para cada requisito (um arquivo por REQ).
  * Vincule cada requisito ao SRS (índice da Seção 3).
  * Acompanhe os vínculos de verificação na Seção 4 do SRS.

#### Somente requisitos (estilo MADR)

  * Gerencie `docs/requirements/*.md` sem um SRS monolítico.
  * Gere um índice simples ou SRS consolidado conforme necessário.

## Sobre Engenharia de Requisitos

#### Sobreposições Entre Requisitos Funcionais e Não Funcionais

Na prática, a linha entre requisitos funcionais e não funcionais raramente é nítida. Muitos requisitos naturalmente abrangem ambos os domínios. Por exemplo, um sinal de injeção de segurança em um sistema de usina nuclear é tanto funcional—define quando o sinal deve ser ativado—quanto não funcional, pois impõe uma restrição de segurança. O mesmo se aplica a funcionalidades como triagem de chamadas ou gestão de firewall, que fornecem funcionalidades específicas ao mesmo tempo que garantem privacidade e segurança. Categorias frequentemente se sobrepõem; um requisito de disponibilidade, por exemplo, contribui tanto para a confiabilidade quanto para a segurança do sistema.

#### Por Que as Taxonomias de Requisitos Ainda Importam

Mesmo com essas sobreposições, manter uma taxonomia de requisitos adiciona estrutura e clareza ao processo de engenharia de requisitos (RE). A categorização ajuda as equipes a articular não apenas o que um sistema deve fazer, mas também quão bem e sob quais restrições ele deve operar. Requisitos funcionais tipicamente descrevem comportamentos concretos do sistema, enquanto os não funcionais definem qualidades que atravessam as funcionalidades—como usabilidade, desempenho ou confidencialidade. Essa distinção também apoia análises sistemáticas: facilita identificar requisitos ausentes (ex.: existe algum requisito de explicabilidade sobre X?), detectar potenciais conflitos (ex.: entre usabilidade e segurança) e priorizar trade-offs durante o design e a validação.

Para desenvolvedores, engenheiros de QA e arquitetos, uma taxonomia de requisitos atua como um modelo mental para navegar pela complexidade. Ela fornece um vocabulário compartilhado para raciocinar sobre comportamento, qualidade e restrições ao longo do ciclo de vida do software—orientando não apenas como os sistemas são construídos, mas como são testados, avaliados e evoluídos.

## Projetos Relacionados

* [Markdown Software Design Description (MSDD)](https://github.com/jam01/SDD-Template)
* [Markdown Architecture Decision Records (MADR)](https://adr.github.io/madr/)

## Licença

Este template é dedicado ao domínio público sob a licença [Creative Commons Zero v1.0 Universal (CC0 1.0)](https://creativecommons.org/publicdomain/zero/1.0/).

Você pode copiar, modificar, distribuir e usar o trabalho, mesmo para fins comerciais, sem necessidade de permissão.
