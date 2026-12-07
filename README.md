# Plataforma de Entregas: GPN

Trabalho em grupo da disciplina **Gerência de Processos de Negócio**, do curso de Bacharelado em Sistemas de Informação do Ifes.
O tema escolhido é o **7: Plataforma de entregas (pedidos, restaurantes, entregadores e clientes)**.
A entrega é em **07/12/2026**.

Repositório: https://github.com/luanotoni/gpn-plataforma-entregas

## Integrantes

- Luan Oliveira
- Gabriele Modesto
- Danilo Pimenta
- Guilherme Costa

## Artefatos

| Artefato | Onde está |
|---|---|
| Relatório final | `relatorio/GPN - Trabalho em Grupo - Plataforma de Entregas (Tema 7).pdf` (no AVA vai dentro do ZIP e também como PDF separado) |
| Modelos BPMN editáveis (BPMN 2.0 XML) | `processos/bpmn/` |
| Exportações dos diagramas (PNG e SVG) | `processos/imagens/` |
| Slides da apresentação (PDF e PPTX) | `apresentacao/` |
| Protótipos de interface | [Figma](https://press-dash-03238535.figma.site/) e `prototipos/` |
| Sistema navegável (P2, P4, P5, P6 e P8) | https://rotarango-demo.vercel.app/ ([código](https://github.com/guihocosta/rotarango-demo)) |

## Processos

| ID | Processo | Responsável |
|---|---|---|
| P1 | Credenciamento de restaurante | Gabriele Modesto |
| P2 | Cadastro e aprovação de entregador | Guilherme Costa |
| P3 | Gestão de cardápio e disponibilidade | Gabriele Modesto |
| P4 | Realização do pedido e pagamento | Luan Oliveira |
| P5 | Aceite e preparo do pedido | Danilo Pimenta |
| P6 | Despacho e execução da entrega | Guilherme Costa |
| P7 | Cancelamento, ocorrência e reembolso | Danilo Pimenta |
| P8 | Repasse financeiro | Luan Oliveira |
| C1 | Colaboração (Cliente, Plataforma, Restaurante, Entregador, Gateway, Banco) | Luan Oliveira |
| V1 | Visão conceitual (módulos, dados e integrações, seção 7.2) | Luan Oliveira |

Os subprocessos de P2 e P6 têm imagem própria em `processos/imagens/` (arquivos com `--` no nome).

## Partes comuns

| Integrante | Parte comum |
|---|---|
| Luan Oliveira | Colaboração BPMN, matriz de rastreabilidade e repositório |
| Gabriele Modesto | Modelo de negócio (Canvas, escopo e regras) |
| Danilo Pimenta | Histórias de usuário e requisitos |
| Guilherme Costa | Figma e mapa de navegação |

Cada integrante faz a descrição, o BPMN, a validação (traces) e as telas dos próprios processos.

## Estrutura do ZIP de entrega

O relatório vai no AVA dentro do ZIP e também como PDF separado.

```
relatorio/      # relatório final em PDF
processos/      # .bpmn + imagens
apresentacao/   # slides em PDF e PPTX
prototipos/     # capturas das telas
README.md       # este arquivo
```

## Como acessar

- Relatório: `relatorio/GPN - Trabalho em Grupo - Plataforma de Entregas (Tema 7).pdf`.
- Diagramas: abrir os `.bpmn` de `processos/bpmn/` no [bpmn.io](https://demo.bpmn.io) ou no Camunda Modeler; as imagens estão em `processos/imagens/`.
- Protótipo: link do Figma acima, sem login. O sistema navegável também abre direto no navegador.
