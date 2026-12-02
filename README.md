# GAG Skills

Skills compartilhadas da GAG para uso com agentes.

## Importar pelo GitHub

Cole esta origem no importador de skills e selecione `gag-r2-barcode`:

```text
github:Lecabe-Tech-Company/gag-skills
```

## Ficha R2 por código de barras

A [gag-r2-barcode](skills/gag-r2-barcode/SKILL.md) consulta o equipamento no Renew IT e gera uma ficha PNG em inglês, com a identidade visual da GAG, as categorias C e F e as evidências do laudo e do SKU.

Para usar no Codex, coloque a pasta inteira `skills/gag-r2-barcode` no diretório pessoal de skills, normalmente `~/.codex/skills/`. Em um novo chat, peça **“Gere a ficha R2 para o CB <código de barras>”**. A consulta requer acesso de leitura ao Renew IT de produção pelo Plugway. O PNG é renderizado localmente em Chromium ou Edge.

As [regras de avaliação](skills/gag-r2-barcode/references/grading.md) explicam como atribuir cada categoria e quando marcar a avaliação como pendente.
