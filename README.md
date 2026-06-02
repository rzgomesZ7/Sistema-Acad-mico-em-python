# 🎓 Sistema Acadêmico Modularizado

Este é um sistema em linha de comando desenvolvido em **Python** para gerenciar o histórico acadêmico de um estudante durante o semestre. O programa adota conceitos fundamentais de desenvolvimento de software, incluindo **modularização por funções**, **estruturas de repetição controladas por loops (`for` e `while`)**, e **validação rigorosa de entradas de dados (tratamento de erros)**.

## 🚀 Funcionalidades

- **Cadastro Dinâmico:** Permite definir quantas disciplinas o usuário deseja cadastrar no início da execução.
- **Validação de Dados:** Impede a inserção de dados inválidos (como notas fora do intervalo de 0 a 10, frequências fora de 0% a 100% ou caracteres de texto onde números são esperados).
- **Processamento Automatizado:** Calcula a média simples de duas notas por disciplina e define o status de aprovação.
- **Relatório Final Formatado:** Exibe uma tabela organizada com o resumo de cada matéria e calcula a média geral obtida no semestre.

## 📊 Critérios de Avaliação Acadêmica

O programa utiliza constantes internas para avaliar o desempenho do estudante, seguindo as regras básicas:

| Critério | Valor Mínimo | Situação se Não Atingido |
| :--- | :--- | :--- |
| **Presença** | `75%` | REPROVADO POR FALTA |
| **Média** | `6.0` | REPROVADO POR NOTA |

> 📌 **Aprovação:** O aluno só é considerado **APROVADO** se cumprir ambos os requisitos simultaneamente.

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3
- **Paradigma:** Estruturado e Modularizado
- **Tratamento de Exceções:** Blocos `try-except` para prevenção de falhas em tempo de execução (`ValueError`).

## 📁 Estrutura de Funções do Código

O código está dividido de maneira lógica para facilitar a manutenção e legibilidade:

1. `calcular_nota_disciplina(notas)`: Recebe uma lista de notas e retorna a média aritmética simples.
2. `verificar_situacao(media, presenca)`: Aplica as regras de negócio para determinar o status final do aluno.
3. `cadastrar_disciplinas(quantidade)`: Responsável pela interface de captura, validação e estruturação dos dados em dicionários (`dict`).
4. `gerar_relatorio_final(historico_escolar)`: Imprime o layout da tabela e resume a média global do período.

## 💻 Como Executar o Projeto

### Pré-requisitos
Certifique-se de ter o Python 3 instalado em sua máquina. Você pode verificar rodando:
```bash
python --version
