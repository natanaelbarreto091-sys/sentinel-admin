# SENTINEL ADMIN — instalação

## O que já está preparado
- Interface responsiva em português.
- 17 áreas administrativas.
- Login via Supabase Auth.
- Estrutura SQL para perfis, conteúdos, permissões e histórico.
- Cadastro, edição, exclusão e pesquisa de conteúdos.
- Base visual em tema grafite/vermelho.

## 1. Criar o backend
1. Acesse https://supabase.com e crie uma conta/projeto gratuito.
2. No projeto, abra SQL Editor e execute todo o conteúdo de `supabase/schema.sql`.
3. Em Authentication > Providers, confirme que Email está habilitado.
4. Em Authentication > Users, crie o usuário proprietário com seu e-mail.
5. Defina uma senha inicial forte diretamente no painel do Supabase. Não coloque senha em arquivos do site.
6. Copie o UUID desse usuário e execute no SQL Editor:
   `insert into public.profiles(id,email,role) values ('UUID_DO_USUARIO','SEU_EMAIL','owner');`
7. Em Project Settings > API, copie Project URL e a chave `anon`/publishable.

## 2. Configurar o site
1. Faça uma cópia de `.env.example` com o nome `.env`.
2. Preencha `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`.
3. Nunca use a chave `service_role` no frontend.
4. Instale Node.js e rode `npm install`, depois `npm run dev` para testar localmente.

## 3. Publicar
Este projeto usa Vite e pode ser publicado no Cloudflare Pages:
- Framework preset: Vite
- Build command: `npm run build`
- Build output directory: `dist`
- Configure as variáveis VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY nas configurações do projeto.

## Atenção — estado atual
Este pacote é uma primeira versão funcional de interface e CRUD de conteúdos conectável ao Supabase, não uma aplicação já publicada.
A tela de login só autentica depois de configurar o Supabase.
As telas de documentos, galeria, favoritos, histórico e gerenciamento de usuários ainda precisam de suas rotinas específicas de upload/visualização/gestão. O SQL cria as tabelas iniciais, mas não cria automaticamente a conta proprietária. Siga o procedimento acima.
O plano gratuito de serviços externos tem limites e pode mudar.
