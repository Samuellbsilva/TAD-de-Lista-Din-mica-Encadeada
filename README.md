# MyLinkedList - Implementação de Lista Encadeada Genérica

Esta biblioteca fornece uma estrutura de dados de Lista Encadeada Simples (Singly Linked List) desenvolvida em Java, focada em eficiência de memória e manipulação dinâmica de elementos.

## Arquitetura

O projeto utiliza o conceito de Programação Orientada a Interfaces, separando a definição do comportamento da sua implementação física.

- **MyList<T>**: Interface genérica que define o contrato de operações de lista.
- **MyLinkedList<T>**: Implementação que utiliza a classe interna estática `Node<T>` para gerenciar o encadeamento de dados.

## Funcionalidades

### Inserção
- `addFirst(T item)`: Insere no início. Complexidade O(1).
- `addLast(T item)`: Insere no fim da lista.
- `insertAt(int i, T item)`: Insere em índice específico.
- `addSorted(T element)`: Insere mantendo a ordenação.

### Remoção
- `removeFirst()` / `removeLast()`: Remove elementos das extremidades.
- `removeAt(int i)`: Remove por índice.
- `remove(T item)`: Remove por referência de objeto.
- `clear()`: Reinicializa a lista.

### Consulta
- `get(int i)`: Recupera o dado em uma posição.
- `find(T item)`: Localiza o índice de um elemento.
- `size()`: Retorna o total de nós ativos.

## Vantagens desta Implementação

1. **Crescimento Dinâmico**: Diferente de arrays estáticos, a `MyLinkedList` não sofre com falta de espaço ou necessidade de redimensionamento (resize), alocando memória apenas quando necessário.
2. **Eficiência em Inserções**: Ideal para aplicações que exigem muitas inserções no início ou meio da estrutura, onde arrays teriam performance degradada devido ao deslocamento de memória.
3. **Tipagem Segura**: O uso de Generics (`<T>`) permite que a lista armazene qualquer tipo de objeto mantendo a segurança em tempo de compilação.