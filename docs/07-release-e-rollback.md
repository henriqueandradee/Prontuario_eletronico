# Release, baseline publicada e rollback

> Baseline de referência: CTX-1.0 · PGC 3.3 (versionamento semântico),
> 6.4 (rollback), 8.2 (mudanças de alto risco), 9 (baselines e releases),
> 10 (auditoria).

## 1. Por que existe este documento

Até a baseline anterior o repositório integrava continuamente, mas **não
publicava versão**: não havia tag, Release nem forma de dizer "produção está
na versão X". Em um núcleo regulado isso quebra dois requisitos já acordados —
RNF-13 (evidência retida para auditoria) e RNF-14 (produção exige aprovação
formal registrada) — porque não há objeto auditável ao qual a aprovação se
refira.

## 2. Item de configuração "Release"

| Elemento | Onde vive | Quem produz |
|---|---|---|
| Tag `vX.Y.Z` | `refs/tags/` do repositório | desenvolvedor líder, a partir da `main` verde |
| Baseline verificada | artefato `evidencia-baseline-<tag>` (365 dias) | job `verificar` de `cd.yml` |
| Release publicada | aba **Releases**, selo `Latest` | job `publicar` de `cd.yml` |
| Aceite de produção | ambiente `production`, log da execução | job `producao` (revisor obrigatório) |

Versionamento semântico: `MAJOR` quebra contrato entre as trilhas (RNF-12),
`MINOR` entrega requisito funcional novo, `PATCH` corrige defeito sem mudar
contrato.

## 3. Fluxo de release (`.github/workflows/cd.yml`)

```
main verde ──> tag vX.Y.Z ──> verificar (lint + 76 testes + segurança)
                               └─> publicar (Release + selo Latest)
                                    └─> producao (portão de aprovação formal)
```

Dispara no push da tag. Nenhum passo de produção executa sem o aceite
registrado no ambiente `production`.

## 4. Fluxo de rollback (`.github/workflows/rollback.yml`)

Acionado manualmente em **Actions → Rollback → Run workflow**, recebendo a
tag de destino e o motivo (normalmente a Issue de incidente).

```
Rollback(tag, motivo) ──> validar (a tag existe? tem Release?)
                           └─> producao (aprovação formal)
                                ├─> reimplanta a baseline da tag
                                └─> devolve o selo Latest à tag
```

### Rollback não é `git revert`

| | Rollback (este workflow) | `git revert` |
|---|---|---|
| O que muda | o que está **implantado** em produção | o **histórico** da `main` |
| Histórico da `main` | intacto — o commit defeituoso continua lá | ganha um commit novo que desfaz o anterior |
| Velocidade | minutos: só reimplanta baseline já auditada | depende de PR, CI e merge |
| Quando usar | incidente em produção, precisa parar o sangramento agora | o defeito tem de sair da linha de desenvolvimento |

Os dois são complementares: o rollback restabelece o serviço, o `revert`
(ou um hotfix) limpa a `main` depois, com Issue e PR próprios.

## 5. Requisitos atendidos

| ID | Requisito | Implementação |
|---|---|---|
| RNF-15 | Toda versão em produção corresponde a uma Release publicada e verificada | `.github/workflows/cd.yml` |
| RNF-16 | É possível voltar produção para a baseline anterior com aprovação formal registrada | `.github/workflows/rollback.yml` |
