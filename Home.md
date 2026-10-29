  Bem vindo á base do projeto!

🏗️ Estrutura Arquitetural do Sistema
O rascunho divide explicitamente o problema em duas camadas fundamentais do desenvolvimento de software:
1. Camada de Interface com o Usuário (UI / Terminal)
A metade esquerda da folha mapeia o fluxo de interação do usuário através de um Menu Interativo via Console.
Padrão de Entrada: O sistema roda em um loop contínuo (CLI), aguardando uma entrada numérica (1 a 4) para disparar os eventos do sistema.
UX Linear: Oferece comandos diretos e isolados para manipulação de uma coleção de dados em memória dinâmica (uma lista/vetor).
2. Camada de Modelagem de Dados (Entidades)
A metade direita da folha define as regras de negócio para a estrutura dos dados (Model):
Normalização: A observação "Apenas nome no singular e descritivo" é uma boa prática clássica de programação orientada a objetos (POO), indicando que a classe deve representar a blueprint de uma única entidade (ex: Produto e não Produtos).
Abstração de Propriedades (Atributos): Define as características intrínsecas que diferenciam cada item dentro da aplicação:
Identificador Semântico: Atributo nome (com a nota expressa "facilitar a identificação").
Métrica Quantitativa: Atributo valor (representando o custo ou preço).
Classificação Categórica: Atributo gênero (usado para tipificar ou agrupar os produtos por nicho).
🛠️ Requisitos Funcionais Identificados
RF01 (Inserção): O sistema deve permitir instanciar um novo objeto com nome, valor e gênero, e inseri-lo no final da lista.
RF02 (Recuperação): O sistema deve iterar sobre a lista e exibir todos os registros na tela.
RF03 (Deleção): O sistema deve localizar um registro na lista (geralmente por índice ou nome) e removê-lo da memória.