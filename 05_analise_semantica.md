# 5 - Análise semântica

A análise semântica é a última fase de análise sendo responsável por verificar o significado do programa após ele já ter sido validado do ponto de vista léxico e sintático. Enquanto as etapas anteriores analisam a forma do código, a análise semântica avalia se as construções utilizadas são coerentes com as regras conceituais da linguagem.

Nessa fase, o compilador verifica se variáveis foram corretamente declarados e se os tipos das expressões são compatíveis com as operações. Além disso, essa etapa faz o controle de escopos, usando tabelas de símbolos que possibilitam associar nomes às suas declarações e detectar erros como conflitos ou usos indevidos.

De forma geral, a análise semântica garante que o programa, além de estruturalmente correto, seja consistente em significado, preparando-o para as etapas finais do processo de compilação, como a geração ou execução do código.

O componente responsável pela análise semântica e geralmente chamado de _checker_. **Esse tem como entrada a árvore sintática abstrata (AST) produzida pela análise sintática. Já a saída é essa mesma AST anotada com informações semânticas**.



## 5.1 - Tipos

Antes da análise semântica, palavras como inteiro ou real ou mesmo literais numéricos existem apenas como lexemas reconhecidos _lexer_ e organizados pelo _parser_. Nessa fase, o compilador sabe que algo é um identificador ou um literal, mas ainda não atribui a isso um significado de tipo no sentido semântico. Ou seja, inteiro é apenas um símbolo da gramática, não um objeto que descreve tamanho, categoria, ou regras de uso. O papel central do _checker_ é justamente transformar essas ocorrências sintáticas em informações de tipo reais.

Para isso, criaremos a classe `Type` no arquivo `src/dlc/semantic/type.py` da seguinte forma:

```python
from enum import IntEnum, auto
from dlc.lex.tag import Tag

class TypeCategory(IntEnum):
    BOOLEAN = auto()
    INTEGRAL = auto()
    FLOATING = auto()
    UNDEF = auto()

class Type:
    MIN_INT  = -2147483648
    MAX_INT  = 2147483647
    MIN_REAL = 2.2250738585072014e-308
    MAX_REAL = 1.7976931348623157e+308

    def __init__(self, name: str, category: TypeCategory, byte_size: int, is_signed: bool, rank: int):
        self.name = name
        self.category = category
        self.size = byte_size
        self.is_signed = is_signed
        self.rank = rank
        
    @property
    def is_boolean(self):
        return self.category == TypeCategory.BOOLEAN

    @property
    def is_integral(self):
        return self.category == TypeCategory.INTEGRAL
    
    @property
    def is_float(self):
        return self.category == TypeCategory.FLOATING
    
    @property
    def is_numeric(self):
        return self.is_integral or self.is_float
    
    @property
    def is_undef(self):
        return self.category == TypeCategory.UNDEF    
    
    def __str__(self):
        return self.name

    def __repr__(self):
        return f'<Type: {self.name}>'

    @staticmethod
    def tag_to_type(tag: Tag):
        match tag:
            case Tag.INT | Tag.LIT_INT: 
                return Type.INT
            case Tag.REAL | Tag.LIT_REAL:
                return Type.REAL
            case Tag.BOOL | Tag.LIT_TRUE | Tag.LIT_FALSE: 
                return Type.BOOL
        return Type.UNDEF

    @staticmethod
    def common_type(t1: 'Type', t2: 'Type'):
        if not t1 or not t2:
            return Type.UNDEF
        elif t1 == t2:
            return t1
        elif t1.is_undef or t2.is_undef:
            return Type.is_undef
        elif t1.is_numeric and t2.is_numeric:
            return t1 if t1.rank > t2.rank else t2
        return Type.UNDEF


Type.BOOL   = Type('bool', TypeCategory.BOOLEAN,  4, False, 0)
Type.INT    = Type('int', TypeCategory.INTEGRAL, 4, True, 5)
Type.REAL   = Type('real', TypeCategory.FLOATING, 8, True, 9)
Type.UNDEF  = Type('undef', TypeCategory.UNDEF, 0, False, 0)
```


A enumeração `TypeCategory` é usada para classificar os tipos em grandes grupos semânticos, como booleanos, inteiros e ponto flutuante. Essa categorização simplifica verificações comuns, como saber se um tipo é numérico ou se pertence a uma determinada família de operações. 

A classe `Type` representa um tipo concreto da linguagem, armazenando informações como o nome do tipo, sua categoria, o tamanho que ele ocupa e um valor de precedência chamado de _rank_, que é usado para decidir promoções automáticas de tipo em expressões que envolvem operandos diferentes. A classe também define constantes que representam limites mínimos e máximos para tipos inteiros e reais, que depois serão usados para verificação de _overflow_.

O método estático `tag_to_type()` faz a ponte entre a análise léxica e a análise semântica, convertendo _tokens_ reconhecidos pelo analisador léxico em tipos da linguagem.

Já o método `common_type()` é responsável por determinar o tipo resultante de operações entre dois tipos compatíveis, utilizando o `rank` para escolher o tipo de maior precedência quando ambos são numéricos. 

Por fim, os tipos concretos da linguagem, como `BOOL`, `INT` e `REAL`, são definidos como instâncias únicas da classe `Type` para serem utilizadas durante o processo de compilação restante. O tipo `UNDEF` servirá como tipo para aqueles nós cujo o tipo não pode ser determinado.



## 5.2 - Estrutura de gerenciamento de símbolo

O gerenciamento de símbolos é responsável por registrar os identificadores de um programa e controlar onde eles podem ser usados. Durante a análise semântica, o compilador associa cada nome a informações como tipo e local de declaração, armazenando esses dados em tabelas de símbolos.

Os escopos definem a visibilidade desses identificadores e são organizados de forma hierárquica, permitindo resolver corretamente nomes em blocos aninhados. Esse processo garante que variáveis sejam declaradas antes do uso e respeitem as regras de visibilidade da linguagem.

A classe `Env` abaixo representa a estrutura de gerenciamento de símbolo do nosso compilador. Crie o arquivo `src/dlc/semantic/env.py` e coloque o seguinte código nele:

```python
from dlc.semantic.type import Type

class SymbolInfo:
    def __init__(self, type: Type, scope: int, declaration_line: int):
        self.type = type
        self.scope = scope
        self.declaration_line = declaration_line
        self.initialized = False
        self.used = False
        
        
class Env():
    __count = -1
    
    def __init__(self, prev_env=None):
        self.__symbol_table: dict[str, SymbolInfo] = {}
        self.__prev_env = prev_env
        Env.__count += 1
        self.number = Env.__count
        
    def put(self, symbol_name: str, symbol_info: SymbolInfo):
        self.__symbol_table[symbol_name] = symbol_info
        
    def get(self, symbol_name: str):
        env = self
        while env is not None:
            if symbol_name in env.__symbol_table:
                return env.__symbol_table[symbol_name]
            env = env.__prev_env
        return None
    
    def get_local(self, symbol_name: str):
        return self.__symbol_table.get(symbol_name)
    
    def var_list(self):
        return self.__symbol_table.keys()
```

A classe `Env` implementa uma estrutura básica de suporte à análise semântica, fornecendo mecanismos para armazenar informações sobre variáveis declaradas no programa fonte e para resolver corretamente seus usos de acordo com as regras de escopo da linguagem.

A classe `SymbolInfo` representa as informações semânticas associadas a um símbolo, normalmente uma variável. Ela armazena o tipo do símbolo, o escopo em que a declaração ocorreu e a linha do código onde essa declaração foi feita, o que será útil para diagnóstico e mensagens de erro. Além disso, a classe mantém indicadores sobre se a variável foi inicializada e se já foi utilizada, possibilitando que o _checker_ detecte variáveis não inicializadas ou variáveis que nunca são usadas.

A classe `Env` representa um ambiente semântico, que corresponde a um escopo do programa. Cada ambiente contém uma tabela de símbolos local, associando nomes de identificadores às suas respectivas informações semânticas. Cada ambiente também mantém uma referência para um ambiente anterior, podendo formar uma cadeia de escopos aninhados. Essa estrutura permite modelar corretamente blocos ou qualquer construção que introduza um novo escopo na linguagem. Um contador interno é usado para atribuir um identificador numérico a cada ambiente.

O método `put()` da classe Env permite inserir novos símbolos ao escopo. Já o método `get()` consulta símbolos em toda a hierarquia de escopos, percorrendo os ambientes encadeados do escopo mais interno até o mais externo. O método `get_local()` consulta símbolos apenas no escopo atual.


## 5.3 - Analisador Semântico

A análise semântica será realizada pela classe `Checker`. Crie o arquivo `src/dlc/semantic/checker.py` com o seguinte conteúdo:

```python
from dlc.lex.tag import Tag
from dlc.semantic.env import Env, SymbolInfo
from dlc.semantic.type import Type
from dlc.tree.ast import AST
from dlc.tree.nodes import Visitor, ProgramNode, BlockNode, DeclNode, AssignNode, IfNode, WriteNode, VarNode, LiteralNode, BinaryNode, ConvertNode, ExprNode


class Checker(Visitor):
    
    def __init__(self, ast: AST):
        self.__env_top = Env()
        self.has_semantic_error = False
        ast.root.accept(self)

    def __error(self, line: int, msg: str):
        self.has_semantic_error = True
        print(f'Erro semântico na linha {line}: {msg}')  
        
    def visit_program_node(self, node: ProgramNode):
        node.stmt.accept(self)
        
    def visit_block_node(self, node: BlockNode):
        pass
    
    def visit_decl_node(self, node: DeclNode):
        pass
    
    def visit_assign_node(self, node: AssignNode):
        pass

    def visit_if_node(self, node: IfNode):
        pass        
        
    def visit_write_node(self, node: WriteNode):
        pass
    
    def visit_var_node(self, node: VarNode):
        pass
                
    def visit_literal_node(self, node: LiteralNode):
        pass
            
    def visit_binary_node(self, node: BinaryNode):
        pass        
    
    def visit_convert_node(self, node: ConvertNode):
        pass
```

A classe `Checker` é um `Visitor`, por isso ela deve implementar todos os métodos de visitação. Cada método de visitação será responsável por verificar a semântica do nó em questão e também passar a visitação para seus filhos.

 Por enquanto, o único método de visitação implementado é o `visit_program_node()` que basicamente passa a visitação para o filho de um nó `ProgramNode`. O método construtor cria o ambiente principal do programa e inicia a visitação da AST a partir de sua raiz.

Vamos aproveitar para iniciar a análise semântica no módulo `__main__.py`. Nesse caso, vamos executar o _checker_ e depois imprimir a AST novamente. A ideia é vermos as diferenças na AST antes e depois do _checker_, umas vez que esse fará algumas alterações nessa árvore. Por enquanto, a AST ficará igual, pois o _checker_ não está fazendo qualquer mudança. Deixe o arquivo `__main__.py` como o seguinte código:

```python
import sys
from dlc.lex.lexer import Lexer
from dlc.syntax.parser import Parser
from dlc.semantic.checker import Checker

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
    print('\nAST')
    print(ast, '\n')

    #Análise Semântica
    checker = Checker(ast)
    print('\nAST com anotações semânticas')
    print(ast, '\n')

    #Fim
    print('\nCompilação concluída com sucesso!')
```

Execute o programa e veja a AST antes e depois do _checker_ sem qualquer alteração. Daqui em diante vamos implementar os outros métodos de visitação um por vez.



### 5.3.1 - Semântica para `BlockNode`

O método `visit_block_node()` abaixo verifica a semântica dos `BlockNode`'s. Como um bloco é uma lista de comandos, visitar um bloco significa visitar todos os seus comandos, por isso a chamada do método `accept()` para cada um deles.

Para cada bloco iniciado no programa, o _checker_ empilha um novo ambiente, desempilhando-o quando este bloco é finalizado.

Depois de visitar os comandos desse bloco, o _checker_ ainda vasculha o ambiente do bloco procurando por variáveis que foram declaradas, mas não usadas. Esse recurso só será utilizado depois de implementarmos a visitação de declaração de variáveis.

Deixe o método `visit_block_node()` da classe `Checker` da seguinte forma:

```python
    def visit_block_node(self, node: BlockNode):
        saved_env = self.__env_top
        self.__env_top = Env(self.__env_top)
        for stmt in node.stmts:
            stmt.accept(self)        
        for var in self.__env_top.var_list():
            info = self.__env_top.get_local(var)
            if not info.used:
                print(f'Aviso: variável {var} declarada na linha {info.declaration_line} mas não usada')
        self.__env_top = saved_env
```


### 5.3.2 - Semântica para `DeclNode`

O método `visit_decl_node()` abaixo verifica a semântica de `DeclNode`'s. A ideia aqui é vasculhar o ambiente local buscando por uma variável já declarada com o mesmo nome, caso ocorra essa duplicidade, uma mensagem de erro é disparada e o tipo do nó fica indefinido.

Caso não haja conflito de nome, a declaração da variável deve ser efetivada: o tipo e o escopo da variável são definidos e ela é registrada no ambiente atual (tabela de símbolos).

Deixe o método `visit_decl_node()` da classe `Checker` da seguinte forma:

```python
    def visit_decl_node(self, node: DeclNode):
        var_name = node.var.name
        if self.__env_top.get_local(var_name) is None:
            node.var.type = Type.tag_to_type(node.token.tag)
            node.var.scope = self.__env_top.number
            self.__env_top.put(var_name, SymbolInfo(node.var.type, node.var.scope, node.line))
        else:
            node.var.type = Type.UNDEF
            self.__error(node.line, f'"{var_name}" já declarada!')
```

Execute o projeto e note que agora poderemos ver mudanças na AST: Os nós de declaração mostram o tipo da variável. Além disso, se você declarar duas variáveis com o mesmo nome em um mesmo bloco, será apresentada uma mensagem de erro semântico (as mensagens aparecerão antes da última AST). Por outro lado, você pode declarar variáveis de mesmo nome em blocos diferentes, esse comportamento é usado em diversas linguagens tipadas, como Java e C/C++.



### 5.3.3 - Semântica para `AssignNode`

O método `visit_assign_node()` abaixo verifica a semântica de `AssignNode`'s. Esse método faz uso de um método estático chamado `widening()`. Deixe o método `visit_assign_node()` como abaixo, não esquecendo de acrescentar o método `widening()`.

```python
    def visit_assign_node(self, node: AssignNode):
        node.expr.accept(self)
        info = self.__env_top.get(node.var.name)
        if info:
            node.var.type = info.type
            node.var.scope = info.scope
            info.initialized = True
            if node.var.type != Type.common_type(node.var.type, node.expr.type):
                self.__error(node.line, 'Tipo da variável incompatível com o tipo da expressão')
            else:            
                #widen
                node.expr = Checker.widening(node.expr, node.var.type)
        else:
            node.var.type = Type.UNDEF
            self.__error(node.var.line, f'{node.var.name} não declarada!')

    @staticmethod
    def widening(expr: ExprNode, type: Type):
        if expr.type == type:
            return expr
        w = ConvertNode(expr)
        w.type = type
        return w
```

Como sabemos, uma atribuição envolve dois elementos: a variável de destino e a expressão que gera o valor. Então o método `visit_assign_node()` delega a avaliação da expressão ao seu respectivo método de visita, que define o seu tipo. Depois ele verifica se a variável de destino foi declarada; em caso positivo, os dados são copiados para o nó a partir da tabela de símbolos; caso contrário, um erro é reportado.

Para uma atribuição ser possível é necessários que os tipos da variável e da expressão sejam compatíveis. Na linguagem DL, dois tipos são compatíveis se: (i) os dois tipos são iguais; (ii) ou os dois tipos são numéricos. 

Além disso, o tipo da variável deve ser "mais largo" que o tipo da expressão (por exemplo, variável real e expressão inteira). Essa verificação de tipos é feita usando o método `Type.common_type()`, reportando erro em caso de divergência. 

Esse critério permite conversões sem perda de informação, sendo o único tipo de coerção implícita aceito pela linguagem DL. A conversão em si é realizada pelo método `widening()`. Se os tipos forem iguais, ele retorna a própria expressão. Caso sejam diferentes, um novo nó `ConvertNode` é criado para envolver a expressão original. Esse novo nó assume o lugar da expressão na AST, garantindo que a lógica de conversão seja executada antes da atribuição final.

Ao executar o projeto, você notará que os nós `AssignNode` agora possuem tipos em suas variáveis e que atribuições a variáveis não declaradas geram erros. Como os métodos para expressões ainda não foram implementados, elas ainda não possuem tipos definidos, o que fará com que as atribuições acusem incompatibilidade momentaneamente. Depois que as expressões passarem a ter tipos, veremos as coerções na AST.




### 5.3.4 - Semântica para `VarNode`

Com a atribuição, que finalizamos na seção anterior, é possível construir e avaliar qualquer tipo de expressão. Então neste momento é mais interessante partir para a análise das expressões do que terminar os outros comandos.

O primeiro nó do tipo expressão que vamos analisar é o `VarNode` através do método `visit_var_node()`, deixe o código desse método da seguinte forma:

```python
    def visit_var_node(self, node: VarNode):
        info = self.__env_top.get(node.name)
        if info:
            node.type = info.type
            node.scope = info.scope
            info.used = True
            if not info.initialized:
                self.__error(node.line, f'{node.name} não inicializada!')
        else:
            node.type = Type.UNDEF
            self.__error(node.line, f'{node.name} não declarada!')
```

A primeira coisa que o método faz é consultar a tabela de símbolos para garantir que a variável foi declarada. Caso ela tenha sido declarada, as informações da tabela de símbolos (tipo e escopo) são copiadas para o nó e a variável é marcada como utilizada. Um outro erro pode acontecer, se a variável foi declarada, mas não tem um valor.

Execute o projeto e faça alguns testes. Tente, por exemplo, colocar em uma expressão uma variável que não foi declarada ou não inicializada. Nesses casos erros serão reportados.


### 5.3.5 - Semântica para `LiteralNode`

O método `visit_literal_node()` abaixo verifica a semântica de `LiteralNode`'s. Implemente esse método da seguinte forma:

```python
    def visit_literal_node(self, node: LiteralNode):
        node.type = Type.tag_to_type(node.token.tag)
        match node.type:
            case Type.BOOL:
                node.value = (node.token.tag == Tag.LIT_TRUE)
            case Type.INT:
                value = int(node.raw_value)
                if Type.MIN_INT <= value <= Type.MAX_INT:
                    node.value = value
                else:
                    self.__error(node.line, f'O valor {value} está fora da faixa de valores dos inteiros')
            case Type.REAL:
                value = float(node.raw_value)
                if Type.MIN_REAL <= value <= Type.MAX_REAL:
                    node.value = value
                else:
                    self.__error(node.line, f'O valor {value} está fora da faixa de valores dos reais')
```

O tipo do literal é obtido a partir do _token_ que o gerou usando o método `tag_to_type()` da classe `Type`. Com o tipo definido agora é possível colocar no nó do literal o seu verdadeiro valor, só tendo o cuidado de garantir que o literal não ultrapassa os limites do seu tipo.

Execute o projeto e veja que os literais na AST têm tipos. Com os literais analisados semanticamente podemos testar várias situações. Por exemplo, considere que você declarou uma variável real e atribuiu a ela:
- um literal real, a atribuição terá a variável e a expressão com tipo real;
- um literal inteiro, a atribuição terá a sua variável com o tipo inteiro e a sua expressão como um `ConvertNode`, indicando que o literal será convertido para real antes da atribuição;
- um literal booleano, uma mensagem de erro será reportada.

Da mesma forma que, se você declarar uma variável do tipo inteiro e tentar atribuir a ela um valor real, uma mensagem de erro também reportará incompatibilidade.



### 5.3.4 - Semântica para `BinaryNode`

O método `visit_binary_node()` abaixo verifica a semântica de `BinaryNode`'s. Implemente esse método da seguinte forma:

```python
    def visit_binary_node(self, node: BinaryNode):
        node.expr1.accept(self)
        node.expr2.accept(self)

        t1 = node.expr1.type
        t2 = node.expr2.type
        common_type = Type.common_type(t1, t2)
        
        node_type = Type.UNDEF
        match node.operator:
            case Tag.OR:
                if t1.is_boolean and t2.is_boolean:
                    node_type = Type.BOOL
            case Tag.EQ:
                if common_type:
                    node_type = Type.BOOL
            case Tag.SUM | Tag.SUB | Tag.MUL:
                if t1.is_numeric and t2.is_numeric:
                    node_type = common_type
            case Tag.GT | Tag.LT:
                if t1.is_numeric and t2.is_numeric:
                    node_type = Type.BOOL
        
        node.type = node_type
        if node.type.is_undef:
            self.__error(node.line, f'Operação {node.operator} com operandos inválidos')
        else:
            node.expr1 = Checker.widening(node.expr1, common_type)
            node.expr2 = Checker.widening(node.expr2, common_type)
```

O método inicialmente efetiva a visitação dos dois filhos do nó, fazendo com que esses filhos já tenham seus tipos definidos. A ideia da análise semântica em um `BinaryNode` é garantir que os operandos sejam apropriados para as operação. Por exemplo, os tipos apropriados de operandos para cada operador são:
- Operações lógicas só podem ter operandos de tipo lógico;
- Operações de igualdade podem ter operandos de qualquer tipo, desde que sejam compatíveis;
- Operadores aritméticos e relacionais devem ter operandos numéricos.

Se a operação não tiver operandos apropriados então um erro é reportado. Mesmo quando os operandos são apropriados, pode ser necessário fazer alguma coerção, que é feita com o método `widening()`.

Execute o projeto e faça alguns testes. Agora você pode elaborar expressões de qualquer tipo e tamanho e atribuir seus valores a variáveis que todos os tipos e coerções ficarão registrados na AST.



### 5.3.5 - Semântica para `IfNode`, `WriteNode` e `ConvertNode`

Agora que as expressões foram finalizadas, sobrou apenas verificar os nós `IfNode`, `WriteNode` e `ConvertNode`. Deixe os métodos de análise de cada um desses nós da seguinte forma:

```python
    def visit_if_node(self, node: IfNode):
        node.expr.accept(self)
        if not node.expr.type.is_boolean:
            self.__error(node.line, 'Esperada uma expressão lógica')
        node.stmt.accept(self)
        
    def visit_write_node(self, node: WriteNode):
        node.expr.accept(self)

    def visit_convert_node(self, node: ConvertNode):
        pass
```

No caso do `IfNode`, a análise precisa visitar o seu nó de expressão para definir seu tipo. É preciso garantir que esse tipo é booleano, caso contrário há um erro semântico. Depois disso basta continuar a visitação do seu `StmtNode`.

O `WriteNode` é ainda mais simples, basta visitar o seu `StmtNode`.

O _checker_ não tem o que fazer com `ConvertNode`, uma vez que esse nó nem é criado a partir do código-fonte. Ele é criado pelo próprio _checker_ e, portanto, já é criado com a semântica adequada.

Execute o projeto. Faça todos os tipos de testes com todos os comandos disponíveis!