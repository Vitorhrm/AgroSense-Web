# AgroSense Web

Projeto React, TypeScript e Vite exportado do Figma Make. A demonstração usa dados fictícios e abre no navegador. O repositório contém o código-fonte e os testes. O comando de build gera a pasta `dist`.

## Abrir a demonstração

Abra o PowerShell nesta pasta. São necessários Node.js, pnpm e Microsoft Edge.

```powershell
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
pnpm preview --host 127.0.0.1 --port 5180 --strictPort
```

Abra [http://127.0.0.1:5180/](http://127.0.0.1:5180/) e clique em **Entrar na demonstração**. Se o link já abrir, o servidor está rodando.

## Onde estão os testes

| Arquivo | Comando | Resultado registrado |
| --- | --- | --- |
| `tests/dispositivos.test.tsx` | `pnpm test:unit` | 5 aprovados |
| `tests/app-integracao.test.tsx` | `pnpm test:integration` | 14 aprovados |
| `teste-navegador.cjs` | `pnpm test:e2e` | 4 aprovados, 1 reprovado |

Mantenha o servidor aberto em outro terminal para rodar a caixa-preta no Edge. A reprovação é intencionalmente visível na suíte. O cartão Fazenda Sul abre Talhão Norte.

Use `pnpm coverage` para calcular a cobertura de unidade e integração. O Vitest gera `coverage/coverage-summary.json`. As capturas da execução fazem parte do relatório entregue.
