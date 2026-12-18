# Conector do Agência 100

O [Agência 100](https://www.agencia100.com.br) é uma plataforma brasileira de gestão de redes sociais para agências. Este
conector liga um assistente de IA à sua conta: você pergunta pelos posts, pelas métricas e pelos melhores horários das suas
marcas e pede rascunhos de post numa conversa. **Ele não publica nem agenda:** o rascunho aparece na tela de Posts, e uma pessoa
revisa, agenda e publica.

Este repositório traz só os arquivos de instalação e as instruções de uso. O servidor roda no Agência 100, em
`https://api.agencia100.com.br/mcp` (MCP por HTTP, com login OAuth).

## Antes de conectar

- Uma conta no Agência 100, no teste de 14 dias ou em qualquer plano pago. [Criar conta](https://www.agencia100.com.br/signup)
- Ser dono ou Admin do workspace que o assistente vai ler.

## Instalar

**Claude:** conecte pela [página do Agência 100 no diretório](https://claude.ai/directory/connectors/agencia100).

**Claude Code:**

```bash
claude mcp add --transport http agencia100 https://api.agencia100.com.br/mcp
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/valedosul55-sketch/agencia100-conector
```

Depois, dentro do Gemini CLI, rode `/mcp auth agencia100`.

**Cursor:** em `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "agencia100": { "url": "https://api.agencia100.com.br/mcp" } } }
```

**Outros assistentes com MCP remoto:** adicione um conector com o endereço `https://api.agencia100.com.br/mcp` e entre com a sua
conta quando ele pedir.

## Ferramentas

| Ferramenta | O que faz | Permissão |
|---|---|---|
| `listar_marcas` | lista as marcas, com nicho e tom de voz | `brands:read` |
| `listar_posts` | lista os posts de uma marca, com filtro por status | `posts:read` |
| `ver_post` | mostra um post inteiro e, se falhou, o motivo | `posts:read` |
| `metricas_da_marca` | soma alcance, curtidas, comentários e engajamento do período | `analytics:read` |
| `melhores_horarios` | mostra as horas em que os posts mais engajaram | `analytics:read` |
| `criar_rascunho` | cria um rascunho com a legenda e a mídia que você mandar | `posts:write` |

Você escolhe as permissões na hora de conectar e pode deixar a de escrita desmarcada.

## Exemplos

- "Liste as minhas marcas."
- "Quais posts da marca X estão agendados?"
- "Como foram as métricas da marca X nos últimos 30 dias?"
- "Crie um rascunho com este texto e esta foto."

## Privacidade, desconexão e suporte

O assistente recebe os dados que você pedir das marcas, dos posts e das métricas, e cada chamada usa o seu login. A
[Política de Privacidade](https://www.agencia100.com.br/privacidade) descreve o tratamento. Para desconectar, abra
[Configurações → API](https://www.agencia100.com.br/configuracoes/api) no Agência 100 ou remova o conector no assistente.

Documentação: <https://www.agencia100.com.br/conector>. Suporte: <suporte@agencia100.com.br>.

## In English

Agência 100 is a Brazilian social media management platform for agencies. This repository holds the install files for its remote
MCP server (`https://api.agencia100.com.br/mcp`, Streamable HTTP with OAuth). The assistant can read your brands, posts, metrics
and best posting times, and create post **drafts**. It never publishes or schedules: a person reviews and publishes in Agência
100. You need an account, on the 14-day trial or any paid plan, and the owner or admin role in the workspace. The product and the
tools are in Brazilian Portuguese.

## Licença

[MIT](LICENSE). A licença vale para os arquivos deste repositório e não cobre o nome nem a marca Agência 100. O serviço
segue os [Termos de Uso](https://www.agencia100.com.br/termos). Empresa: REFEICARD ADMINISTRADORA DE CONVENIOS E TURISMO LTDA, CNPJ 00.801.272/0001-90.
