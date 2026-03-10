# 4 - Análise sintática com árvore

## 4.1 - Árvore Sintática Abstrata

A Árvore Sintática Abstrata (_Abstract Syntax Tree_ - AST) é uma representação estrutural que captura a lógica do programa de forma hierárquica. Ela organiza as operações e suas relações, servindo como base para as etapas subsequentes da compilação, como a análise semântica, a geração de código intermediário e a otimização.

Abaixo é apresentada a AST gerada a partir de um código-fonte. A organização dessa árvore guarda tanto as operações quanto a ordem com que elas devem ser executadas. O funcionamento desejado para a operação `ou`, por exemplo, é que ela só seja aplicada depois que os seus operandos à esquerda e à direita sejam resolvidos. É possível implementar esse comportamento porque esses operandos estão mais fundos na árvore, ou seja, esse funcionamento está gravado na hierarquia da árvore.

Abaixo é apresentada a AST gerada a partir do código-fonte. A estrutura dessa árvore preserva tanto as operações quanto a precedência em que devem ser executadas. O comportamento da operação ou, por exemplo, exige que ela seja aplicada apenas após a resolução de seus operandos (à esquerda e à direita). Essa lógica está gravada na hierarquia da AST: como os operandos estão posicionados em níveis mais profundos, o processo de avaliação pode assegurar a ordem correta de execução.

<table width="100%">
<tr>
<th width="50%"> Código-fonte </th>
<th width="50%"> AST </th>
</tr>
<tr>
<td>

```text
programa area_circulo inicio
  inteiro raio;
  booleano positivo;
  raio = 5;
  positivo = (raio > 1 | raio == 1);
  se (positivo == verdade) inicio
    real area;
    area = 3.1415 * raio * raio;
    escreva(area);
  fim;
fim.
```

</td>

<td>

```text
.
└───[ProgramNode]
    └───[BlockNode]
        ├───[DeclNode]
        │   └───raio
        ├───[DeclNode]
        │   └───positivo
        ├───[AssignNode]
        │   ├───raio
        │   └───5
        ├───[AssignNode]
        │   ├───positivo
        │   └───|
        │       ├───>
        │       │   ├───raio
        │       │   └───1
        │       └───==
        │           ├───raio
        │           └───1
        └───[IfNode]
            ├───==
            │   ├───positivo
            │   └───verdade
            └───[BlockNode]
                ├───[DeclNode]
                │   └───area
                ├───[AssignNode]
                │   ├───area
                │   └───*
                │       ├───*
                │       │   ├───3.1415
                │       │   └───raio
                │       └───raio
                └───[WriteNode]
                    └───area
```

</td>

</tr>
</table>


## 4.2 - Definindo os nós da AST

A AST é uma simplificação da árvore de derivação que abstrai detalhes sintáticos irrelevantes (como pontuação e delimitadores), preservando apenas a estrutura lógica e os elementos essenciais para a execução e análise do programa. 

Por isso, a gramática da linguagem serve como guia para definir os nós da AST. Tornam-se nós da AST apenas os elementos gramaticais que carregam valor semântico ou que representam unidades de execução, como comandos, operadores, identificadores e literais. Vamos rever a gramática.

```bnf
<PROGRAM>   ::= "programa" ID <STMT> "."
<STMT>	    ::= <BLOCK> | <DECL> | <ASSIGN> | <WRITE> | <IF>
<DECL>      ::= TYPE ID
<BLOCK>     ::= "inicio" <STMTS> "fim"
<STMTS>     ::= <STMT> ";" <STMTS> | ε
<ASSIGN>    ::= ID "=" <EXPR>
<IF>        ::= "se" "(" <EXPR> ")" <STMT>
<WRITE>     ::= "escreva" "(" <EXPR> ")"
<EXPR>      ::= <EXPR> "|" <EQUAL> | <EQUAL>
<EQUAL>     ::= <EQUAL> "==" <REL> | <REL>
<REL>       ::= <REL> "<" <ARITH> | <REL> ">" <ARITH> | <ARITH>
<ARITH>     ::= <ARITH> "+" <TERM> | <ARITH> "-" <TERM> | <TERM>
<TERM>      ::= <TERM> "*" <FACTOR>
<FACTOR>    ::= "(" <EXPR> ")" | ID | LIT_INT | LIT_REAL | LIT_BOOL

LETTER      = "a" | "b" | ... | "z" | "A" | "B" | ... "Z" | "_"
DIGIT       = "0" | "1" | ... | "9"
ID          = LETTER (LETTER | DIGIT)*
LIT_INT     = DIGIT+
LIT_REAL    = DIGIT+ "." DIGIT* 
LIT_BOOL    = "verdade" | "falso"
TYPE        = "inteiro" | "real" | "booleano"
```

Observando a gramática, podemos definir um primeiro conjunto de nós que representam os comandos da linguagem, sendo eles: `ProgramNode`, `BlockNode`, `DeclNode`, `AssignNode`, `IfNode` e `WriteNode`.

Outro conjunto de nós representa as expressões. Embora a gramática possua diversos níveis para garantir a precedência das operações, na AST esses níveis são simplificados. Todas as operações binárias (aritméticas, relacionais ou lógicas com dois operandos) podem ser unificadas em um único tipo de nó, o `BinaryNode`.

Da mesma forma, literais de qualquer tipo (inteiro, real ou booleano) podem ser representados por um `LiteralNode`, enquanto variáveis possuem o nó específico `VarNode`.

Por fim, incluiremos também o `ConvertNode`. Ele não corresponde a um comando explícito da linguagem, mas será inserido 'silenciosamente' durante a análise semântica para representar coerções de tipos (como converter um inteiro para real), garantindo que a árvore capture todas as transformações necessárias para a geração de código.

Abaixo é apresentada a hierarquia de classes dos nós que vamos criar. As classes `Node`, `ExprNode` e `StmtNode` são abstratas. A classe `Node` será a base de qualquer nó. Já as classes `ExprNode` e `StmtNode` servem para classificar os nós como sendo do tipo expressão ou do tipo comando, respectivamente. Essa organização viabilizará a utilização de polimorfismo que será bastante útil.

```text
Node
├── ExprNode
│   ├── VarNode
│   ├── LiteralNode
│   ├── ConvertNode
│   └── BinaryNode
└── StmtNode
    ├── ProgramNode
    ├── BlockNode
    ├── DeclNode
    ├── AssignNode
    ├── IfNode
    └── WriteNode
```


## 4.3 - Padrão de projetos _Visitor_

Depois que a AST for construída, ela será usada pelas próximas etapas do processo de compilação. Para tornar esse processo de percorrer a árvore mais inteligente usaremos o padrão de projetos _Visitor_ ([https://refactoring.guru/design-patterns/visitor](https://refactoring.guru/design-patterns/visitor)).

Sendo assim, vamos criar o arquivo `src/dlc/tree/visitor.py` para criar a classe abstrata `Visitor`, que deverá ser implementada por qualquer módulo que se propor a analisar a AST. Essa classe basicamente define para cada nó a assinatura de um método que terá a lógica de visita desse respetivo nó. Coloque o seguinte código nesse arquivo:

Dessa forma, crie o arquivo `src/dlc/tree/visitor.py` contendo a classe abstrata `Visitor`. Ela deverá ser implementada por qualquer módulo que se proponha a analisar a AST. Essa classe apenas define a assinatura de um método de visita para cada tipo de nó, permitindo que a lógica de processamento seja isolada da estrutura da árvore. Coloque o seguinte código no arquivo `visitor.py`:

```python
from abc import ABC, abstractmethod

class Visitor(ABC):
    
    @abstractmethod
    def visit_program_node(self, node): pass
    
    @abstractmethod
    def visit_block_node(self, node): pass
    
    @abstractmethod
    def visit_decl_node(self, node): pass
    
    @abstractmethod
    def visit_assign_node(self, node): pass
    
    @abstractmethod
    def visit_if_node(self, node): pass
    
    @abstractmethod
    def visit_write_node(self, node): pass
    
    @abstractmethod
    def visit_var_node(self, node): pass
    
    @abstractmethod
    def visit_literal_node(self, node): pass
    
    @abstractmethod
    def visit_binary_node(self, node): pass
    
    @abstractmethod
    def visit_convert_node(self, node): pass
```

## 4.4 - Implementando os nós

### 4.4.1 - `Node`

Como dito antes `Node` é a base abstrata de qualquer nó. Todas classes de nós serão colocadas no arquivo `src/dlc/tree/nodes.py`. Crie esse arquivo e coloque o seguinte código nele:

```python
from abc import ABC, abstractmethod
from dlc.lex.lexer import Token
from dlc.tree.visitor import Visitor


class Node(ABC):
    
    def __init__(self, token: Token):
        self.token = token
    
    @property
    def line(self):
        return self.token.line
    
    @abstractmethod
    def accept(self, visitor: Visitor):
        pass
    
    def __iter__(self):
        for attr in vars(self).values():
            if isinstance(attr, Node):
                yield attr
            elif isinstance(attr, list):
                for item in attr:
                    if isinstance(item, Node):
                        yield item

    def __len__(self):
        return sum(1 for _ in self)

    def __repr__(self):
        return f'<{self.__class__.__name__}:{str(self)}>'
```

O que todos os nós têm em comum é que eles devem guardar uma referência para o _token_ que o originou. Essa referência é importante para os nós porque o _token_ possui informações úteis, como a linha em que o comando se encontra no código-fonte, por exemplo.

O método `accept()` é o método abstrato que deverá ser implementado por todos os nós, ele aceita o método visitando definido em `Visitor`.

Além disso, todo nó é um iterável graças ao método `__iter__()`, sendo que os itens dessa iteração são os filhos do nó em questão. Esse recurso será útil para apresentar a estrutura da árvore depois que ela estiver pronta.



### 4.4.2 - `ExprNode`

A classe `ExprNode` também é uma classe abstrata, sendo herdeira de `Node`. Adicione o código da classe `ExprNode` abaixo ao arquivo `nodes.py`.

```python
class ExprNode(Node):
    def __init__(self, token: Token):
        super().__init__(token)
        self.type = None
```

Qualquer expressão deve ter um tipo. É por isso que `ExprNode` define um atributo `type`. Como ainda estamos na análise sintática, o conceito de tipo ainda não existe. Por isso, esse atributo é definido como nulo por enquanto. Entretanto, esse será utilizado posteriormente na análise semântica.



### 4.4.3 - `VarNode`

O nó `VarNode` é o primeiro nó concreto, sendo herdeiro de `ExprNode`. Adicione o código da classe `VarNode` abaixo ao arquivo `nodes.py`.

```python
class VarNode(ExprNode):
    def __init__(self, token: Token):
        super().__init__(token)
        self.scope = None
        
    @property
    def name(self):
        return self.token.lexeme
        
    def accept(self, visitor: Visitor):
        return visitor.visit_var_node(self)
    
    def __str__(self):
        if self.type:
            return f'{self.name}:{self.type}'
        return self.name
```

`VarNode` define um atributo `scope` que também só terá utilidade a partir da análise semântica. Esse atributo será responsável por determinar a qual escopo a variável em questão pertence. Essa informação será importante para detectar duas variáveis sendo declaradas com o mesmo nome, por exemplo.

A propriedade `name` pega o nome da variável que está no _token_ que originou o nó. O método `accept()` registra o método de visita correspondente ao nó.



### 4.4.4 - `LiteralNode`

O `LiteralNode` também é herdeiro de `ExprNode`. Adicione o código da classe `LiteralNode` abaixo ao arquivo `nodes.py`.

```python
class LiteralNode(ExprNode):
    def __init__(self, token: Token):
        super().__init__(token)
        self.value = None

    @property
    def raw_value(self):
        if self.token.tag == Tag.LIT_TRUE:
            return Tag.LIT_TRUE.value
        elif self.token.tag == Tag.LIT_FALSE:
            return Tag.LIT_FALSE.value
        else:
            return self.token.lexeme

    def accept(self, visitor: Visitor):
        return visitor.visit_literal_node(self)
    
    def __str__(self):
        if self.type:
            return f'{self.value}:{self.type}'
        return self.raw_value
```

Nesse nó é definido um atributo `value`, uma vez que todo literal tem um valor. Só que para termos o valor, temos que primeiro saber o tipo, logo esses atributos serão usados na análise semântica. Por outro lado, temos o `raw_type` que é o valor em forma de texto.


### 4.4.5 - `BinaryNode`

O `BinaryNode` é o nó do tipo expressão mais complexo. Adicione o código da classe `BinaryNode` abaixo ao arquivo `nodes.py`.

```python
class BinaryNode(ExprNode):
    def __init__(self, token: Token, expr1: ExprNode, expr2: ExprNode):
        super().__init__(token)
        self.expr1 = expr1
        self.expr2 = expr2

    @property
    def operator(self):
        return self.token.tag
    
    def accept(self, visitor: Visitor):
        return visitor.visit_binary_node(self)

    def __str__(self):
        if self.type:
            return f'{self.operator.value}:{self.type}'
        return self.operator.value
```

Como dito antes, esse nó representa operações binárias. Sendo assim, ele define um atributo `expr1` que é o operando da esquerda e o atributo `expr2` que é o operando da direita. A operador fica registrado no _token_ que originou o nó. Note que `expr1` e `expr2` são do tipo `ExprNode`, isso quer dizer que eles podem ser qualquer tipo de expressão, inclusive outro `ExprNode`.

Essa configuração possibilita que pequenas expressões se combinem para formar expressões mais complexas. Por exemplo, uma expressão `s = s0 + v * t` pode ser representada pela seguinte árvore:

```
         ┌─────┐                   
    ┌────┤  =  ├────┐              
    │    └─────┘    │              
 ┌──▼──┐         ┌──▼──┐           
 │  s  │     ┌───┤  +  ├───┐       
 └─────┘     │   └─────┘   │       
          ┌──▼──┐       ┌──▼──┐    
          │ s0  │     ┌─┤  *  ├──┐ 
          └─────┘     │ └─────┘  │ 
                     ┌▼────┐┌────▼┐
                     │  v  ││  t  │
                     └─────┘└─────┘
```

Nessa pequena árvore, o nó com o símbolo `=` é um `AssignNode` que tem como filho esquerdo um `VarNode` e como filho direito um `ExprNode` que é uma operação de soma. Esse nó de soma, por sua vez, tem como filho esquerdo um `VarNode` e como filho direito outro `ExprNode` só que de multiplicação. Sendo que este último tem dois nós do tipo `VarNode` como filhos.



### 4.4.5 - `ConvertNode`


O último nó do tipo expressão é o `ConvertNode` e, como dito antes, se trata de uma operação implícita que será realizada pela análise semântica. Como estamos usando _tags_ como operadores, precisamos adicionar uma _tag_ chamada `CONVERT` na enumeração `Tag` da seguinte forma:
```python
from enum import Enum, auto

class Tag(Enum):
    ...
    CONVERT = auto()
    ...
```

 Adicione o código da classe `ConvertNode` abaixo ao arquivo `nodes.py`.

```python
class ConvertNode(ExprNode):
    def __init__(self, expr: ExprNode):
        super().__init__(None)
        self.expr = expr

    @property
    def operator(self):
        return Tag.CONVERT
    
    def accept(self, visitor: Visitor):
        return visitor.visit_convert_node(self)

    def __str__(self):
        if self.type:
            return f'{Tag.CONVERT.name}:{self.type}'        
        return Tag.CONVERT.name
```

Esse nó não é gerado a partir do _lexer_, portanto não há _token_ vinculado a ele. Tudo o que ele tem é uma expressão. A ideia é que esse nó represente uma conversão de tipo dessa expressão que ele tem.



### 4.4.6 - `StmtNode`

O `StmtNode` é outra classe abstrata que serve basicamente para ser base para o grupo de nós do tipo comando. Coloque o código da classe `StmtNode` abaixo no arquivo `nodes.py`.

```python
class StmtNode(Node):
    
    def __init__(self, token: Token):
        super().__init__(token)
        
    def __str__(self):
        return f'[{self.__class__.__name__}]'

    def __repr__(self):
        return f'<{str(self)}>'
```



### 4.4.6 - `ProgramNode`

O nó `ProgramNode` é o primeiro nó concreto do tipo comando. Ele armazena apenas o nome do programa e um comando. Como vimos antes, esse comando pode ser um bloco, possibilitando adicionar uma sequência indefinida de comandos. Adicione o código do nó `ProgramNode` abaixo no arquivo `nodes.py`.

```python
class ProgramNode(StmtNode):
    def __init__(self, token: Token, name: str, stmt: StmtNode):
        super().__init__(token)
        self.name = name
        self.stmt = stmt
        
    def accept(self, visitor: Visitor):
        return visitor.visit_program_node(self)
```



### 4.4.7 - `BlockNode`

O `BlockNode` define uma lista de comandos. Ele oferece um método para adicionar novos comandos, sendo esses comandos os seus filhos. Adicione o código do `BlockNode` abaixo no arquivo `nodes.py`.

```python
class BlockNode(StmtNode):
    def __init__(self, token: Token):
        super().__init__(token)
        self.stmts = []

    def add_stmt(self, stmt: StmtNode):
        self.stmts.append(stmt)

    def accept(self, visitor: Visitor):
        return visitor.visit_block_node(self)
```



### 4.4.8 - `DeclNode`

O `DeclNode` tem como filho um nó do tipo `VarNode` que corresponde à variável que está sendo declarada. Adicione o código do nó `DeclNode` abaixo no arquivo `nodes.py`.

```python
class DeclNode(StmtNode):
    def __init__(self, token: Token, var: VarNode):
        super().__init__(token)
        self.var = var
        
    def accept(self, visitor: Visitor):
        return visitor.visit_decl_node(self)
```




### 4.4.9 - `AssignNode`

O `AssignNode` tem um filho `VarNode` que corresponde à variável que é destino do valor da expressão, sendo essa um `ExprNode` que também é seu filho. Adicione o código do nó `AssignNode` abaixo no arquivo `nodes.py`.

```python
class AssignNode(StmtNode):
    def __init__(self, token: Token, var: VarNode, expr: ExprNode):
        super().__init__(token)
        self.var = var
        self.expr = expr

    def accept(self, visitor: Visitor):
        return visitor.visit_assign_node(self)
```




### 4.4.10 - `IfNode`

O `IfNode` possui dois filhos: um `ExprNode` que representa a sua expressão condicional; e um `StmtNode` que representa o corpo dessa estrutura de seleção. Adicione o código do nó `IfNode` abaixo no arquivo `nodes.py`.

```python
class IfNode(StmtNode):    
    def __init__(self, token: Token, expr: ExprNode, stmt: StmtNode):
        super().__init__(token)
        self.expr = expr
        self.stmt = stmt

    def accept(self, visitor: Visitor):
        return visitor.visit_if_node(self)
```




### 4.4.11 - `WriteNode`

O `WriteNode` possui apenas um filho `ExprNode` que é a expressão cujo valor será apresentado como saída. Adicione o código do nó `IfNode` abaixo no arquivo `nodes.py`.

```python
class WriteNode(StmtNode):
    def __init__(self, token: Token, expr: ExprNode):
        super().__init__(token)
        self.expr = expr

    def accept(self, visitor: Visitor):
        return visitor.visit_write_node(self)
```



## 4.5 - Classe `AST`

Agora precisamos da classe `AST` que representa a árvore sintática em si. Crie o arquivo `src/dlc/tree/ast.py` e coloque nele o código abaixo da classe `AST`.

```python
from dlc.tree.nodes import Node

class AST:
    
    def __init__(self, root: Node):
        self.root = root
        
    def __str__(self):
        self.str_tree = ['.\n']
        return self.__str_ast(self.root)

    def __str_ast(self, node, prefix:str='', is_last=True):
        connector = '└───' if is_last else '├───'
        self.str_tree.append(f'{prefix}{connector}{str(node)}\n')
        new_prefix = f'{prefix}{"    " if is_last else "│   "}'
        for i, n in enumerate(node) or []:
            self.__str_ast(n, new_prefix, i==len(node)-1)
        return ''.join(self.str_tree)
```

A árvore é basicamente uma referência para um nó que é considerado raiz. Essa classe também tem o método recursivo `__str_ast()` que representa toda a árvore em forma de texto, ideal para imprimir no terminal e avaliar sua estrutura.





## 4.6 - Construindo a árvore sintática

A construção da árvore sintática se dará toda no `Parser`. A ideia agora é fazer com que cada método do `parser` que é responsável por verificar a sintaxe da gramática retorne um nó, então a árvore crescerá à medida que esses métodos forem sendo executados. Todas as alterações desta seção se darão no arquivo `parser.py`


### 4.6.1 - Construtor e métodos básicos

No `Parser` será definido um novo atributo para a árvore sintática. O método `__parse()` agora não deve apenas chamar `__program()`, esse também pega o nó retornado por ele e constrói a AST.

```diff
 from dlc.lex.tag import Tag
+from dlc.tree.ast import AST
+from dlc.tree.nodes import (
+    ProgramNode,
+    BlockNode,
+    VarNode,
+    DeclNode,
+    AssignNode,
+    IfNode,
+    WriteNode,
+    BinaryNode,
+    LiteralNode,
+)
 
 class Parser:
     
     def __init__(self, lex):
         self.lexer = lex
         self.lookahead = None
+        self.ast = None        
         self.__move()
         self.__parse()
 
     def __parse(self):
-        self.__program()
+        root = self.__program()
+        self.ast = AST(root)
```


### 4.6.2 - `__program()`

Agora vamos alterar o método `__program()` de forma que ele retorne um `ProgramNode`. Na alteração deste e dos outros métodos a ideia será: coletar os dados que são necessários para a criação do nó; criar o nó; e retorná-lo. Aplique as alterações abaixo ao método `__program()`.

```diff
     def __program(self):
         match = self.__match
-        match(Tag.PROGRAM)
-        match(Tag.ID)
-        self.__stmt()
+        prog_tok = match(Tag.PROGRAM)
+        prog_name_tok = match(Tag.ID)
+        stmt = self.__stmt()
         match(Tag.DOT)
         match(Tag.EOF)
+        return ProgramNode(prog_tok, prog_name_tok.lexeme, stmt)
```

Vamos alterar também o módulo `__main__.py` para incluir a impressão da AST. Deixe o conteúdo desse arquivo da seguinte forma:

```python
import sys
from dlc.lex.lexer import Lexer
from dlc.syntax.parser import Parser

if __name__ == '__main__':
    #Entrada
    if len(sys.argv) != 2:
        print('Argumentos inválidos! Esperado um caminho ' +
              'de arquivo para um programa na linguagem DL.')
        exit()
    file_input = sys.argv[1]

    #Análise Léxica
    lexer = Lexer(open(file_input, 'r'))

    #Análise Sintática
    parser = Parser(lexer)
    ast = parser.ast
    print("\n\nAST")
    print(ast)

    #Fim
    print('\n\nCompilação concluída com sucesso!')
```

A partir desse momento você já pode executar o projeto para ver a árvore sendo impressa. Entretanto, o único nó que aparecerá nela é o `ProgramNode`, pois foi o único construído até então. Daqui pra frente vamos construir os próximos nós um de cada vez.



### 4.6.3 - `__block()`

Os filhos de `BlockNode` não têm uma quantidade definida, por isso, no caso dele, o nó é criado antes e os comandos são adicionados como filhos assim que forem surgindo. Aplique as alterações abaixo ao método `__block()`.

```diff
     def __block(self):
         match = self.__match
-        match(Tag.BEGIN)
+        begin_tok = match(Tag.BEGIN)
+        block = BlockNode(begin_tok)
         while self.lookahead.tag != Tag.END:
-            self.__stmt()
+            stmt = self.__stmt()
+            block.add_stmt(stmt)
             match(Tag.SEMI)
         match(Tag.END)
+        return block
```

Execute o projeto e veja que a AST agora tem `BlockNode`, mas os filhos desse devem ser nulos. A identidade deles será revelada quando criarmos os nós restantes.



### 4.6.4 - `__decl()`

O `DeclNode` precisa de um `VarNode`, por isso neste método precisamos coletar os dados necessários para criar esses dois nós. O `type_token` que estamos passando para `DeclNode` terá uma função importante na análise semântica. Aplique as alterações abaixo ao método `__decl()`.

```diff
     def __decl(self):
-        self.__move()
-        self.__match(Tag.ID)
+        type_tok = self.__move()
+        var_tok = self.__match(Tag.ID)
+        var = VarNode(var_tok)
+        return DeclNode(type_tok, var)
```

Execute o projeto e veja os nós de declaração de variáveis na AST.



### 4.6.5 - `__assign()`

Assim como o nó anterior, `AssignNode` também precisa de um `VarNode` que representa o destino da atribuição. Aplique as alterações abaixo ao método `__assign()`.

```diff
     def __assign(self):
         match = self.__match
-        match(Tag.ID)
+        var_tok = match(Tag.ID)
         match(Tag.ASSIGN)
-        self.__expr()
+        expr = self.__expr()
+        var = VarNode(var_tok)
+        return AssignNode(var_tok, var, expr)
```

Execute o projeto e veja que os nós de atribuição mostram apenas o destino da atribuição. Isso ocorre porque ainda precisamos criar os nós de expressão.


### 4.6.6 - `__if()`

O `IfNode` precisa da sua condição e comando. Uma vez coletados, criamos o nó e o retornamos. Aplique as alterações abaixo ao método `__if()`.

```diff
     def __if(self):
         match = self.__match
-        match(Tag.IF)
+        if_tok = match(Tag.IF)
         match(Tag.LPAREN)
-        self.__expr()
+        expr = self.__expr()
         match(Tag.RPAREN)
-        self.__stmt()
+        stmt = self.__stmt()
+        return IfNode(if_tok, expr, stmt)
```

Execute o projeto e vejo o `IfNode` na AST.



### 4.6.7 - `_write()`

O `WriteNode` é o último dos nós de comando. Aplique as alterações abaixo ao método `__if()`.

```diff
     def __write(self):
         match = self.__match
-        match(Tag.WRITE)
+        write_tok = match(Tag.WRITE)
         match(Tag.LPAREN)
-        self.__expr()
+        expr = self.__expr()
         match(Tag.RPAREN)
+        return WriteNode(write_tok, expr)
```

Execute o projeto e veja o comando escreva na AST.


### 4.6.8 - Todas as operações binárias

Os métodos `__expr()`, `__equal()`, `__rel()`, `__arith()` e `__term()` retornam o mesmo tipo de nó: `BinaryNode`. As alterações que ocorrem nestes métodos são basicamente iguais, por isso faremos todas de uma vez. Aplique as alterações abaixo nestes métodos.

```diff
     def __expr(self):
-        self.__equal()
+        expr = self.__equal()
         while self.lookahead.tag == Tag.OR:
-            self.__move()
-            self.__equal()
+            op_tok = self.__move()
+            expr = BinaryNode(op_tok, expr, self.__equal())
+        return expr
 
     def __equal(self):
-        self.__rel()
+        expr = self.__rel()
         while self.lookahead.tag == Tag.EQ:
-            self.__move()
-            self.__rel()
+            op_tok = self.__move()
+            expr = BinaryNode(op_tok, expr, self.__rel())
+        return expr
 
     def __rel(self):
-        self.__arith()
+        expr = self.__arith()
         while self.lookahead.tag in (Tag.LT, Tag.GT):
-            self.__move()
-            self.__arith()
+            op_tok = self.__move()
+            expr = BinaryNode(op_tok, expr, self.__arith())
+        return expr
 
     def __arith(self):
-        self.__term()
+        expr = self.__term()
         while self.lookahead.tag in (Tag.SUM, Tag.SUB):
-            self.__move()
-            self.__term()
+            op_tok = self.__move()
+            expr = BinaryNode(op_tok, expr, self.__term())
+        return expr
 
     def __term(self):
-        self.__factor()
+        expr = self.__factor()
         while self.lookahead.tag == Tag.MUL:
-            self.__move()
-            self.__factor()
+            op_tok = self.__move()
+            expr = BinaryNode(op_tok, expr, self.__factor())
+        return expr
```

Execute o projeto e veja que algumas expressões já aparecem na AST, mesmo que incompletas.



### 4.6.9 - `__factor()`

Este é o último nível das expressões, o método precisa criar o nó correspondente ao terminal encontrado. Aplique as alterações abaixo ao método `__factor()`.

```diff
     def __factor(self):
         match = self.__match
+        expr = None
         match self.lookahead.tag:
             case Tag.LPAREN:
                 match(Tag.LPAREN)
-                self.__expr()
+                expr = self.__expr()
                 match(Tag.RPAREN)
             case Tag.LIT_INT | Tag.LIT_REAL | Tag.LIT_TRUE | Tag.LIT_FALSE:
-                self.__move()
+                lit_tok = self.__move()
+                expr = LiteralNode(lit_tok)
             case Tag.ID:
-                self.__move()
+                var_tok = self.__move()
+                expr = VarNode(var_tok)
             case _:
                 self.__error(self.lookahead.line, 'Expressão inválida!')
+        return expr
```

Por fim, execute o projeto e veja a AST completa. Faça algumas modificações no código-fonte em `prog.dl` e veja como a AST se comporta.