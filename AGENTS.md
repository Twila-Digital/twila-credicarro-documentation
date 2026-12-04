# Instruções para agentes neste projeto

## Sobre este projeto

- Documentação da API de integração da Credicarro (financiamento e refinanciamento de veículos), construída em [Mintlify](https://mintlify.com)
- Páginas são arquivos MDX com front-matter YAML
- Configuração de navegação em `docs.json`
- Páginas de referência de endpoints usam `openapi:` no front-matter e puxam descrição/parâmetros de `openapi.yaml` — não duplique essa informação manualmente na página
- Rode `mint dev` para pré-visualizar localmente e `mint broken-links` para checar links
- Siga o mesmo padrão da documentação do Parcele+ (`twila-parcelemais-documentation`) e da AbacatePay

## Terminologia

- "Credicarro" em texto visível para o leitor — "CrediCarro" aparece apenas em identificadores técnicos (ex.: header `X-CrediCarro-Signature`)
- "proposta", não "pedido" ou "contrato"
- "parceiro" ou "integrador" para quem consome a API — "cliente" é reservado para o comprador (`Customer`)
- Não fale em "v1", "v2", "legado" ou "recomendado" no texto das páginas — a versão é escolhida pelo seletor, e cada versão se apresenta sozinha. Caminhos de rota (`/v1/...`, `/v2/...`) ficam como estão
- "lojista" para o leitor da aba Para lojistas; "loja" para o participante da proposta (`loja`, `cnpjLoja`)
- Códigos de erro (`tipo`) seguem o backend em `IntegrationErrorCodes` — confira antes de documentar um novo
- Todo o conteúdo das páginas é em português do Brasil

## Estilo

- Use voz ativa e segunda pessoa ("você")
- Frases curtas — uma ideia por frase
- Sentence case em títulos ("Criar proposta", não "Criar Proposta")
- Nomes de arquivo, comandos, caminhos e identificadores de código em `code formatting`
- Campos JSON de listas paginadas usam `itens` e `pagina` — reflete o nome do campo na API real
- Sem travessões (—) no texto: use dois-pontos, vírgula, parênteses ou ponto
- Sem emojis, setas decorativas (→) e pontos de exclamação
- Sem `---` entre seções e sem `<Icon>` dentro de títulos: os títulos já separam as seções
- Títulos nomeiam o que a seção contém ("Regras", "Exemplo de financiamento"), nunca um bordão ("Em uma frase", "Regra de ouro")
- E-mail de contato sempre como link: `[atendimento@credicarro.com.br](mailto:atendimento@credicarro.com.br)`
- Callouts com parcimônia: no máximo um `<Warning>` por página de endpoint, para a regra que mais gera erro

## Fonte única de cada informação

Cada informação vive em uma página só; as demais apontam para ela com link.

| Informação | Página |
| --- | --- |
| URLs base, formato dos campos, paginação | `pages/reference/introduction` (Convenções da API) |
| Formato de erro, códigos de erro, `Idempotency-Key` | `pages/errors` |
| Códigos de status, etapa, situação, biometria e tipos de documento | `pages/v2/steps` |
| Tipos de webhook, autenticação, status e objeto webhook | `pages/webhooks` |
| Regras dos campos do cliente e tipos de ocupação | `pages/customer/reference` |
| Campos da resposta da simulação | `pages/v2/simulation/reference` |
| Objeto proposta e próximo passo por etapa | `pages/v2/proposal/reference` |

## Modelo das páginas de endpoint

Páginas com `openapi:` no front-matter seguem sempre esta ordem:

1. Um parágrafo: o que a rota faz e quando chamar (etapa ou pré-requisito)
2. No máximo um `<Warning>`, para a regra que mais gera erro
3. `## Regras`: lista com formatos, limites, status de resposta e códigos de erro da rota

Não repita na página o exemplo de corpo: o playground monta o exemplo a partir do `openapi.yaml`. Exemplos completos ficam nos guias.

Visões gerais de recurso (`reference.mdx`) usam o nome do recurso no `title` e `sidebarTitle: 'Visão geral'`.

## Navegação

- Estrutura inspirada na documentação da [AbacatePay](https://github.com/AbacatePay/documentation): seletor de versão em `navigation.versions`
- **v2**: Comece aqui, Para lojistas, Para desenvolvedores, Autenticação, Proposta, Webhooks, SDKs
- **v1**: Comece aqui, Para lojistas e Para desenvolvedores (iguais à v2, sem os guias v2), Autenticação, Proposta (com o fluxo v1), Webhooks, SDKs
- **Comece aqui** abre em `pages/introduction`, no formato da página "Sobre" da AbacatePay: parágrafo de abertura, "Como uma proposta funciona" (diagrama e lista), "Formas de crédito", "Por onde começar" (sem código e com código) e "Quem usa a Credicarro"
- **Para lojistas** (`pages/concepts/`, `pages/guides/first-proposal`, `pages/faq`, `pages/glossary`) é escrito para quem não programa: sem nomes de campos, códigos ou JSON — links para a parte técnica quando necessário
- **Para desenvolvedores** reúne integração, fluxo v2 e guias ponta a ponta (`pages/guides/*-integration`, `pages/guides/document-upload`)
- Endpoints ficam na barra lateral das abas de domínio (Autenticação, Proposta, Webhooks), como na documentação do Parcele+: cada grupo começa com uma visão geral (`reference.mdx`) e segue com as páginas de endpoint (`openapi:` no front-matter)
- Nomes de grupo padronizados: "Visão geral" para as páginas conceituais da aba e "Endpoints" para as rotas (na aba Proposta, os grupos por recurso: Cliente, Simulação, Proposta); a aba Webhooks tem também "Notificações" (payload e segurança)
- **Para desenvolvedores** segue a ordem da jornada: visão geral, convenções, ambiente de testes, erros e produção
- Páginas compartilhadas entre versões (autenticação, cliente, webhooks) aparecem nas duas navegações
- Não renomeie caminhos de páginas já publicados; se for inevitável, adicione um `redirect` em `docs.json`

## SDKs

- Os SDKs oficiais ficam em `github.com/Twila-Digital/twila-credicarro-{node,python,php,java,go,dotnet}-sdk`; a aba SDKs tem a visão geral (`pages/sdks/sdks`) e uma página por linguagem
- O que vale para todos os SDKs (o que o SDK faz, ambiente padrão, recursos cobertos, comportamentos padrão) fica só em `pages/sdks/sdks`
- Páginas de linguagem seguem a mesma ordem: Compatibilidade, Instalação, Configuração, Primeira proposta, Envio de documentos, Webhooks, Tratamento de erros, Exemplos no repositório, Próximos passos
- Exemplos de código em linguagem específica só nas páginas de SDK; o resto da documentação usa cURL e JSON
- Ao mudar um SDK, confira nome do pacote, métodos e versões mínimas no README do repositório

## Limites de conteúdo

- Documenta apenas a API de integração pública, voltada a parceiros — não documenta endpoints internos de backoffice/admin
