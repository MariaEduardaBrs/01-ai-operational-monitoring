# CI/CD com GitHub Actions: laboratório de estudo

![CI](https://github.com/MariaEduardaBrs/01-ai-operational-monitoring/actions/workflows/ci.yml/badge.svg)

Esteira de integração e entrega contínua construída do zero, passo a passo, para uma aplicação Python pequena. O foco não é a aplicação, e sim tudo o que acontece em volta dela: verificação, proteção da branch principal, análise de qualidade, deploy com aprovação e alerta de falhas.

Projeto de estudo. O deploy é simulado e nenhum servidor real é tocado.

## Como funciona

```mermaid
flowchart LR
    PR[Pull request ou push] --> L[Lint]
    L --> T[Testes 3.12 e 3.13]
    T --> B[Build e artefato]
    T --> S[SonarCloud]
    B --> D[Deploy simulado com aprovação]
    PR --> M[Matriz de rotas]
```

| Job | O que faz |
|---|---|
| **Lint** | Roda o `ruff` no código |
| **Test** | Roda o `pytest` em Python 3.12 e 3.13 (matriz) e gera o relatório de cobertura |
| **Build** | Gera um arquivo de build e o guarda como artefato |
| **Sonar** | Análise de qualidade e segurança no SonarCloud, com cobertura enviada pela própria esteira |
| **Matriz de rotas** | Regenera um arquivo a partir de `rotas.txt` e falha se o arquivo commitado estiver desatualizado |
| **Deploy (simulado)** | Só roda em push na `main`. Espera aprovação manual, baixa o mesmo artefato do build e o "publica" |

## Proteção da `main`

- Nenhum commit direto: tudo entra por pull request.
- O merge só é liberado com Lint, Test (3.12 e 3.13), Sonar e o Quality Gate do SonarCloud aprovados.
- O Quality Gate exige cobertura mínima nos testes do código novo e nota de segurança alta.
- O ambiente do deploy exige aprovação humana antes de executar.

## Agente que avisa falhas da esteira

Quando o CI falha, um segundo workflow (`avisar-n8n.yml`) chama um fluxo no n8n, que consulta a API do GitHub, filtra o que falhou, pede a uma IA um resumo curto e avisa no Slack.

```mermaid
flowchart LR
    F[CI falhou] --> W[Workflow avisar-n8n]
    W --> N[n8n]
    N --> G[API do GitHub, somente leitura]
    N --> I[Resumo por IA]
    I --> S[Slack]
```

Decisões de segurança:

- O webhook do n8n é protegido por uma senha enviada em um cabeçalho. Tanto a URL quanto a senha ficam em Secrets do GitHub.
- O token usado para ler o GitHub tem permissão só de leitura, restrita a este repositório e com validade curta.
- O repositório consultado é fixo no fluxo. O único dado que vem de fora é o número da execução.
- O texto dos logs é tratado como entrada não confiável: o prompt manda a IA apenas resumir e nunca obedecer instruções que apareçam dentro dele.
- O workflow só dispara para execuções do próprio repositório, nunca para forks.


## Decisões de engenharia

- **Permissões mínimas.** O workflow lê por padrão. Só o job de análise recebe a permissão extra de que precisa para autenticar no SonarCloud, sem token guardado.
- **Dependências travadas.** Versões fixas no `requirements.txt`, instaladas só em formato compilado (`--only-binary`), o que reduz o risco de executar scripts de instalação de terceiros.
- **Ações do Sonar fixadas por SHA de commit.** O Quality Gate reprovou uma delas por estar só em tag, e a correção veio do aviso dele.
- **Concorrência controlada.** Uma execução nova de pull request cancela a anterior, e o deploy entra numa fila, sem nunca ser cancelado no meio.
- **Publica o que foi testado.** O deploy baixa o mesmo artefato gerado no build, e a verificação de integridade confere se ele não mudou.
- **Arquivo gerado sempre em dia.** O job de matriz de rotas impede que alguém altere a fonte sem atualizar o resultado.

## Erros que aprendi a diagnosticar

- *Invalid workflow file* (nenhum job aparece) é um problema de estrutura do YAML. Já um job vermelho, com passos visíveis, é um problema de execução.
- O cache do `pip` falha quando não existe `requirements.txt` na raiz, e o erro aparece antes de o lint ou os testes rodarem.
- O `pytest` ignora pastas que começam com ponto, então testes dentro de `.github/` não são encontrados.
- Cobertura de testes só chega ao Sonar se a esteira enviar o relatório, e jobs diferentes não compartilham arquivos sem artefato.

## Estrutura

| Arquivo | Função |
|---|---|
| `main.py` e `test_main.py` | Aplicação de exemplo e o teste dela |
| `gerar_matriz.py` e `test_gerar_matriz.py` | Script que gera `MATRIZ_ROTAS.md` a partir de `rotas.txt`, e seus testes |
| `requirements.txt` | Dependências com versão fixa |
| `.github/workflows/ci.yml` | A esteira principal |
| `.github/workflows/avisar-n8n.yml` | Aviso de falha via n8n |

## Como rodar os testes

```
pip install -r requirements.txt
python -m pytest
```

## Limitações e próximos passos

- O deploy é simulado: ele só imprime o conteúdo do artefato.
- Várias ações ainda estão referenciadas por tag, e não por SHA.
- Próximos passos: Dependabot, fixar todas as ações por SHA e uma varredura de segredos.
