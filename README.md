# CONECTA | Prontuário Digital de Enfermagem

Projeto integrador educacional voltado à organização de casos clínicos simulados e atividades de aprendizagem em enfermagem.

## Funcionalidades

- Cadastro e autenticação de alunos e professores.
- Painel do aluno e painel do professor (em desenvolvimento).
- Registro de atividades e medicamentos em casos educacionais.
- Busca de medicamentos em lista local e consulta opcional a bases externas.
- Controle de acesso por papel de usuário.

## Tecnologias

HTML, CSS, JavaScript, Supabase (Auth, PostgreSQL e Storage), Edge Functions e integração com bases de medicamentos.

## Estrutura

- index.html: login.
- pages/: cadastro e painéis.
- css/: estilos.
- js/: configuração, autenticação, painéis e medicamentos.
- database/: scripts SQL.
- supabase/functions/: funções de servidor.
- assets/: identidade visual.

## Como executar

1. Execute conecta_supabase.sql no SQL Editor do Supabase.
2. Configure js/config.js com a URL e a chave publicável do seu próprio projeto.
3. Abra index.html com Live Server.

## Integração de medicamentos

A busca local em português é instantânea. A consulta externa utiliza a API medicamentos.api.br; a consulta de bula resumida usa openFDA, em inglês. Para habilitar a integração:

1. Execute database/medicamentos.sql.
2. Obtenha uma chave no provedor da API.
3. Publique a Edge Function buscar-medicamentos (supabase/functions/buscar-medicamentos/index.ts).
4. Configure MEDICAMENTOS_API_KEY nos Secrets das Edge Functions, nunca no frontend.

As respostas externas são armazenadas em cache por 30 dias na tabela medicamentos_cache para economizar a cota da API. Consulte o provedor para os limites atuais.

## Privacidade e finalidade

Projeto educacional, não destinado a substituir prontuários clínicos oficiais ou orientação médica. Utilize apenas dados fictícios em demonstrações e não publique chaves privadas, credenciais ou dados pessoais de pacientes.

## Projeto integrador

Desenvolvido no contexto dos cursos de tecnologia e enfermagem do Senac.
