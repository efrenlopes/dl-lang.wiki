# 6 - Geração de código intermediário

A análise semântica foi a última etapa de análise do compilador. Nesta seção, iniciamos a fase de síntese (ou _back-end_) com a geração de código intermediário.

A etapa de geração de código intermediário tem a função gerar um Código Intermediário (IC) tendo como entrada uma AST já validada pela análise semântica. O IC é uma representação do programa que: é fácil de ser gerada a partir do programa-fonte; e é fácil de se traduzir para o programa-alvo.

O IC é frequentemente apresentado na forma de Código de Três Endereços (TAC), em que cada instrução possui, no máximo, três operandos: dois para os argumentos da operação e um para o resultado.

Diferente da AST, que é hierárquica (uma árvore), o TAC é uma lista plana de instruções, assemelhando-se a uma linguagem _assembly_ abstrata, o que facilita o mapeamento para as instruções da CPU. A geração de código intermediário quebra expressões complexas de alto nível em uma sequência de instruções TAC.

Para decompor expressões como `x + y * z`, são criados nomes temporários (ex: `t1 = y * z` e depois `t2 = x + t1`) para armazenar resultados intermediários. O TAC não se preocupa com quantos registradores a CPU possui ou com detalhes de memória específicos, ele usa esses temporários como um conjunto ilimitado de registradores virtuais. O exemplo abaixo mostra um código-fonte em linguagem DL e ao lado o código TAC equivalente.

<table width="100%">
<tr>
<th width="50%"> Código-fonte </th>
<th width="50%"> TAC </th>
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
%0 = 5
%1 = %0 > 1
%2 = %0 == 1
if %1 goto L0
if %2 goto L0
goto L1
L0:
%3 = 1
goto L2
L1:
%3 = 0
goto L2
L2:
%4 = %3
%5 = %4 == 1
iffalse %5 goto L3
%6 = convert %0
%7 = 3.1415 * %6
%8 = convert %0
%9 = %7 * %8
%10 = %9
print %10
goto L3
L3:
```

</td>

</tr>
</table>





## 6.1 - TAC, quádruplas e operandos
A forma mais comum de implementar o TAC é através de uma estrutura de dados chamada de quádrupla, onde cada instrução tem o formato: `(op, arg1, arg2, result)`, sendo `op` o código do operador da instrução. Uma instrução TAC do tipo `a = b + c` em forma de quádrupla fica `(=, b, c, a)`. Abaixo listamos todos os tipos de instruções TAC que usaremos e como ela fica em forma de quádrupla. 

<table width="100%">
<tr>
<th width="50%"> TAC </th>
<th width="50%"> Quádrupla </th>
</tr>
<tr>
<td>

```text
t0 = 0
t7 = t5 * t6
if t4 goto L1
goto L2
L1:
t6 = convert t0
print t1
```

</td>

<td>

```text
('=', '0', None, 't0')
('*', 't5', 't6', 't7')
('if', 't4', None, 'L1')
('goto', None, None, 'L2')
('label', None, None, 'L1')
('convert', 't0', None, 't6')
('print', 't1', None, None)
```

</td>

</tr>
</table>



## 6.2 - Implementando os operandos
Note que, dependendo da operação: o operando `result` pode ser um temporário, um rótulo ou até nulo; os operandos `arg1` e `arg2` podem ser um temporário, um valor constante ou nulo. Para gerar o código intermediário será muito útil distinguir esses operandos de forma fácil, por isso vamos criar algumas classes para eles.

Crie o arquivo `src/dlc/inter/operand.py` com o conteúdo a seguir:

```python
from abc import ABC, abstractmethod
from dlc.semantic.type import Type


class Op(ABC):
    @property
    def is_temp(self): return False

    @property
    def is_const(self): return False

    @property
    def is_label(self): return False

    @abstractmethod
    def __str__(self):
        pass



class Temp(Op):
    __count = -1
    
    def __init__(self, type: Type):
        self.type = type
        Temp.__count = Temp.__count + 1
        self.number = Temp.__count
    
    @property
    def name(self):
        return f'%{self.number}'
    
    @property
    def is_temp(self):
        return True
    
    def __str__(self):
        return self.name
    
    def __repr__(self):
        return f'<ic_temp: {str(self)}>'



class Const(Op):
    def __init__(self, type: Type, value):
        self.type = type
        self.value = value

    @property
    def is_const(self):
        return True

    def __str__(self):
        if self.type.is_boolean:
            return str(int(self.value))
        return str(self.value)
    
    def __repr__(self):
        return f'<ic_const: {str(self)}>'



class Label(Op):
    __count = -1
    
    def __init__(self):
        super().__init__()
        Label.__count += 1
        self.number = Label.__count

    @property
    def is_label(self):
        return True

    @property
    def name(self):
        return f'L{self.number}'
    
    def __str__(self):
        return self.name
    
    def __repr__(self):
        return f'<ic_label: {self.name}>'



class Empty(Op):
    def __str__(self):
        return '<ic_empty>'
    

Op.EMPTY = Empty()
```

A classe abstrata `Op` serve como base para todos os operandos do TAC. Ele implementa alguns métodos para diferenciar os operandos, esses métodos serão sobrescritos quando necessário.

A classe `Temp` representa os operandos que são temporários. No código TAC eles têm a forma `%t0`, `%t1`, `%t2` e assim por diante. Essa contagem é feita automaticamente pela própria classe, sempre que um novo objeto é criado, a contagem incrementa. Todo temporário deve ter um tipo vinculado, essa informação será útil na geração de código. Essa classe sobrescreve o método `is_temp()` para retornar sempre `true`, assim será fácil determinar se um operando é temporário ou não.

A classe `Const` representa qualquer valor constante, por isso ela guarda um valor e o tipo desse valor. Essa classe sobrescreve o método `is_const()` para retornar sempre `true`, assim será fácil determinar se um operando é constante ou não.

A classe `Label` representa os rótulos do TAC. Assim como os temporários, os rótulos também têm uma contagem automática. Essa sobrescreve o método `is_temp()` para facilitar a sua identificação.

A classe `Empty` serve para gerar o objeto que fará o papel do operando ausente. Teremos apenas uma instância desse operando e já deixamos ela pronta na classe `Op` a partir da referência `Op.EMPTY`.


## 6.3 - Implementado a quádrupla

A estrutura chamada de quádrupla é apenas uma das formas de se representar instruções TAC. Aqui nós usaremos quádruplas, mas chamaremos a classe por um nome mais genérico e conhecido, que é instrução.

Crie o arquivo `src/dlc/inter/instr.py` com o conteúdo abaixo:

```python
from dlc.inter.operand import Op

class Instr:
    def __init__(self, op: str, arg1: Op, arg2: Op, result: Op):
        self.op = op
        self.arg1 = arg1
        self.arg2 = arg2
        self.result = result
            
    @property
    def is_label(self):
        return self.op == 'label'
    
    @property
    def is_uncond_jump(self):
        return self.op == 'goto'
    
    @property
    def is_cond_jump(self):
        return self.op in ('if', 'iffalse')
    
    @property
    def is_jump(self):
        return self.op in ('goto', 'if', 'iffalse')

    def __str__(self):
        op = self.op
        arg1 = self.arg1
        arg2 = self.arg2
        result = self.result
        
        match self.op:
            case '=': 
                return f'{result} = {arg1}'
            case 'label': 
                return f'{result}:'
            case 'if' | 'iffalse': 
                return f'{op} {arg1} goto {result}'
            case 'goto': 
                return f'{op} {result}'
            case 'convert': 
                return f'{result} = {op} {arg1}'
            case 'print': 
                return f'{op} {arg1}'
            case _: 
                return f'{result} = {arg1} {op} {arg2}'
```

a classe `Instr` é bem simples, ela basicamente armazena o operador e os operandos. Além disso, ela tem alguns métodos para classificar a instrução de acordo com o tipo de salto, se for o caso. O método `__str__()` serve para apresentar a instrução já no formato TAC.



## 6.4 - Implementando o gerador de código intermediário

Uma vez que já temos as estruturas para receber o código intermediário, vamos implementar a classe que gera esse código. Vamos chamar essa classe de `IC`, crie o arquivo `src/dlc/inter/ic.py` com o seguinte conteúdo:

```python
from dlc.lex.tag import Tag
from dlc.tree.ast import AST
from dlc.semantic.type import Type
from dlc.inter.operand import Op, Temp, Const, Label
from dlc.inter.instr import Instr
from dlc.tree.nodes import Visitor, ProgramNode, BlockNode, DeclNode, AssignNode, IfNode, ConvertNode, VarNode, BinaryNode, LiteralNode
from ctypes import c_int32, c_double


class IC(Visitor):
    
    def __init__(self, ast: AST = None):
        self.__instr = []
        self.__label_map = {}
        self.__var_temp_map = {}
        if ast:
            ast.root.accept(self)

    def __iter__(self):
        return iter(self.__instr)
    
    def __len__(self):
        return len(self.__instr)
    
    def __getitem__(self, index):
        return self.__instr[index]

    def add_instr(self, instr: Instr):
        self.__instr.append( instr )

    def __str__(self):
        tac = []
        for instr in self.__instr:
            tac.append(str(instr))
        return '\n'.join(tac)

    def visit_program_node(self, node): pass
    
    def visit_block_node(self, node): pass
    
    def visit_decl_node(self, node): pass
    
    def visit_assign_node(self, node): pass
    
    def visit_if_node(self, node): pass
    
    def visit_write_node(self, node): pass
    
    def visit_var_node(self, node): pass
    
    def visit_literal_node(self, node): pass
    
    def visit_binary_node(self, node): pass
    
    def visit_convert_node(self, node): pass
```

Um objeto `IC` é uma lista de instruções, então ela tem a lista `__instr` para armazenas as instruções que podem ser adicionadas pelo método `add_instr()`. Ela também implementa alguns métodos especiais para tornar a classe iterável. Iterar em um `IC` significa percorrer sequencialmente a sua lista de instruções. Imprimir `IC` faz com que todo o código TAC seja exibido, isso é implementado no método `__str__()`.

Além disso, `IC` também é um _visitor_, portanto ele deve implementar todos os métodos definidos na classe `Visitor`. É nesses métodos que os códigos de cada estrutura do programa serão gerados. A visitação já começa no construtor, começando pela raiz da AST, mas para ela ter efeito é preciso implementar os métodos de visitação. Vamos implementar esses métodos gradativamente, sempre acompanhando o progresso.


### 6.4.1 - CI para `ProgramNode`, `BlockNode`, `DeclNode`, `AssignNode` e `VarNode`

Na classe `CI` deixe os métodos de visitação abaixo da seguinte forma:

```python
    def visit_program_node(self, node: ProgramNode):
        node.stmt.accept(self)
    

    def visit_block_node(self, node: BlockNode):
        for stmt in node.stmts:
            stmt.accept(self)
        
    
    def visit_decl_node(self, node: DeclNode):
        pass
        

    def visit_assign_node(self, node: AssignNode):
        arg = node.expr.accept(self)

        if (node.var.name, node.var.scope) not in self.__var_temp_map:
            temp = Temp(node.var.type)
            self.__var_temp_map[(node.var.name, node.var.scope)] = temp
        
        temp = node.var.accept(self)
        self.add_instr(Instr('=', arg, Op.EMPTY, temp))


    def visit_var_node(self, node: VarNode):
        return self.__var_temp_map[(node.name, node.scope)]
```

O `ProgramNode` apenas passa a visitação para seu comando, assim como o `BlockNode` passa para seus comandos. O `DeclNode` tem apenas função semântica, não é necessário gerar código para ele.

Uma atribuição DL na forma `a = b` gera uma instrução TAC `%1 = %2`, sendo sintaticamente bem parecidos. O método `visit_assign_node()` é o responsável por gerar esse código. Como sabemos, um nó `AssignNode` tem dois filhos: `var` e `expr`. Então o método começa gerando código para `expr`, chamando o método `node.expr.accept()`, o resultado dessa chamada é um temporário que contém o valor da sua expressão. Já o temporário de `var` é obtido de um dicionário que relaciona o par `(var, escopo)` com o temporário. Caso esse par não seja encontrado, um temporário é gerado para ele e colocado no dicionário. Por fim, é gerada a quádrupla do tipo `('=', %2, EMPTY, %1)` que representa o código TAC `%1 = %2`.

Faça as inclusões abaixo no módulo `__main__.py` para chamar o gerador de código intermediário e imprimir o código TAC

```diff
 from dlc.lex.lexer import Lexer
 from dlc.syntax.parser import Parser
 from dlc.semantic.checker import Checker
+from dlc.inter.ic import IC
 
 if __name__ == '__main__':
    ...
    checker = Checker(ast)
    print('\nAST com anotações semânticas')
    print(ast, '\n')
+   if checker.has_semantic_error:
+       exit()
+
+   #Geração de Código Intermediário
+   ic = IC(ast)
+   print("\nTAC")
+   print(ic, '\n')
 
    #Fim
    print('\nCompilação concluída com sucesso!')
```

Rode o projeto e veja que o TAC das atribuições é mostrado. Ele ainda pode apresentar valores de expressão nulos, pois ainda não foi implementado o IC das expressões.


### 6.4.2 - CI para `LiteralNode` e `ConvertNode`

Na classe `CI` deixe os métodos de visitação abaixo da seguinte forma:

```python
    def visit_literal_node(self, node: LiteralNode):
        return Const(node.type, node.value)

    def visit_convert_node(self, node: ConvertNode):
        arg = node.expr.accept(self)
        temp = Temp(node.type)
        self.add_instr(Instr('convert', arg, Op.EMPTY, temp))        
        return temp
```

O código intermediário para um `LiteralNode` apenas retorna um operando TAC `Const` com o mesmo tipo e valor do literal que o gerou.

Já o método que gera o CI para `ConvertNode`, gera o código para a expressão do nó, gera o temporário que irá guardar a expressão convertida e, por fim, gera a quádrupla. O resultado do método é o temporário, pois esse operando é obtido por outros métodos que vão usá-lo.

Execute o projeto e faça alguns testes. Você verá o CI de comandos que atribuem valores numéricos. Se você tentar atribuir um inteiro para uma variável real também verá o código TAC de coerção.




### 6.4.3 - CI para `BinaryNode`

Na classe `CI` deixe o método de visitação `visit_binary_node()` da seguinte forma:

```python
    def visit_binary_node(self, node: BinaryNode):
        arg1 = node.expr1.accept(self)
        arg2 = node.expr2.accept(self)
        temp = Temp(node.type)
        EMPTY = Op.EMPTY
        
        if node.token.tag == Tag.OR:
            #labels
            lbl_true = Label()
            lbl_false = Label()
            lbl_end = Label()
            #tests
            self.add_instr(Instr('if', arg1, EMPTY, lbl_true))
            self.add_instr(Instr('if', arg2, EMPTY, lbl_true))
            self.add_instr(Instr('goto', EMPTY, EMPTY, lbl_false))
            #true
            self.add_instr(Instr('label', EMPTY, EMPTY, lbl_true))
            self.add_instr(Instr('=', Const(Type.BOOL, True), EMPTY, temp))
            self.add_instr(Instr('goto', EMPTY, EMPTY, lbl_end))
            #false
            self.add_instr(Instr('label', EMPTY, EMPTY, lbl_false))
            self.add_instr(Instr('=', Const(Type.BOOL, False), EMPTY, temp))
            self.add_instr(Instr('goto', EMPTY, EMPTY, lbl_end))
            #end
            self.add_instr(Instr('label', EMPTY, EMPTY, lbl_end))
        else:   
            self.add_instr(Instr(node.operator, arg1, arg2, temp))
        
        return temp
```

O código TAC de um `BinaryNode` visa traduzir um código `a = b + c + d` para algo como
```text
%0 = b + c
%1 = %0 + d
```

Para isso, o método primeiro gera o código das duas expressões no nó. Cada uma delas irá gerar seu próprio código e devolver o seu respectivo operando (como um temporário ou constante). Esses dois operandos devem ser operados com o operador presente no nó e o resultado guardado em um temporário que é gerado nesse método. Depois disso, uma quadrupla `('+', b, c, a)` é gerada para uma expressão `a = b + c`.

Esse método seria bem mais simples se não fosse pela escolha de implementar o operador lógico `or` através de saltos (chamada de avaliação de curto-circuito). A escolha foi essa porque dependendo da arquitetura que for utilizada como linguagem alvo, essa operação pode não estar disponível, sendo necessária implementá-la dessa forma. Nesse cenário, implementar o TAC assim facilita a sua tradução para a linguagem alvo. Pesquise sobre a tradução do operador `or` usando curto-circuito e depois analise o código gerado.

Agora execute o projeto. Teste fazer a atribuição de uma expressão longa e note que essa expressão será dividida em várias expressões menores e seus valores intermediários guardados em temporários.




### 6.4.4 - CI para `IfNode` e `WriteNode`

Na classe `CI` deixe os métodos de visitação abaixo da seguinte forma:

```python
    def visit_if_node(self, node: IfNode):
        arg = node.expr.accept(self)
        lbl_end = Label()
        #test
        self.add_instr(Instr('iffalse', arg, Op.EMPTY, lbl_end))
        #true
        node.stmt.accept(self)
        self.add_instr(Instr('goto', Op.EMPTY, Op.EMPTY, lbl_end))
        #end
        self.add_instr(Instr('label', Op.EMPTY, Op.EMPTY, lbl_end))
        
    
    def visit_write_node(self, node: ConvertNode):
        arg = node.expr.accept(self)
        self.add_instr(Instr('print', arg, Op.EMPTY, Op.EMPTY))
```

A geração de código de um `IfNode` (que tem como filhos uma expressão e um comando) é feita pelo método `visit_if_node()`. O método gera o código para a expressão e guarda o operando resultante em `arg`, que é a expressão de condição do comando `se`. É gerada uma instrução de salto condicional para jogar o fluxo de execução para `lbl_end`, que marca a posição fora do corpo do `se`. Depois é gerada a instrução para o comando que é filho do nó e depois dele o rótulo é colocado.

A geração de código de um `WriteNode` é ainda mais simples. O método apenas gera o código da expressão chamando o método de visitação e depois gera a instrução TAC com o operador `print`.

Execute o projeto. Você já deve ver o código TAC completo. Analise o código TAC apresentado e o compare com o código-fonte dado como entrada.


### 6.4.5 - Interpretando o CI

Podemos interpretar o CI gerado, isso é muito interessante para ver o programa-fonte funcionando na prática. Para isso, vamos precisar adicionar alguns métodos à classe `CI`. Comece adicionando os seguintes métodos:

```python
    def update_label_index(self):
        for i, instr in enumerate(self.__instr):
            if instr.op == 'label':
                self.__label_map[instr.result] = i
    
    def label_index(self, label: str):
        return self.__label_map[label]
```

O método `update_label_index()` serve para indexar os rótulos do IC gerado. Isso é feito relacionando o rótulo com a linha em que ele se encontra. Esse método será chamado logo antes da interpretação. Esse método também deve ser chamado após qualquer alteração no IC, que pode ocorrer no caso de otimizações por exemplo. O método `label_index()` serve apenas para obter a linha de um rótulo mais facilmente.

Para processar as operações lógicas e aritméticas presentes no IC, vamos precisar do atributo e método abaixo, adicione-os à classe `IC`.

```python
    OPS = {
        '+': lambda a, b: a + b,
        '-': lambda a, b: a - b,
        '*': lambda a, b: a * b,
        '==': lambda a, b: a == b,
        '<': lambda a, b: a < b,
        '>': lambda a, b: a > b,
        '|': lambda a, b: a or b
    }

    @staticmethod
    def operate(op: str, value1, value2):
        value = IC.OPS[op](value1, value2)
        if isinstance(value, bool):
            return value
        elif isinstance(value, int):
            return c_int32(value).value
        elif isinstance(value, float):
            return c_double(value).value
```

O atributo `OPS` é um dicionário que mapeia o símbolo de uma operação com uma função. Esse mapa é usado no método estático `operate()` que calcula uma operação do tipo `a + b` e retorna o resultado. Para garantir que os valores inteiros e reais sejam de 32 e 64 bits respectivamente, são usados os `c_types` (`c_int32` e `c_double`).


O método `interpret()` abaixo é o responsável por fazer a interpretação do IC. Adicione esse método à classe `IC`.

```python
    def interpret(self):
        self.update_label_index()
        vars = {}
                
        def get_value(arg):
            if arg.is_temp:
                return vars[arg]
            if arg.is_const:
                return arg.value

        index = 0
        while True:
            if index >= len(self.__instr):
                break  

            op = self.__instr[index].op
            result = self.__instr[index].result
            value1 = get_value(self.__instr[index].arg1)
            value2 = get_value(self.__instr[index].arg2)
            
            if op == 'label':
                pass
            elif op == 'if':
                if value1:                    
                    index = self.__label_map[result]                    
                    continue
            elif op == 'iffalse':
                if not value1:
                    index = self.__label_map[result]
                    continue
            elif op == 'goto':
                index = self.__label_map[result]
                continue
            elif op == 'print':
                if isinstance(value1, float):
                    print(f'output: {value1:.4f}')
                else:
                    print(f'output: {int(value1)}')
            elif op == 'convert':
                vars[result] = float(value1)
            elif op == '=':
                vars[result] = value1
            else:
                vars[result] = IC.operate(op, value1, value2)
                
            index += 1        
```

Esse método interpreta a execução de cada instrução. Para isso ele inicia um laço que percorre todo o IC de cima para baixo, sendo que as instruções de salto (`if`, `iffalse` e `goto`) podem acessar qualquer outra linha usando a indexação de rótulos feita pelo método `update_label_index()`. Já a "memória desse ambiente de execução" é um dicionário chamado `vars` que relaciona um temporário com um valor. Interpretar qualquer instrução que envolva cálculo ou atribuição irá usar esse dicionário.

Para interpretar o CI, precisamos adicionar uma chamada ao método `interpret()` no módulo principal `__main__.py`. Faça a seguinte alteração:

```diff
 ...
 if __name__ == '__main__':
    ...
    #Geração de Código Intermediário
    ic = IC(ast)
    print("\nTAC")
    print(ic, '\n')
+   print('\nInterpretação do Código Intermediário')
+   ic.interpret()

    #Fim
    print('\nCompilação concluída com sucesso!')
```

Execute o projeto! O código intermediário é interpretado, apresentando as saídas no terminal.