# Metas da família 2027: onde paramos

## O que existe
- **App atual:** `metas-familia/index.html`, um arquivo só, publicado como artifact do Claude em https://claude.ai/artifact/2xu9dfsLBpQ1LLMMBud95f.
  - Guarda os dados no banco do próprio artifact, nas coleções `members`, `goals` e `cheers`.
  - **Problema:** só salva para quem tem conta Claude com permissão de editar. As filhas não têm conta Claude, por isso não aparecem.
- **Maquetes no Figma:** https://www.figma.com/design/Y8u2RzXqYmsD3X3VEluKjy
  - Estilos escolhidos: Pop Tangerina, Algodão-doce e Pop Elétrico.
  - Páginas "Divertido" e "Telas · 3 estilos".
- **Imagens das telas:** pasta `maquetes-paletas/`.

## Funções já prontas no app
- **Metas com micro metas:** tipos academia, leitura, corrida, escola (trimestres), cursinho, estudo, hábito e outros.
- **Interações só positivas:** curtir, incentivos, comentários, régua de energia com super e XP com níveis.
- **Três estilos:** cada pessoa escolhe o seu ao entrar.
- **Missões e conquistas dadas pela família:** com animação e som, compartilhamento das conquistas e emojis de comida.
- **Sem auto-interação:** ninguém curte, apoia ou dá conquista para si mesmo.
- **Resoluções da família:** tarefas domésticas, com escala por dia da semana e rodízio, e resoluções "Juntos".

## Próximo passo: Plano B (app web instalável, só para convidados)
1. **Banco de dados novo, fora do Claude.**
   - **Ainda não decidido onde:**
     - projeto próprio no Supabase da Elaborativa (plano Pro, cerca de US$ 10/mês);
     - organização gratuita no Supabase;
     - schema `metas` dentro do projeto PromptLAB. Não recomendado: plataforma em uso, com 207 contas e dados de alunos.
   - **Tabelas pensadas:**
     - `groups`
     - `group_members` (user_id ↔ member_id do app)
     - `invites` (e-mails convidados)
     - `docs` (group_id, col, id, data jsonb)
   - **Regras de acesso:** RLS por grupo, com Realtime ligado.
2. **Login com Google (Supabase Auth).** O usuário precisa:
   - criar o cliente OAuth no Google Cloud Console;
   - ativar o Google em Authentication → Providers.
3. **Trocar o banco do artifact pelo Supabase:**
   - o login substitui o "Quem é você?";
   - o dono do grupo convida pelos e-mails.
4. **Publicar na Vercel** (time "Elaborativa's projects") como PWA, com `manifest.json`, service worker e ícones.
5. **Plano A, depois:** empacotar como app Android (TWA) e subir no **teste interno** do Google Play.
   - A conta de desenvolvedor é de **organização** (elaborativa@elaborativa.com).
   - Está aguardando o número **D-U-N-S**, pedido pelo caminho "Google developer", com previsão de mais de 30 dias.
