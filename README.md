# 🍕 PizzAI — Recomendador Inteligente de Pizzas

Projeto de portfólio: um sistema de recomendação que descobre a pizza ideal
para cada pessoa a partir de 5 perguntas simples.

## O que o projeto faz

O usuário responde sobre gosto (doce/salgada), proteína preferida, para quem é
a pizza, orçamento e estilo (clássico ou ousado). O algoritmo calcula a
compatibilidade de cada pizza do cardápio com o perfil e devolve as 3
melhores, com a porcentagem de compatibilidade e o motivo de cada escolha.
Também é possível explorar o cardápio completo com filtros.

## Como a "IA" funciona

Sistema de recomendação por **pontuação ponderada**:

| Critério | Peso |
|----------|------|
| Tipo (doce/salgada) | 40 |
| Proteína preferida | 30 |
| Faixa de preço | 15 |
| Estilo (clássico/diferente) | 15 |

Cada pizza tem atributos. A pontuação de 0 a 100% é a soma dos pesos dos
critérios atendidos. É o mesmo princípio dos recomendadores de Netflix e
iFood, em versão simples e explicável.

## Tecnologias

- HTML5, CSS3 e JavaScript puro (sem frameworks)
- Lógica de recomendação em JavaScript (pontuação ponderada)
- 100% front-end: abre no navegador, sem servidor

## Como rodar

1. Baixe ou clone este repositório
2. Abra o arquivo `index.html` no navegador
3. Responda o quiz e veja sua recomendação

Ou publique no GitHub Pages: Settings → Pages → Deploy from branch.

## Estrutura

```
pizzai/
├── index.html   # App completo (interface, estilo e lógica em um só arquivo)
└── README.md    # Esta documentação
```

## Próximos passos (evolução do projeto)

1. Salvar avaliações dos usuários e ajustar os pesos com os dados reais
2. Treinar um modelo de machine learning (scikit-learn) com as avaliações
3. Adicionar login e histórico de pedidos
4. Conectar com WhatsApp para pedir a pizza recomendada

## Autor

Matheus Rocha de Oliveira — pizzaiolo e programador em formação, com foco
em inteligência artificial.

- GitHub: https://github.com/matheusrdo-dev
- Instagram: https://instagram.com/matheusrocha.dev
