# Psicosfera — Base de Roteiros e Insights

Repositório de trabalho do canal **Psicosfera** (Guilherme H. P. Cavallin).
Foco principal: **YouTube**. Secundário: Instagram.

## O que este repositório é

Uma memória de longo prazo. O chat esquece; isto não. Todo insight sobre
postagem, todo roteiro concorrente analisado e toda fórmula extraída fica aqui.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `canal/` | Posicionamento, público, tom de voz, formatos, histórico de performance |
| `insights/` | Log cronológico de ideias e aprendizados (um arquivo por ano) |
| `roteiros/concorrentes/` | Matéria-prima: roteiros/transcrições que deram certo, com dados |
| `roteiros/analises/` | Engenharia reversa de cada referência (estrutura, não texto) |
| `roteiros/meus/` | Roteiros produzidos para o canal |
| `metodo/` | Fórmulas acumuladas e o processo de transformar referência em roteiro |

## Regras de trabalho (para o Claude e para o Guilherme)

1. **Copia-se arquitetura, nunca texto.** Da referência se extrai estrutura,
   ritmo, tipo de gancho, onde os loops abrem e fecham. Frases, exemplos,
   metáforas e casos são sempre originais. Nada de reescrita disfarçada.
2. **Sem dados de performance, não é referência.** Um roteiro só entra em
   `concorrentes/` com pelo menos views + data + inscritos do canal. Views
   absolutas sem contexto de tamanho de canal enganam.
3. **Um caso não é padrão.** Uma fórmula só sobe para `metodo/formulas.md`
   depois de aparecer em **3+ referências** do mesmo formato. Antes disso é
   hipótese, e fica marcada como tal.
4. **Toda análise separa o que é padrão do que é idiossincrasia** do criador
   (cacoetes, personagem, produção). O que não é replicável não vira fórmula.
5. **Roteiro novo declara sua linhagem.** Todo arquivo em `roteiros/meus/`
   aponta quais referências e qual fórmula o originaram, para depois dar pra
   medir se a fórmula funciona no canal ou não.
6. **Feedback loop obrigatório.** Roteiro publicado volta ao arquivo com os
   números reais (CTR, retenção 30s, retenção média, views 48h). Sem isso o
   sistema vira achismo bonito.

## Como o Guilherme alimenta o sistema

Cola no chat a transcrição + os dados da ficha (`roteiros/concorrentes/_TEMPLATE.md`)
e diz "adiciona como referência". O Claude cria o arquivo da referência, a
análise correspondente e atualiza as fórmulas se houver padrão novo.
