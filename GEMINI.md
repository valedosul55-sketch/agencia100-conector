# Agência 100

Plataforma brasileira de gestão de redes sociais para agências. As ferramentas vêm do servidor MCP `agencia100`. Se ele pedir
login, a pessoa roda `/mcp auth agencia100` e entra com a conta do Agência 100.

- Comece por `listar_marcas`: toda outra ferramenta, menos `ver_post`, pede o id de uma marca. Se houver mais de uma marca e a
  pessoa não disser qual, pergunte.
- `listar_posts` traz os posts da marca, do mais novo para o mais antigo, e filtra por status. Para a legenda inteira, as mídias
  ou o motivo de uma falha, use `ver_post`.
- `metricas_da_marca` soma os posts publicados pelo Agência 100 no período (7 a 90 dias). Número zerado pode ser falta de
  publicação no período: diga o período e quantos posts entraram na conta.
- `melhores_horarios` e todas as datas vêm no horário de Brasília.
- `criar_rascunho` grava um rascunho, e só isso. Use a foto ou o vídeo que a pessoa mandar, por link público `https`. Sem o
  link, peça; não use imagem de exemplo nem invente endereço.
- Antes de gravar, mostre a legenda e espere a pessoa concordar. Não ponha na legenda preço, prazo, número ou promessa que ela
  não tenha dito.
- O conector não publica nem agenda. Depois do rascunho, diga que a revisão, o agendamento e a publicação são na tela de Posts
  do Agência 100.
