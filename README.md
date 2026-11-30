# Radar Hackathon & Bootcamp

Radar de oportunidades para os alunos do Curso de Informática do **IFS Campus Tobias Barreto**: OBI, NASA Space Apps Challenge e bootcamps on-line gratuitos, com nível de ensino e regra de idade em cada evento.

Site (atualiza em até 5 minutos após cada envio): https://script.google.com/macros/s/AKfycbxO-k0v7Mr2QQvCRTXUUR-NUbQ04885zXJK6rN91D-pFef0uurl87C1AjGr1_Czb0VZCQ/exec

Cópia no GitHub Pages (pode demorar mais para atualizar): https://ebersantana.github.io/rotatech/

O site principal roda em um Google Apps Script que lê `index.html` e `oportunidades.json` direto deste repositório.

## Arquivos

- `index.html`: o sistema (radar, painel, meus eventos, alunos, ranking).
- `oportunidades.json`: a lista de oportunidades mostrada no radar. Para atualizar o radar, basta editar este arquivo.

## Como os dados funcionam

- **Radar:** vem do `oportunidades.json` deste repositório e é igual para todo mundo.
- **Meus eventos, alunos e ranking:** ficam salvos só no navegador de quem usa. Use a aba **Dados** para copiar e importar o backup.

## Campos de cada oportunidade

`nome`, `grupo` (`obi`, `spaceapps` ou `bootcamp`), `tipo`, `situacao` (`inscricoes`, `confirmado` ou `previsto`), `quando`, `ordem` (AAAA-MM-DD), `local`, `uf`, `regiao`, `niveis` (`medio`, `subsequente`, `superior`), `idade`, `inscricoes`, `publico`, `nota`, `fonte`, `fonteNome` e `visto`.

---

Prof. Eber Santana · [@prof.ebersantana](https://www.instagram.com/prof.ebersantana/)
