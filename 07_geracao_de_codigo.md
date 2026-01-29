# 7 - Geração de código

A Geração de Código é a última etapa do processo de compilação, no qual o IC é traduzido para a linguagem alvo (normalmente _assembly_). O grande desafio desta etapa não é apenas a tradução funcional, mas a otimização de recursos finitos do _hardware_ para garantir performance. **O _back-end_ deste compilador tem como alvo a arquitetura x86-64 (x64), padrão dominante na computação pessoal contemporânea**.


Como os computadores possuem um número limitado de registradores, o compilador não pode simplesmente atribuir um registrador exclusivo para cada temporário criado na fase intermediária. É aqui que entra o Teste de Vivacidade (_Liveness Analysis_).

Este teste mapeia o "tempo de vida" de cada variável, identificando exatamente onde ela nasce e onde é usada pela última vez. Sem essa análise, o compilador seria obrigado a salvar e carregar valores da memória RAM constantemente (o que é extremamente lento), pois não saberia quando um registrador está livre para ser reutilizado.

Depois disso, a Seleção de Registradores utiliza os dados do teste de vivacidade para distribuir os recursos do processador com os temporários. Por exemplo, Se o Teste de Vivacidade mostra que o temporário %0 "morre" antes de %2 "nascer", o gerador de código pode atribuir a ambos o mesmo registrador físico.

Quando há mais variáveis vivas simultaneamente do que registradores disponíveis, o gerador de código decide quais valores devem ser temporariamente movidos para a pilha (stack), um processo conhecido como _spilling_.

**Aviso importante: para deixar a geração de código mais simples e enxuta, ela não irá considerar o tipo real, i.e., o código-fonte só terá um código-alvo equivalente se ele conter apenas tipos inteiros e booleanos.**



## 7.1 - Teste de vivacidade

O Teste de Vivacidade (ou análise de _Liveness_) é uma técnica essencial para a alocação de registradores. O seu algoritmo utiliza uma abordagem linear simples para determinar o intervalo de vida (_live range_) de cada temporário no código TAC.

Crie o arquivo `src/dlc/codegen/live_range.py` e acrescente o código da classe `LiveRange` abaixo:

```python
from dlc.inter.ic import IC

class LiveRange:
    def __init__(self):
        self.start = None
        self.end = None
    
    def __str__(self):
        return f'({self.start}, {self.end})'
    
    def __repr__(self):
        return str(self)
    
    @staticmethod
    def compute_live_ranges(ic: IC):
        live_ranges = {}
        for i, instr in enumerate(ic):
            vars = []

            if instr.arg1.is_temp:
                vars.append(instr.arg1)
            if instr.arg2.is_temp:
                vars.append(instr.arg2)
            if instr.result.is_temp:
                vars.append(instr.result)

            for var in vars:
                if var not in live_ranges:
                    live_ranges[var] = LiveRange()
                if live_ranges[var].start is None:
                    live_ranges[var].start = i
                live_ranges[var].end = i        
        return live_ranges
```

A classe `LiveRange` é uma estrutura que armazena o início e o fim de vida de cada variável (que nesse caso são apenas temporários). Que faz a análise de vivacidade é o método estático `compute_live_ranges()` que recebe como parâmetro um IC e retorna um dicionário que relaciona cada temporário com seu intervalo de vida.


O algoritmo funciona através de uma varredura sequencial sobre a lista de instruções do IC. Para cada instrução no índice (ou linha) `i`, ele verifica os campos `arg1`, `arg2` e `result`, pois esses podem ser temporários. Se é a primeira vez que o temporário aparece, o índice `i` é marcado como o início de sua vida. A cada nova aparição do mesmo temporário (seja lido ou escrito), o fim de vida é atualizado para o índice `i`.

Ao final, o live_ranges conterá o primeiro e o último momento em que cada variável temporária foi "vista". Conhecer esse intervalo é importante, pois nele o temporário precisa ocupar espaço na memória ou em um registrador.

A seguir temos um exemplo de entrada (TAC) e saída (intervalo de vida) do método `compute_live_ranges()`. O temporário `%1` é definido pela primeira vez na linha 1 e usado pela última vez na linha 4, por isso seu intervalo de vida é `(1, 4)`.

<table width="100%">
<tr>
<th width="50%"> TAC </th>
<th width="50%"> Intervalo de vida </th>
</tr>
<tr>
<td>

```text
0 | %0 = 2 + 3
1 | %1 = %0 * 4
2 | %2 = 5 - 1
3 | %3 = %2 / 2
4 | %4 = %1 + %3
5 | %5 = %4 + 20
6 | %6 = %5 * %4
7 | print %6
```

</td>

<td>

```text
%0 = (0, 1)
%1 = (1, 4)
%2 = (2, 3)
%3 = (3, 4)
%4 = (4, 6)
%5 = (5, 6)
%6 = (6, 7)
```

</td>

</tr>
</table>



## 7.2 - Alocação de registradores

A alocação de registradores por `Linear Scan` é uma alternativa eficiente e veloz à complexa coloração de grafos. Em vez de construir uma rede de interferências, ela processa os intervalos de vida linearmente. A alocação de registradores é implementada na classe `LinearScanRegisterAllocation`.

Crie o arquivo `src/dlc/codegen/reg_alloc.py` e coloque o seguinte código:

```python
class LinearScanRegisterAllocation:
    
    def __init__(self, live_ranges, registers):
        self.__live_ranges = live_ranges
        self.__map = {}
        self.__free_registers = list(range(len(live_ranges)-1, -1, -1))        
        self.__active_vars = []
        #registers
        self.register_map = {}
        #spills
        self.spill_map = {}
        self.spill_count = 0
    
        for var in self.__live_ranges: #foreach live ranges in order of increasing start point
            self.__expire_old_ranges(var)                        
            self.__map[var] = self.__free_registers.pop() #a register removed from pool of free registers
            self.__add_to_active_sorted_by_increasing_end_point(var) #add var to active sorted by increasing end point
        
        N = len(registers)
        max_spill = -1
        for var, value in self.__map.items():
            if value < N:
                self.register_map[var] = registers[value]
            else:
                spill = value - N
                self.spill_map[var] = (spill+1) * var.type.size #self.spill_map[var] = spill
                max_spill = max(spill, max_spill)
        if max_spill != -1:
            self.spill_count = max_spill + 1

    def __add_to_active_sorted_by_increasing_end_point(self, var):
        k = 0
        while k < len(self.__active_vars) and self.__live_ranges[self.__active_vars[k]].end <= self.__live_ranges[var].end:
            k += 1
        self.__active_vars.insert(k, var)

    def __expire_old_ranges(self, var):
        for active in self.__active_vars[:]: #foreach in order of increasing end point
            if self.__live_ranges[active].end >= self.__live_ranges[var].start:
                break
            self.__active_vars.remove(active) #remove var from active
            self.__free_registers.append(self.__map[active]) #add register[var] to pool of free registers
```

O algoritmo tem como entrada os intervalos de vida e a lista de registradores disponíveis. Ele começa assumindo que os intervalos de vida estão ordenados pelo ponto de início (_start_). Ele mantém uma lista de variáveis ativas (aquelas que já "nasceram", mas ainda não "morreram") e uma pilha de registradores livres.

Para cada nova variável que surge no código, o algoritmo executa três passos críticos: (i) Expiração: antes de alocar espaço para a nova variável, ele olha para as variáveis ativas, se o fim da vida (_end_) de uma variável antiga for menor que o início da vida da nova, essa variável antiga é removida e seu registrador é devolvido para a pilha de livres; (ii) Atribuição: ele retira um registrador da pilha de livres e o entrega à variável atual; (iii) Atualização de Ativos: a nova variável é inserida na lista `__active_vars`, mantendo-a ordenada pelo ponto de término para facilitar a próxima expiração.

O código lida com o limite físico do _hardware_ através das seguintes regras: Se o índice do registrador atribuído (`value`) for menor que o número de registradores físicos disponíveis (`N`), a variável ganha um registrador real; Caso contrário, ocorre o _spilling_, i.e., a variável é mapeada para uma posição na memória (pilha), calculada com base no tamanho do tipo do dado.


## 7.3 - Geração de código x64

A geração de código é implementada na classe `X64CodeGenerator`. Crie o arquivo `src/dlc/codegen/x64_codegen.py` e coloque nele o seguinte código:

```python
from dlc.semantic.type import Type
from dlc.inter.ic import IC
from dlc.codegen.live_range import LiveRange
from dlc.codegen.reg_alloc import LinearScanRegisterAllocation


class X64CodeGenerator():
    OP_ARITH = {
        '+': 'add', 
        '-': 'sub', 
        '*': 'imul', 
    }

    OP_REL = {
        '==': 'sete', 
        '<': 'setl', 
        '>': 'setg'
    }
    
    # Registradores de 32bits de propósito geral preservados 
    REGISTERS = ['r12d', 'r13d', 'r14d', 'r15d'] #[r12d..r15d]
    
    # Registradores para operações
    ACC_REG = 'eax' #rax 64bits / eax 32bits
    CALL_ARG_REG = 'edi'
    

    # Alinhamento em 16 bytes (SysV ABI)
    def __align16(self, size: int) -> int:
        return (size + 15) // 16 * 16
    

    def __resolve_arg(self, arg):
        if arg.is_label:
            return f'L{arg.number}'
        elif arg.is_const:
            return str(arg)
        if arg in self.reg_alloc:
            return self.reg_alloc[arg]
        elif arg in self.spill_loc:
            offset = self.spill_loc[arg]
            return f'[rbp - {offset}]'


    def __init__(self, ic: IC):
        # Alocação de registros
        live_ranges = LiveRange.compute_live_ranges(ic)
        scan_reg_alloc = LinearScanRegisterAllocation(live_ranges, self.REGISTERS)
        
        # Atributos
        self.code = []
        self.reg_alloc = scan_reg_alloc.register_map
        self.spill_loc = scan_reg_alloc.spill_map

        # Cálculo do frame
        raw_frame_size = scan_reg_alloc.spill_count * Type.INT.size
        frame_size = self.__align16(raw_frame_size)

        
        # Cabeçalho
        self.code.extend([
            '# Compilar com: gcc prog.s -o prog', #-no-pie
            '.intel_syntax noprefix',
            '',
            '.section .text',
            '.globl main',
            '.extern printf',
            '',
            'main:',
            '\t# stack',
            '\tpush rbp',
            '\tmov rbp, rsp',
            f'\tsub rsp, {frame_size}',
            ''
        ])


        # Gerar código para cada instrução
        for instr in ic:
            dest = self.__resolve_arg(instr.result)
            arg1 = self.__resolve_arg(instr.arg1)
            arg2 = self.__resolve_arg(instr.arg2)

            self.code.append(f'\t# {instr}')
            match instr.op:
                case 'label':
                    self.code.append(f'\t{dest}:')
                
                case 'goto':
                    self.code.append(f'\tjmp {dest}')

                case 'if':
                    self.code.append(f'\tmov {self.ACC_REG}, {arg1}')
                    self.code.append(f'\tcmp {self.ACC_REG}, 0')
                    self.code.append(f'\tjne {dest}')

                case 'iffalse':
                    self.code.append(f'\tmov {self.ACC_REG}, {arg1}')
                    self.code.append(f'\tcmp {self.ACC_REG}, 0')
                    self.code.append(f'\tje {dest}')
                
                case 'print':
                    self.code.append(f'\tmov {self.CALL_ARG_REG}, {arg1}')
                    self.code.append('\tcall print_int')
                
                case '=':  # Assign
                    self.code.append(f'\tmov {self.ACC_REG}, {arg1}')
                    self.code.append(f'\tmov {dest}, {self.ACC_REG}')
                
                case _:
                    if instr.op in self.OP_ARITH: # Operações aritméticas
                        self.code.append(f'\tmov {self.ACC_REG}, {arg1}')
                        self.code.append(f'\t{self.OP_ARITH[instr.op]} {self.ACC_REG}, {arg2}')
                        self.code.append(f'\tmov {dest}, {self.ACC_REG}')
                    else: # Operações relacionais
                        self.code.append(f'\tmov {self.ACC_REG}, {arg1}')
                        self.code.append(f'\tcmp {self.ACC_REG}, {arg2}')
                        self.code.append(f'\t{self.OP_REL[instr.op]} al')
                        self.code.append(f'\tmovzx {self.ACC_REG}, al')
                        self.code.append(f'\tmov {dest}, {self.ACC_REG}')



        # Epílogo
        self.code.extend([
            '\t# finaliza',
            'leave',
            '\tmov eax, 0',
            '\tret',
            '',
            '# ---------------------------------------------------------',
            '# Rotina: print_int',
            '# ---------------------------------------------------------',
            'print_int:',
            '    push rbp',
            '    mov rbp, rsp',
            '    sub rsp, 16',
            '    mov esi, edi',
            '    lea rdi, [rip + fmt_int]',
            '    xor eax, eax',
            '    call printf',
            '    leave',
            '    ret',
            '',
            '.section .rodata',
            '\tfmt_int:    .string "output: %d\\n"',
            '',
            '.section .note.GNU-stack,"",@progbits\n'
        ])
```

O código gerado é estruturado com um cabeçalho e um epílogo fixos. O epílogo inclui a rotina print_int, que encapsula a chamada à função printf da biblioteca padrão C, permitindo que o comando escreva do programa-fonte exiba valores inteiros no terminal. O núcleo da tradução reside entre essas duas seções, onde as quádruplas do código intermediário são convertidas em instruções x64.

Durante o percurso sequencial das instruções do IC, ocorre a resolução de operandos (`arg1`, `arg2` e `result`). Nesse processo, cada temporário é mapeado para o seu recurso físico correspondente: um registrador de 32 bits, caso tenha sido contemplado pelo alocador, ou um endereço de memória (_offset_ no _stack frame_), caso tenha ocorrido _spilling_. Rótulos e literais são formatados para a sintaxe Intel exigida pelo montador.

A tradução é simplificada pelo uso dos dicionários `OP_ARITH` e `OP_REL`, que realizam o mapeamento direto entre os operadores do IC e as instruções mnemônicas do x64. Como a arquitetura x64 é predominantemente de dois operandos, a geração de código utiliza o registrador `eax` como acumulador temporário para realizar as operações e, em seguida, mover o resultado para o destino final.


## 7.4 - Executando o projeto

Por fim, para vermos o resultado da geração de código, precisamos efetivar a geração de código no módulo principal. O código completo e final do módulo `__main__py` é o seguinte:

```python
from dlc.lex.lexer import Lexer
from dlc.syntax.parser import Parser
from dlc.semantic.checker import Checker
from dlc.inter.ic import IC
from dlc.codegen.x64_codegen import X64CodeGenerator
from pathlib import Path
import sys
import subprocess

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
    if checker.has_semantic_error:
        exit()

    #Geração de Código Intermediário
    ic = IC(ast)
    print("\nTAC")
    print(ic, '\n')
    print('\nInterpretação do Código Intermediário')
    ic.interpret()

    #Geração de código x64
    code = X64CodeGenerator(ic).code

    file_name = 'out/prog.s'
    Path(file_name).parent.mkdir(parents=True, exist_ok=True)
    file = open(file_name, 'w')
    file.write('\n'.join(code))
    file.close()
    print('\n\nSaída do programa alvo gerado')
    subprocess.run(['gcc', file_name, '-o', 'out/prog'], check=True)
    subprocess.run(['./out/prog'], check=True)

    #Fim
    print('\nCompilação concluída com sucesso!')
```

Por uma questão de comodidade o programa gerado é executado depois de ser gerado, dessa forma podemos ver a saída da interpretação do código TAC e logo depois a saída da execução do programa executável. É claro que um compilador prático não imprime árvores sintáticas, não interpreta IC e muito menos executa o programa gerado, mas como o foco aqui é entender o processo de compilação, o compilador vai mostrar todas essas coisas.

O compilador está completo! Execute o projeto. Lembre que esta versão da geração de código só funciona com tipos inteiros e booleanos. Faça testes visando utilizar todos os recursos da linguagem-fonte. Observe o código _assembly_ gerado que está no arquivo `out/prog.s`.


