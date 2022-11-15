## Estruturas de Dados
### No contexto geral, qual a importância de cada tipo de estrutura de dados citada na apresentação no dia a dia dos programadores? Cite exemplos. 
Estruturas de Dados Lineares : Arrays, Linked Lists, Stacks, Queues e tabelas Hash

Arrays - São estruturas que comportam um número fixo de valores do mesmo tipo, sua principal finalidade é guardar as informações de modo ordenado. Por ocuparem menos espaço de memória, é uma estrutura mais compacta. Isso faz com que seja uma estrutura de dados mais eficiente quando o desenvolvedor tenta acessar seus valores. Um exemplo de uso seria para guardar os nomes de alunos presentes numa sala de aula.

Stacks (Pilhas) - É um tipo de estrutura de dados sequencial baseada no conceito "Last in First Out'', onde o último elemento que entra é o primeiro a sair. Um exemplo de uso de stacks num sistema seria a organização de páginas web ou ainda nos mecanismos de desfazer/refazer de editores de texto.

Queues (Filas) -  É um tipo de estrutura de dados sequencial baseada no conceito "First in First out"', onde o primeiro elemento a entrar é o primeiro a sair. Arrays e listas podem ser utilizados para criar filas. No dia a dia, podem ser implementadas na troca de mensagens entre computadores numa rede ou ainda no controle de documentos para impressão.

Tabelas Hash -  Tabelas Hash (ou hashtables) são estruturas que utilizam funções hash, funções matemáticas em que através de uma chave, um valor identificador, é gerado um inteiro hash, que é um índice válido em um array. Usando essa função, é possível mapear as chaves para os índices do array e então armazenar objetos. Os objetos, nesse caso, são chamados de valores. Assim, na tabela, é armazenado os pares <chave, valor>. No dia a dia, as tabelas hash são úteis quando é desejado que sejam armazenados valores em índices que normalmente seriam extremamente altos e causariam grande desperdício de memória se fossem utilizadas tabelas de acesso direto (array comum, em que a chave seria diretamente o índice do array, sem conversão).
 
Linked List (Lista Encadeada) - É uma sequência de dados conectados por links , onde cada dado é um nó com um ponteiro que aponta para o próximo. Não estão necessariamente alocados de forma sequencial, por isso são úteis quando não se sabe quantos elementos a lista terá ou ainda caso seja necessário adicionar um valor numa posição específica desejada. Logo, poderá ser usada caso um desenvolvedor deseje fazer uma lista com valores que podem entrar posteriormente em diferentes posições. 

Estrutura de Dados Não-Lineares: Árvores e variações de árvores

Árvores - Estrutura que organiza dados de forma hierárquica. Cada dado é armazenado em nós organizados em posições de nós filhos e pais, sendo o nó que inicia a árvore chamado de raiz e os últimos nós que não possuem filhos são as folhas.

Árvores Binárias - Árvore em que cada nó possui no máximo dois nós filhos.As árvores binárias são úteis quando precisam ser tomadas decisões bidirecionais em cada ponto de um processo. Como por exemplo para a codificação de Huffman, que faz compressão de dados ou ainda para a criação de árvores de roteamento para tráfego de rede.

Árvore Binária de Busca - árvore na qual onde todos os nós da subárvore esquerda possuem um valor inferior ao nó raiz, ou sejam o primeiro nó da árvore, e todos os nós da subárvore direita possuem um valor superior ao nó raiz. Pode ser usada em aplicativos de pesquisa em que os dados entram e saem constantemente.

## Stacks & Queues
### Por que e quando deve-se usar Stack ou Queue ao invés de Arrays ou Lists? 
* Eles ajudam a gerenciar dados de uma maneira mais específica do que Arrays ou Listas;
* Poupam tempo no momento de debug (ou depuração),  pois você não precisa se perguntar se alguém inseriu um elemento no meio da lista;
No geral:
* Use uma fila quando você quiser tirar coisas na ordem em que você as colocou (FIFO);
* Use uma pilha quando você quiser tirar coisas na ordem inversa em que você as colocou;
* Use uma lista quando você quiser tirar qualquer coisa, não importando quando você a colocou;

### Por que Stack ou Queue são úteis em termos de complexidade de tempo?
Porque adicionar ou remover itens de pilhas ou filas demoram tempo constante, pois você sabe exatamente onde eles estão e não precisa atravessar toda a estrutura para adicionar algo.

## Hashtables
### Conforme o tamanho do input aumenta, como isso afeta a eficiência de um algoritmo?
O(N) - Linear: O código atravessa a hashtable apenas uma vez, que contém N elementos.

### Conforme o tamanho do input aumenta, como isso afeta o espaço de um algoritmo? 
O(N) - Linear: O código armazena apenas uma hashtable em memória, que contém todos os N elementos dados.
