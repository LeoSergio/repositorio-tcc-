# Repositório de TCC • UFRN

Sistema web para guardar, revisar e publicar Trabalhos de Conclusão de Curso de uma instituição de ensino. Os trabalhos passam por um fluxo de revisão e, depois de aprovados e autorizados pelo autor, entram em um acervo público com busca.

> **Projeto acadêmico.** Desenvolvido na disciplina de **Programação Web**, com base nas receitas 13 a 23 de Programação Web (Next.js). Não é um serviço oficial da universidade e os dados da demonstração são **fictícios**.

**Demonstração:** https://repositorio-tcc-seven.vercel.app  
**Código:** https://github.com/LeoSergio/repositorio-tcc-  
**Autor:** Leandro S. Silva

## O problema

Em muitas instituições, os TCCs e trabalhos acadêmicos ficam espalhados em pen drives, e-mails e mensagens soltas. Além disso, conciliar horários entre professores e alunos para reuniões presenciais de acompanhamento costuma ser difícil, e o acervo institucional tradicional só recebe o trabalho depois de totalmente aprovado. Isso gera:

- perda de arquivos antigos e falta de controle sobre qual é a versão mais recente;
- retorno do orientador espalhado em e-mails sem histórico organizado;
- dificuldade de acompanhamento à distância entre reuniões;
- temas repetidos e alunos sem referências acessíveis de trabalhos anteriores;
- coordenação sem visão clara de quem está em cada etapa.

**Como a plataforma resolve:** concentra em um só fluxo — do rascunho à publicação — o envio de versões, os pareceres do orientador, a aprovação da coordenação e o armazenamento seguro, facilitando a comunicação entre aluno e professor sem burocracia.

## O que o sistema faz

| Perfil | O que pode fazer |
|---|---|
| **Visitante** (sem login) | Buscar no acervo por texto, curso, ano e palavra-chave. Ler os dados e baixar o PDF dos trabalhos publicados e liberados. |
| **Aluno** | Criar o trabalho, enviar o PDF (cada envio vira uma versão), autorizar a publicação, enviar para revisão, acompanhar o status e visualizar o comprovante de situação. |
| **Orientador** | Ver os trabalhos que orienta, abrir o PDF, e aprovar ou devolver com comentário. |
| **Coordenador** | Ver os trabalhos aprovados e publicados, publicar (com licença e embargo opcional) e despublicar. |
| **Admin** | Perfil reservado à administração. Por ora o papel das contas é definido por SQL (veja "Como rodar"). |

### Fluxo de um trabalho

```
rascunho ──► em_revisao ──► aprovado ──► publicado
   ▲             │              ▲            │
   └─ devolvido ◄┘              └────────────┘
                                 (despublicar)
```

- O **aluno** envia o rascunho para revisão (precisa de resumo, ano, curso, orientador e PDF).
- O **orientador** aprova ou devolve (a devolução exige um motivo).
- A **coordenação** publica, e só se o autor tiver dado a autorização.

## Tecnologias

- **Next.js 15** (App Router), React 19 e JavaScript, como nas receitas da disciplina
- **Tailwind CSS** para o visual
- **Supabase**: Postgres, Auth e Storage
- **API própria** com Route Handlers (`app/api`)
- Deploy na **Vercel**

## Requisitos da disciplina

| Requisito | Como foi atendido |
|---|---|
| Banco de dados Supabase | Tabelas `cursos`, `perfis`, `trabalhos`, `trabalho_versoes`, `revisoes` e `historico`, duas views (`acervo_publico` e `orientadores`) e um bucket privado para os PDFs |
| API própria | Route Handlers em `app/api` (veja a seção de endpoints) |
| Operação CRUD | Criar, listar, editar e excluir trabalhos (exclusão lógica) |
| Página ou funcionalidade restrita | Painel do aluno, do orientador e da coordenação, protegidos por login, perfil e RLS |

## Receitas aplicadas

| Receita | Onde aparece no projeto |
|---|---|
| 13 e 14: páginas e componentes | Rotas do App Router em `app/` e componentes reutilizáveis em `components/` |
| 15: layouts | Layout raiz, `(publico)` com cabeçalho e rodapé, e `(restrito)/painel` com menu lateral |
| 16: busca de dados | Server Components que leem o banco: home, lista do acervo, painel e telas de revisão |
| 17: formulário de pesquisa | Formulário GET do acervo (`/acervo?q=...&curso=...&ano=...`), lido em `searchParams` |
| 18: Client Components | Menu do cabeçalho (com detecção de sessão), filtros do acervo, ordenação e formulários do aluno, do professor e da coordenação |
| 19: API própria | Route Handlers em `app/api/trabalhos` e `app/api/acervo` |
| 20: Server Actions | Login, cadastro e saída (`app/actions/authActions.js`) |
| 21: rotas dinâmicas e SSG | `/acervo/[id]` com `generateStaticParams` e `revalidate` |

> Confira esta tabela com o texto das receitas antes da entrega.

## Segurança e proteção dos dados

A proteção é feita em **três camadas**, para que uma falha em uma não exponha os dados:

1. **Rota:** o middleware do Next.js redireciona para o login quem não tem sessão.
2. **Servidor:** cada rota da API e cada página restrita confere o usuário e o papel antes de agir.
3. **Banco (RLS):** o Postgres só devolve as linhas que aquele usuário pode ver, mesmo se a API errar.

Outras medidas:

- **Exclusão lógica:** nada é apagado de verdade (`deleted_at`).
- **Versões de arquivo:** o PDF nunca é sobrescrito. Cada envio é uma nova versão.
- **Histórico:** toda criação, edição, mudança de status e exclusão é registrada.
- **Papéis protegidos:** quem se cadastra entra como aluno. O papel nunca vem do formulário.
- **Máquina de estados no banco:** as transições de status são validadas por trigger, e não só pela tela.
- **Acervo público restrito:** o visitante acessa só a view `acervo_publico`, sem e-mail nem caminho do arquivo.
- **Autorização do autor e embargo:** sem autorização não há publicação, e o download respeita a data de embargo.
- **PDFs em bucket privado:** o download usa um link temporário (60 s) gerado no servidor, depois de conferir publicação, autorização e embargo.
- **Chave secreta só no servidor:** a `SUPABASE_SECRET_KEY` é usada apenas em um módulo `server-only`.

## Endpoints da API

| Método e rota | Quem usa | Função |
|---|---|---|
| `GET /api/acervo/[id]/download` | Público | Link temporário do PDF (confere publicação, autorização e embargo) |
| `GET /api/trabalhos` | Aluno | Lista os trabalhos do aluno logado |
| `POST /api/trabalhos` | Aluno | Cria um rascunho |
| `GET /api/trabalhos/[id]` | Aluno | Detalhe do próprio trabalho |
| `PUT /api/trabalhos/[id]` | Aluno | Edita (só rascunho ou devolvido) |
| `DELETE /api/trabalhos/[id]` | Aluno | Exclusão lógica |
| `GET /api/trabalhos/[id]/arquivo` | Logado | Abre o PDF por link temporário (aluno, orientador ou coordenação) |
| `POST /api/trabalhos/[id]/arquivo` | Aluno | Registra uma nova versão do PDF |
| `POST /api/trabalhos/[id]/enviar` | Aluno | Envia para revisão |
| `POST /api/trabalhos/[id]/revisao` | Orientador | Aprova ou devolve |
| `POST /api/trabalhos/[id]/publicacao` | Coordenador | Publica (licença e embargo) ou despublica |

## Como rodar localmente

### Pré-requisitos

- Node.js (versão LTS)
- Uma conta e um projeto no [Supabase](https://supabase.com)

### Passo a passo

1. **Clone o repositório e instale as dependências**

   ```bash
   git clone https://github.com/LeoSergio/repositorio-tcc-.git
   cd repositorio-tcc-
   npm install
   ```

2. **Crie o banco.** No painel do Supabase, abra o *SQL Editor* e rode o arquivo [`supabase/schema.sql`](supabase/schema.sql). Ele cria as tabelas, as regras de acesso (RLS), as permissões (GRANT), o bucket de PDFs e alguns cursos de exemplo.

3. **Desligue a confirmação de e-mail** (só para desenvolvimento): *Authentication → Sign In / Providers → Email → Confirm email*.

4. **Configure as variáveis de ambiente.** Copie `.env.example` para `.env.local`:

   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://SEU-PROJETO.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
   SUPABASE_SECRET_KEY=sb_secret_...
   ```

   > **Atenção:** a `SUPABASE_SECRET_KEY` ignora o RLS. Use apenas no servidor, nunca em variável `NEXT_PUBLIC_` e nunca a envie ao GitHub.

5. **Crie os usuários de teste.** Cadastre contas pelo próprio app (entram como aluno) e promova-as no *SQL Editor*:

   ```sql
   update public.perfis set papel = 'orientador'  where id = '<uuid do professor>';
   update public.perfis set papel = 'coordenador' where id = '<uuid da coordenação>';
   ```

6. **Inicie o servidor**

   ```bash
   npm run dev
   ```

   Acesse `http://localhost:3000`.

### Deploy na Vercel

1. Importe o repositório na Vercel (framework Next.js, sem mudar os comandos).
2. Cadastre as três variáveis de ambiente acima.
3. No Supabase, em *Authentication → URL Configuration*, coloque o endereço da Vercel em *Site URL* e em *Redirect URLs*.

## Contas para testes

- **Visitante e Aluno:** qualquer pessoa pode navegar pelo acervo público ou criar uma conta de aluno diretamente em `/cadastro`.
- **Orientador e Coordenador:** por segurança, as credenciais de demonstração desses perfis não ficam expostas neste repositório — são informadas diretamente na entrega para avaliação (ou podem ser criadas localmente via SQL conforme o passo a passo acima).

## Testes realizados

O roteiro completo está em [`docs/TESTES.md`](docs/TESTES.md). Resumo do que foi verificado:

| Verificação | Resultado |
|---|---|
| Fluxo completo: aluno envia, orientador devolve, aluno reenvia, orientador aprova, coordenação publica | [ ] |
| Aluno não enxerga o trabalho de outro aluno | [ ] |
| Aluno não consegue editar depois de enviar para revisão | [ ] |
| Aluno não consegue aprovar nem publicar (API responde 403) | [ ] |
| Visitante sem login não acessa `/painel` nem `/api/trabalhos` | [ ] |
| Trabalho com embargo não libera o download | [ ] |
| Trabalho sem autorização do autor não é publicado | [ ] |
| Devolver sem comentário é recusado | [ ] |
| Telas públicas e painel funcionam no celular | [ ] |

## Estrutura do projeto

```
middleware.js                 proteção de rotas e renovação da sessão
lib/
  supabase/                   clientes do Supabase (navegador, servidor, público e admin)
  server/                     acesso ao banco e regras usadas pela API e pelas páginas
  validacao.js, status.js     validação dos formulários e rótulos de status
app/
  (publico)/                  home, acervo, página de cada trabalho e "Sobre"
  (auth)/                     login e cadastro
  (restrito)/painel/          visão geral, meus trabalhos, revisões e gestão
  actions/                    Server Actions de autenticação (receita 20)
  api/                        rotas da API (receita 19)
components/                   interface reutilizável (acervo, trabalhos, painel, layout, auth)
supabase/
  schema.sql                  tabelas, RLS, triggers, permissões e bucket
docs/                         protótipos e roteiro de testes
```

## Limitações conhecidas

- Cada trabalho tem **um autor**. Trabalhos em dupla ou grupo ficam para uma próxima versão.
- Não há recuperação de senha nem e-mails automáticos de aviso.
- Não há tela de administração: os papéis de orientador e coordenador são definidos por SQL.
- Não há integração com o sistema acadêmico da instituição. A matrícula e outros dados cadastrais não são coletados.
- O projeto gratuito do Supabase é pausado depois de um período sem uso.

## Trabalhos futuros: do repositório de TCC a um acervo acadêmico geral

O fluxo (envio, revisão pelo orientador, publicação pela coordenação e consulta pública) serve para qualquer produção acadêmica. Há cursos em que o aluno não faz TCC, mas produz artigos, monografias e relatórios. A proposta é ampliar o sistema para atender também esses casos, e ela pode se tornar um projeto de extensão com a participação de coordenações de curso e da biblioteca.

Mudanças previstas:

- Campo "tipo de trabalho" (TCC, artigo, monografia, dissertação, tese, relatório), com filtro no acervo.
- Aceitar outros formatos de arquivo além de PDF (ex.: DOCX, ODT, código-fonte ou anexos complementares).
- Referência ABNT ajustada a cada tipo.
- Suporte a vários autores por trabalho.
- Campos extras para artigos (periódico, evento, DOI).
- Recuperação de senha e integração com o login institucional(SIGAA).
- Notificações por e-mail a cada mudança de status.
- Painel de estatísticas para a coordenação (trabalhos por curso, ano e tipo).

Para o projeto de extensão, um piloto com um curso que não tem TCC permitiria validar o fluxo com usuários reais e alinhar o sistema às normas da biblioteca (licenças, embargo, metadados).

## Aviso

Este é um projeto acadêmico. Não use trabalhos reais sem a autorização dos autores. Os dados de demonstração são fictícios.

## Licença

Veja o arquivo [`LICENSE`](LICENSE).
