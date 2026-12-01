# Shape10X — Healthcheck

Dashboard/agente de verificação (healthcheck) do sistema **Shape10X**. O projeto é um app de página única (HTML/CSS/JS em um único `index.html`) que consulta o histórico das execuções de healthcheck do sistema e as exibe em uma lista de cards.

## O que faz

- Consulta a tabela **`system_healthcheck_log`** no Supabase e lista as últimas **14 execuções**, ordenadas por `executado_em` (mais recentes primeiro).
- Para cada execução, exibe a data/hora e um selo de status:
  - **"✓ tudo certo"** quando a execução não registrou achados (`total_achados` zerado);
  - **"N ponto(s)"** quando há achados registrados.
- Quando a execução tem achados, mostra cada um com sua gravidade: 🔴 para `critico` e 🟡 para os demais.
- Oferece os botões **↻ Atualizar** (recarrega os dados) e **Sair** (faz `signOut` no Supabase e recarrega a página), além de um rodapé com o horário da última atualização.

Segundo os comentários no próprio código-fonte, a tabela `system_healthcheck_log` é populada por uma rotina `run_system_healthcheck()` executada via `pg_cron` (uma vez ao dia).

## Autenticação

O acesso é **autenticado via Supabase** e **restrito a usuários cadastrados em `trainer_users`**. A página abre em uma tela de login (e-mail + senha) que usa `sb.auth.signInWithPassword()`; ao carregar, ela verifica se já existe sessão ativa com `sb.auth.getSession()`. As políticas de segurança (RLS) do Supabase bloqueiam a leitura dos dados sem uma sessão válida — quem não está autenticado/autorizado não recebe conteúdo da tabela.

## Publicação

É um **app estático publicado na Vercel**. O `vercel.json` configura o build estático do `index.html` (via `@vercel/static`) e roteia todas as rotas para `/index.html`.
