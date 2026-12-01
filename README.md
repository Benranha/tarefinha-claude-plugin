# Tarefinha para o Claude

Plugin que conecta o Claude ao [Tarefinha](https://tarefinha.app.br), o app de tarefas da casa para crianças.

Com ele, o responsável usa o Claude para ver a semana das crianças, esvaziar a Fila de aprovação, montar a rotina e cuidar de tarefas e prêmios.

## Instalar (Claude Code)

```bash
claude plugin marketplace add Benranha/tarefinha-claude-plugin
claude plugin install tarefinha@tarefinha
```

Na primeira vez, o Claude abre a tela "Deixar o Claude usar o Tarefinha?". Entre com sua conta de responsável e toque em Permitir.

## Claude.ai e apps

Em Conectores, adicione um conector personalizado com a URL `https://tarefinha.app.br/api/mcp`.

## O que vem dentro

- Conector: `https://tarefinha.app.br/api/mcp`
- Skills: `fila-do-dia`, `montar-rotina`, `ajustar-tarefas`, `resumo-da-semana`

## Importante

As mudanças valem na hora. Apagar uma tarefa apaga o histórico dela. Para desconectar, abra Família no painel e toque em Desconectar.

Suporte: contato@tarefinha.app.br
