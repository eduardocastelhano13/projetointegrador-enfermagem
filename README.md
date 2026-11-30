<div align="center">
  <img src="assets/logo.png" alt="Logo CONECTA" width="180">

  <h1>CONECTA</h1>
  <h3>Prontuário Digital de Enfermagem</h3>
  <p>Tecnologia e educação conectadas para transformar a aprendizagem.</p>

  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">

  <p><strong>Projeto integrador — Programador Web × Enfermagem | Senac</strong></p>
</div>

---

## 🎯 Sobre o projeto

O CONECTA é uma aplicação web educacional que aproxima a tecnologia da formação em enfermagem, centralizando casos clínicos simulados e registros de atividades em um ambiente digital.

### O problema

Informações dispersas em cadernos, documentos e mensagens podem dificultar a organização e o acompanhamento de atividades práticas.

### A solução

Uma plataforma com ambientes específicos para alunos e professores, permitindo organizar casos simulados, registrar atividades e consultar informações de apoio ao aprendizado.

## 🚀 Funcionalidades

| Módulo | Recursos |
| --- | --- |
| Autenticação | Cadastro, login e controle de acesso por perfil |
| Aluno | Painel, acompanhamento de casos e registro de atividades |
| Professor | Painel e gerenciamento de casos clínicos (em desenvolvimento) |
| Medicamentos | Busca local em português e consultas opcionais a bases externas |

## 🛠️ Arquitetura e tecnologias

| Camada | Tecnologia |
| --- | --- |
| Front-end | HTML, CSS e JavaScript |
| Autenticação | Supabase Auth |
| Banco de dados | PostgreSQL |
| Armazenamento | Supabase Storage |
| Funções de servidor | Supabase Edge Functions |
| Integrações | medicamentos.api.br e openFDA |

## 📂 Estrutura do projeto

```text
├── index.html
├── pages/
├── css/
├── js/
├── database/
├── supabase/functions/
└── assets/
```

## ⚙️ Como executar

1. Execute `conecta_supabase.sql` no SQL Editor do Supabase.
2. Configure `js/config.js` com a URL e a chave publicável do seu próprio projeto.
3. Abra `index.html` com Live Server.

### Integração de medicamentos (opcional)

1. Execute `database/medicamentos.sql`.
2. Obtenha uma chave junto ao provedor medicamentos.api.br.
3. Publique a Edge Function `buscar-medicamentos`, disponível em `supabase/functions/buscar-medicamentos/index.ts`.
4. Configure `MEDICAMENTOS_API_KEY` nos Secrets das Edge Functions, nunca no front-end.

A consulta local funciona em português. A integração openFDA disponibiliza informações resumidas em inglês. As consultas externas são armazenadas em cache por 30 dias na tabela `medicamentos_cache`; consulte o provedor para os limites atuais.

## 🔒 Privacidade e finalidade

O CONECTA é um projeto educacional. Não substitui prontuários clínicos oficiais nem orientação médica. Utilize somente dados fictícios em demonstrações e nunca publique credenciais privadas ou dados pessoais de pacientes.

## 🤝 Projeto integrador

**Desenvolvido por Eduardo Castelhano.**

Projeto integrador realizado no contexto da parceria entre os cursos de Programador Web e Enfermagem do Senac.

---

<div align="center">
  <strong>CONECTA — Educação, tecnologia e colaboração.</strong>
</div>
