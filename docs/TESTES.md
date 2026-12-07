# Roteiro de testes

Teste em `http://localhost:3000` (com `npm start`, depois de `npm run build`) e também no endereço publicado. Use uma janela anônima para o visitante.

## 1. Compilação

```bash
npm run build
npm run lint
```

## 2. Fluxo completo com as três contas

| # | Quem | Ação | Esperado | OK |
|---|---|---|---|---|
| 1 | Aluno | Novo trabalho só com título, salvar rascunho | Aparece em "Rascunhos" no painel | [ ] |
| 2 | Aluno | "Salvar e enviar" sem PDF ou resumo | Mensagem de erro em português | [ ] |
| 3 | Aluno | Completar, anexar PDF, marcar a autorização e enviar | Status "Em revisão", comprovante com protocolo, versão v1 | [ ] |
| 4 | Orientador | Abrir Revisões, abrir o PDF, devolver **sem** comentário | Recusa pedindo o motivo | [ ] |
| 5 | Orientador | Devolver com comentário | Sai da lista de pendentes | [ ] |
| 6 | Aluno | Ver o comentário, trocar o PDF, reenviar | "Em revisão", versão v2 | [ ] |
| 7 | Orientador | Aprovar | Status "Aprovado" | [ ] |
| 8 | Coordenador | Publicar com licença | Vai para "Publicados" | [ ] |
| 9 | Visitante | Buscar, abrir o trabalho e baixar o PDF | Aparece e baixa | [ ] |
| 10 | Coordenador | Despublicar | Some da busca | [ ] |

## 3. Segurança

Sem login:

```bash
curl -i https://repositorio-tcc-seven.vercel.app/painel
curl -i https://repositorio-tcc-seven.vercel.app/api/trabalhos
```

| # | Teste | Esperado | OK |
|---|---|---|---|
| 1 | `/painel` sem login | Redireciona para `/login` | [ ] |
| 2 | `/api/trabalhos` sem login | 401 | [ ] |
| 3 | Aluno B abre `/painel/meus-trabalhos/<id do aluno A>` | 404 | [ ] |
| 4 | Aluno abre `/painel/revisoes` e `/painel/gestao` | Volta para `/painel` | [ ] |
| 5 | Orientador 2 abre trabalho de aluno que não orienta | 404 | [ ] |
| 6 | Aluno chama `POST /api/trabalhos/<id>/revisao` (console) | 403 | [ ] |
| 7 | Aluno chama `POST /api/trabalhos/<id>/publicacao` (console) | 403 | [ ] |
| 8 | Aluno edita (`PUT`) trabalho já enviado para revisão | 404 | [ ] |
| 9 | Publicar trabalho sem autorização do autor | Recusado com mensagem | [ ] |
| 10 | Publicado com embargo futuro: download | Sem botão; `/api/acervo/<id>/download` retorna 403 | [ ] |
| 11 | Download de trabalho que não está publicado | 404 | [ ] |

Exemplo para o console do navegador (logado como aluno, com o id de um trabalho):

```js
fetch('/api/trabalhos/ID/revisao', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ decisao: 'aprovado' }),
}).then((r) => r.status)
```

## 4. Visual

| # | Teste | OK |
|---|---|---|
| 1 | Home, acervo, página do trabalho e login em largura de celular (390 px) | [ ] |
| 2 | Painel com menu lateral e menu hambúrguer no celular | [ ] |
| 3 | Busca por palavra do resumo, filtros de curso e ano, clique em palavra-chave | [ ] |
| 4 | `/acervo/abc` mostra a tela de erro | [ ] |
| 5 | Ao navegar do painel para `/acervo` logado, cabeçalho mostra "Meu Painel" e "Sair" | [ ] |

## 5. Antes de entregar

- [ ] `git ls-files | grep -i env` mostra só `.env.example`
- [ ] Nenhuma chave aparece no repositório
- [ ] Contas de teste antigas ou com senha exposta foram apagadas ou trocadas
- [ ] Dados de demonstração com nomes fictícios e 4 ou 5 trabalhos publicados
- [ ] Site abre normalmente (o projeto gratuito do Supabase pausa sem uso)
