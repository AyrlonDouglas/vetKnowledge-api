# NestJS Start Template

Template opinado para iniciar projetos NestJS com o mínimo necessário de tooling: Biome para formatação e lint, Husky para ganchos de commit e Commitlint para padronizar mensagens. A ideia é clonar, renomear, começar a codar e manter um baseline consistente em qualquer novo serviço.

## Principais recursos

- ✅ **NestJS 11 + TypeScript** já configurado com `tsconfig-paths` e suporte a testes com Jest.
- ✅ **Biome 2.3.8** substitui ESLint/Prettier padrão: `npm run check` formata e corrige a base inteira.
- ✅ **Husky** com gancho `pre-commit` (roda `npm run check`) e `commit-msg` (executa o Commitlint).
- ✅ **Commitlint** usando `@commitlint/config-conventional` para manter histórico limpo.
- ✅ Estrutura mínima (`src/`, `test/`) pronta para ser adaptada a qualquer microserviço ou API.

## Requisitos

- Node.js 20+ (recomendado 22 LTS para alinhar com as tipagens usadas).
- npm (instalado com o Node).

## Como usar este template

1. Crie um novo repositório a partir deste diretório (clone ou use a opção *Use this template* do GitHub).
2. Atualize `package.json` (nome, descrição, author e license) e as informações de repositório remoto.
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Inicie o servidor em modo observação:
   ```bash
   npm run start:dev
   ```
5. Ajuste o domínio de negócio em `src/` conforme a necessidade do projeto.

## Scripts disponíveis

| Script              | Descrição                                                                 |
| ------------------- | ------------------------------------------------------------------------- |
| `npm run start`     | Sobe a aplicação em modo desenvolvimento simples.                         |
| `npm run start:dev` | Modo watch com reload automático.                                         |
| `npm run start:prod`| Executa o build gerado em `dist`.                                         |
| `npm run build`     | Compila o projeto TypeScript.                                             |
| `npm run test`      | Executa a suíte de testes unitários (Jest).                               |
| `npm run test:e2e`  | Executa testes end-to-end em `test/jest-e2e.json`.                        |
| `npm run test:cov`  | Gera relatório de cobertura.                                              |
| `npm run check`     | Comando central: roda o Biome com correções automáticas (`biome check`).  |

> Dica: configure o CI da sua organização para executar `npm run check` e `npm test` antes de permitir merges.

## Qualidade automatizada

- **Biome** (`biome.json`) concentra formatação, lint e organization de imports. O arquivo vem com regras minimamente rígidas (sem `var`, sem `any`, sem CommonJS) para pegar problemas cedo.
- **Husky** aciona `npm run check` no `pre-commit`, evitando que código mal formatado chegue ao repositório.
- **Commitlint** é disparado via `commit-msg` e impede mensagens fora do padrão convencional (`feat:`, `fix:`, etc.). Configure o template do seu editor para facilitar.

## Estrutura básica

```
src/
 ├─ app.controller.ts   # Controller de exemplo
 ├─ app.service.ts      # Camada de serviço simples
 └─ main.ts             # Bootstrap NestJS
test/
 └─ app.e2e-spec.ts     # Esqueleto para testes e2e
```

Sinta-se livre para remover a lógica exemplar e substituir pelo domínio real assim que iniciar o projeto.

## Próximos passos sugeridos

- Definir variáveis de ambiente (`.env`) e configurar `ConfigModule`.
- Ajustar o `Dockerfile`/`docker-compose` (se necessário).
- Adicionar pipelines de CI.
- Escolher uma licença (o projeto está como `UNLICENSED` por padrão).

## Licença

Este template é distribuído como **UNLICENSED**. Atualize o campo `license` em `package.json` conforme a política da sua organização antes de publicar.
