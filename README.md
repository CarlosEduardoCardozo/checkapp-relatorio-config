# Checkapp — Config de Relatórios (embed)

Página standalone (HTML puro, sem build) pra configurar o envio periódico de relatórios por
WhatsApp (atendimentos / finanças / estoque) de um consultório. Feita pra ser embedada via
`<iframe>` dentro do Bubble — não tem login, não depende do painel admin (`checkapp-admin`),
é um projeto completamente separado.

## Como embedar no Bubble

Coloca um elemento HTML/iframe na tela de configurações, com o `src` assim:

```
https://SEU-DOMINIO.vercel.app/?consultorio_id=<id do consultório>&usuario_id=<id do usuário, opcional>
```

Troque `<id do consultório>` por um campo dinâmico do Bubble (o `_id` do consultório logado).

## Deploy

Site 100% estático (um `index.html`), sem dependências, sem passo de build. Qualquer host
estático serve — Vercel: importar este repo, sem configuração nenhuma (detecta como estático
automaticamente).

## Backend

Fala direto com a Edge Function `relatorio-config` (projeto Supabase `vnnctnrcuxwdefwibjhp`),
que lê/grava na tabela `checkapp_relatorio_config`. A anon key usada aqui é pública por design
(mesma exposta no painel React `checkapp-admin`).
