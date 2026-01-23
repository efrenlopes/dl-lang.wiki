# Geração de código intermediário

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





## TAC, quádruplas e operandos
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



## Implementando os operandos
Note que, dependendo da operação: o operando `result` pode ser um temporário, um rótulo ou até nulo; os operandos `arg1` e `arg2` podem ser um temporário, um valor constante ou nulo. Para gerar o código intermediário será muito útil distinguir esses operandos de forma fácil, por isso vamos criar algumas classes para eles.

Crie o arquivo `src/dl/inter/operand.py` com o conteúdo a seguir:

```python
from abc import ABC, abstractmethod
from dl.semantic.type import Type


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


## Implementado a quádrupla

A estrutura chamada de quádrupla é apenas uma das formas de se representar instruções TAC. Aqui nós usaremos quádruplas, mas chamaremos a classe por um nome mais genérico e conhecido, que é instrução.

Crie o arquivo `src/dl/inter/instr.py` com o conteúdo abaixo:

```python
from dl.inter.operand import Op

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


## Implementando o gerador de código intermediário

