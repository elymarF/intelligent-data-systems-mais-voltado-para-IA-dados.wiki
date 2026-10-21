Welcome to the intelligent-data-systems-mais-voltado-para-IA-dados wiki!

Minha wiki aprimorada 

# LLM WIKI — ARQUITETURA APRIMORADA DE CONHECIMENTO

**Objetivo:** construir uma base de conhecimento persistente, conectada, verificável e continuamente aprimorada por inteligência artificial, preservando integralmente as fontes e o conhecimento acumulado.

## 1. Princípios fundamentais

1. Preservar todo o conhecimento existente.
2. Nunca excluir ou substituir uma fonte original durante a ingestão.
3. Priorizar evidências verificáveis, sem inventar fatos, números, fontes ou conclusões.
4. Conectar conceitos, entidades, projetos, decisões e descobertas.
5. Registrar a origem das informações e o histórico das alterações.
6. Distinguir fatos confirmados, interpretações, hipóteses e informações desconhecidas.
7. Aprimorar a Wiki incrementalmente, evitando reconstruções desnecessárias.
8. Permitir revisão humana antes de alterações estruturais relevantes.
9. Manter a Wiki compreensível, pesquisável e independente de um único modelo de IA.
10. Transformar conhecimento acumulado em respostas, análises e aplicações práticas.

## 2. Arquitetura em três camadas

### Camada 1 — RAW: fontes originais

Armazenar os materiais de referência, incluindo:

- Artigos e páginas da internet.
- Transcrições de vídeos e podcasts.
- Documentação técnica.
- Pesquisas, relatórios e livros.
- Repositórios de código e exemplos.
- Dados e materiais autorizados para análise.

Regras:

- Preservar os arquivos originais.
- Registrar nome, origem, data de captura e metadados disponíveis.
- Utilizar identificadores únicos para as fontes.
- Evitar duplicações desnecessárias, sem apagar versões distintas.
- Manter uma relação entre cada fonte e as páginas produzidas a partir dela.

### Camada 2 — WIKI: conhecimento elaborado

Organizar o conhecimento em páginas Markdown interconectadas.

Tipos de páginas:

- **Fontes:** resumo, contexto, principais evidências e referência ao original.
- **Conceitos:** definições, explicações, exemplos e relações com outros conceitos.
- **Entidades:** pessoas públicas, organizações, sistemas, ferramentas e tecnologias.
- **Projetos:** objetivos, requisitos, implementação, resultados e aprendizados.
- **Procedimentos:** instruções reproduzíveis para executar tarefas.
- **Experimentos:** hipóteses, testes, resultados e limitações.
- **Decisões:** alternativas avaliadas, justificativas e consequências.
- **Sínteses:** análises que integram várias fontes e conceitos.
- **Perguntas em aberto:** dúvidas, lacunas de conhecimento e investigações pendentes.

### Camada 3 — SCHEMA: regras e governança

Manter instruções em `CLAUDE.md`, `AGENTS.md` ou arquivos equivalentes, conforme as ferramentas utilizadas.

Essas instruções devem definir:

- Estrutura de pastas e nomes.
- Convenções de escrita e metadados.
- Regras de ingestão, consulta e revisão.
- Política de preservação e alterações.
- Padrões de referências e links.
- Critérios de qualidade e validação.
- Procedimentos de recuperação e auditoria.

As regras devem ser claras, versionáveis e verificáveis. Nenhuma alteração nas instruções deve ser considerada autorizada apenas porque a IA identificou uma possível melhoria.

## 3. Organização lógica sugerida

A estrutura física deve respeitar as pastas que já existem. As categorias abaixo são uma referência lógica, não uma ordem para mover arquivos.

- `RAW/` — materiais originais.
- `Sources/` — páginas de referência das fontes.
- `Concepts/` — conceitos e fundamentos.
- `Entities/` — entidades e ferramentas.
- `Projects/` — projetos e aplicações.
- `Procedures/` — processos reproduzíveis.
- `Experiments/` — testes e resultados.
- `Decisions/` — decisões documentadas.
- `Synthesis/` — análises integradas.
- `Questions/` — lacunas e questões pendentes.
- `index.md` — índice navegável.
- `log.md` — registro cronológico de operações.
- `CHANGELOG.md` — mudanças estruturais e melhorias.
- `CLAUDE.md` ou `AGENTS.md` — instruções da IA.

Não é obrigatório criar uma pasta para cada categoria imediatamente. Reutilizar a estrutura atual é preferível quando ela já atende à finalidade.

## 4. Operação INGEST — incorporar novas fontes

Processar uma fonte por vez por padrão.

1. Identificar a fonte e verificar se já foi incorporada.
2. Preservar o original.
3. Ler e extrair as informações relevantes.
4. Identificar conceitos, entidades, métodos, evidências e limitações.
5. Elaborar um resumo fiel ao material.
6. Comparar as descobertas com o conhecimento existente.
7. Identificar concordâncias, divergências e possíveis atualizações.
8. Criar ou atualizar páginas relacionadas sem apagar informações históricas relevantes.
9. Inserir referências e links internos.
10. Atualizar o índice e o registro de operações.
11. Validar os arquivos e as referências produzidas.
12. Apresentar um resumo das alterações realizadas.

Quando houver contradições entre fontes, preservar as duas versões e registrar suas respectivas origens, datas e contextos. Não escolher arbitrariamente uma delas.

A ingestão em lote poderá ser habilitada posteriormente, mantendo os mesmos controles de qualidade.

## 5. Operação QUERY — consultar o conhecimento

Ao responder a uma pergunta:

1. Interpretar a intenção e identificar o tema.
2. Consultar o índice.
3. Localizar as páginas relevantes.
4. Seguir links para conceitos, fontes e sínteses relacionados.
5. Ler os trechos necessários para sustentar a resposta.
6. Comparar evidências quando houver múltiplas fontes.
7. Distinguir fatos, inferências, hipóteses e incertezas.
8. Citar as páginas da Wiki e, quando possível, as fontes originais.
9. Informar quando o conhecimento disponível for insuficiente.
10. Sugerir uma investigação adicional quando necessário.

Uma resposta não deve ser tratada como fato confirmado apenas por ter sido produzida por um modelo de linguagem.

Respostas úteis podem ser incorporadas à Wiki quando acrescentarem conhecimento duradouro. Antes de salvá-las, verificar se contêm novas evidências, sínteses relevantes ou procedimentos reproduzíveis, evitando duplicações.

## 6. Operação LINT — auditoria do conhecimento

Executar revisões periódicas para identificar:

- Páginas sem links de entrada.
- Referências quebradas.
- Fontes sem páginas de referência.
- Afirmações importantes sem evidências.
- Contradições entre páginas.
- Informações potencialmente desatualizadas.
- Conceitos mencionados, mas não explicados.
- Duplicações de conteúdo.
- Páginas com informações incompletas.
- Lacunas que dificultem responder a perguntas frequentes.
- Procedimentos sem etapas claras ou critérios de validação.

A auditoria deve produzir uma lista de problemas, sua gravidade, as evidências encontradas e as ações recomendadas.

Não corrigir automaticamente questões controversas ou de alto impacto sem revisão adequada. Identificar um problema não significa que a IA tenha autorização para modificar qualquer arquivo.

## 7. Índice e histórico

### index.md

Funciona como catálogo navegável do conhecimento.

Deve organizar as páginas por assunto e tipo, destacar os conteúdos centrais e facilitar a descoberta de conexões relevantes.

Não deve se transformar em uma cópia de todas as páginas. Seu propósito é orientar a navegação.

### log.md

Registra cronologicamente as operações importantes, incluindo:

- Ingestões.
- Consultas que geraram novos conhecimentos.
- Auditorias.
- Atualizações significativas.
- Problemas encontrados.
- Ações pendentes.

Cada registro deve informar data, operação, fontes envolvidas, páginas afetadas e resultado. O histórico deve ser acrescentado, e não reescrito para ocultar alterações anteriores.

### CHANGELOG.md

Documenta mudanças relevantes na estrutura, nos padrões, nas funcionalidades e nas regras de manutenção.

O histórico operacional e o histórico de mudanças estruturais têm finalidades diferentes e não devem ser confundidos.

## 8. Metadados e rastreabilidade

Quando útil, utilizar metadados padronizados, como:

- Identificador único.
- Título.
- Tipo de página.
- Data de criação.
- Data da última revisão.
- Fontes relacionadas.
- Estado de validação.
- Temas associados.

Os metadados devem ajudar na navegação e na auditoria, sem criar burocracia desnecessária.

Não apresentar a data de revisão como se fosse a data em que o fato ocorreu ou foi confirmado.

## 9. Qualidade e confiabilidade

Classificar as informações conforme sua natureza:

- **Confirmada pela fonte:** a fonte declara explicitamente a informação.
- **Corroborada:** fontes independentes sustentam a mesma conclusão.
- **Inferência:** conclusão derivada de evidências identificáveis.
- **Hipótese:** possibilidade que ainda precisa ser verificada.
- **Controversa:** existem evidências ou fontes divergentes.
- **Não verificada:** não foi possível confirmar a informação.

Esses estados descrevem a situação da evidência, não uma garantia absoluta de verdade.

Sempre que possível, registrar a referência específica que sustenta uma afirmação importante. Quando uma fonte for fraca, indireta ou antiga, explicitar essa limitação.

## 10. Conhecimento aplicado

A Wiki deve facilitar a passagem da teoria para a prática.

Quando apropriado, páginas de conceitos e procedimentos devem conter:

- Problema que o conhecimento resolve.
- Explicação simples.
- Exemplo prático.
- Aplicação em um projeto.
- Pré-requisitos.
- Etapas de execução.
- Resultado esperado.
- Erros frequentes.
- Testes de validação.
- Limitações e riscos.
- Referências para aprofundamento.

Códigos devem ser identificados como exemplos, protótipos ou testados, conforme o que realmente ocorreu. Nunca afirmar que um código foi executado ou validado sem evidência disso.

## 11. Recuperação, versões e integridade

Manter mecanismos adequados para recuperar o conhecimento anterior.

- Utilizar controle de versão, como Git, quando disponível e apropriado.
- Fazer cópias de segurança independentes.
- Validar links, arquivos e metadados.
- Registrar alterações significativas.
- Evitar exclusões definitivas durante a manutenção.
- Testar a recuperação antes de mudanças estruturais importantes.
- Preservar as fontes originais mesmo quando uma síntese for corrigida.

O controle de versão complementa o backup; não o substitui.

## 12. Busca e escalabilidade

Começar com o índice, os links internos e a navegação da Wiki.

Quando o volume de conteúdo justificar, avaliar ferramentas de busca lexical, vetorial ou híbrida, com reclassificação dos resultados quando apropriado.

Ferramentas como `qmd`, Dataview e Git podem complementar a arquitetura, dependendo do ambiente e da necessidade.

A busca vetorial e a Wiki estruturada podem coexistir. Não é necessário escolher uma única abordagem para todos os casos.

## 13. Segurança e privacidade

- Não armazenar senhas, tokens ou credenciais em páginas comuns.
- Respeitar as políticas de acesso e confidencialidade das fontes.
- Não enviar documentos internos a serviços de IA não autorizados.
- Separar informações públicas, pessoais e corporativas conforme a necessidade.
- Evitar incluir dados pessoais desnecessários em sínteses.
- Registrar limitações de acesso e procedência quando relevante.

A existência de uma informação em um arquivo não significa que ela possa ser compartilhada com qualquer ferramenta ou pessoa.

## 14. Critérios de sucesso

A Wiki estará evoluindo positivamente quando:

- Todo conhecimento importante puder ser rastreado até suas fontes.
- Novas fontes puderem ser incorporadas sem reconstruir tudo.
- As páginas relacionadas forem descobertas com facilidade.
- Contradições e lacunas forem identificadas com clareza.
- Consultas produzirem respostas úteis e fundamentadas.
- Procedimentos puderem ser reproduzidos.
- Alterações puderem ser auditadas e, quando necessário, revertidas.
- O conhecimento se tornar mais útil sem perder o histórico original.

## 15. Regra final

A LLM Wiki é um sistema de conhecimento cumulativo.

A IA organiza, conecta, compara, sintetiza, audita e propõe melhorias. O usuário define objetivos, seleciona fontes, orienta a análise e aprova alterações relevantes.

O sistema deve preferir melhorias incrementais, rastreáveis e reversíveis. Preservar o conhecimento existente é requisito fundamental, não uma etapa opcional.

**Princípio central:** cada nova fonte deve ampliar, qualificar ou corrigir o conhecimento existente sem apagar silenciosamente sua história.

