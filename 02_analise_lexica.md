# 2 - Análise Léxica

## 2.1 - Papel da análise léxica

A **Análise Léxica** é a primeira etapa do processo de compilação que consiste em percorrer todo o código-fonte para gerar uma sequência de _tokens_ que representam as menores unidades significativas da linguagem. Um componente chamado **_lexer_** é o responsável por fazer a análise léxica e **ele tem como entrada um código-fonte e como saída uma sequência de _tokens_**.

Um _token_ é uma estrutura formada por um tipo e um valor, geralmente sendo representados na forma `<tag,lexema>`. A _tag_ é um símbolo abstrato que define um tipo para o lexema, que por sua vez é uma sequência de texto do código-fonte com um padrão específico. O _token_ também pode guardar a linha no qual o lexema foi encontrado dentro do código-fonte. A seguir vemos a sequência de _tokens_ que deve ser gerada para o código-fonte em linguagem DL dado como exemplo.

<table width="100%">
<tr>
<th width="50%"> Código-fonte </th>
<th width="50%"> <i>Tokens</i> </th>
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
<PROGRAM> <ID,'area_circulo'> <BEGIN>
<INT> <ID,'raio> <SEMI>
<BOOL> <ID, 'positivo'> <SEMI>
<ID,'raio'> <ASSIGN> <LIT_INT,'5'> <SEMI>
<ID, 'positivo'> <ASSIGN> <LPAREN> <ID,'raio'> <GT> <LIT_INT,'1'> <OR> <ID,'raio'> <EQ> <LIT_INT,'1'> <RPAREN> <SEMI>
<IF> <LPAREN> <ID,'positivo'> <EQ> <LIT_TRUE> <RPAREN> <BEGIN>
<REAL> <ID,'area'> <SEMI>
<ID,'area'> <ASSIGN> <LIT_REAL,'3.1415'> <MUL> <ID,'raio'> <MUL> <ID,'raio'> <SEMI>
<WRITE> <LPAREN> <ID,'area'> <RPAREN> <SEMI>
<END> <SEMI>
<END> <DOT> <EOF>
```

</td>

</tr>
</table>


## 2.2 - Classe `Tag`

Para iniciar a implementação do nosso _lexer_, criaremos uma classe chamada `Tag` para enumerar todos os _tags_ de que precisaremos. Vamos começar por aqueles que têm um padrão mais simples, como os _tags_ para operadores e delimitadores. Para isso, crie o arquivo `src/dlc/lex/tag.py` com o seguinte código:

```python
from enum import Enum, auto

class Tag(Enum):

    #Operadores e delimitadores
    ASSIGN = '='
    SUM = '+'
    SUB = '-'
    MUL = '*'
    EQ = '=='
    LT = '<'
    GT = '>'
    OR = '|'
    SEMI = ';'
    DOT = '.'
    LPAREN = '('
    RPAREN = ')'

    #Outros
    EOF = auto()
    UNK = auto()

    def __str__(self):
        return self.value
    
    def __repr__(self):
        return f'<Tag: {self.name}>'
```

Há também dois _tags_ especiais: `EOF` e `UNK`. A _tag_ `EOF` serve para retornarmos um _token_ que representa o fim do arquivo, sendo importante para indicar que o código-fonte foi todo processado. Já a _tag_ `UNK` será usada para criarmos _tokens_ para padrões desconhecidos presentes na entrada, a presença de um _token_ desse tipo implica em um erro léxico.

Sempre que precisarmos detectar algum outro tipo de _token_, voltaremos nessa classe para adicionar uma nova _tag_.


## 2.3 - Classe `Token`

A classe `Token` deve ser uma estrutura para guardar a _tag_, o lexema e a linha de um _token_. Para isso, crie o arquivo `src/dlc/lex/token.py` com o seguinte conteúdo:

```python
from dlc.lex.tag import Tag

class Token:
    
    def __init__(self, line:int, tag: Tag, lexeme: str=None):
        self.line = line
        self.tag = tag
        self.lexeme = lexeme

    def __str__(self):
        if self.lexeme:
            return f"<{self.tag.name}, '{self.lexeme}'>"
        return f'<{self.tag.name}>'

    def __repr__(self):
        return f'<Token: {str(self)} at line {self.line}>'
```

A partir dessa classe `Token` já podemos instanciar qualquer tipo de _token_ que esteja enumerado em `Tag`.



## 2.4 - Classe `Lexer`

A classe `Lexer` é a que de fato processa o código-fonte procurando por padrões. Crie o arquivo `src/dlc/lex/lexer.py` com o seguinte conteúdo:

```python
from dlc.lex.tag import Tag
from dlc.lex.token import Token

class Lexer:
    EOF_CHAR = ''

    def __init__(self, input_stream):
        self.__input = input_stream
        self.line = 1
        self.peek = ' '

    def __next_char(self):
        if (self.peek == '\n'):
            self.line += 1
        self.peek = self.__input.read(1)
        return self.peek

    def next_token(self):
        next_char = self.__next_char

        while self.peek in [' ', '\n', '\t', '\r']:
            next_char()

        match self.peek:
            case Tag.ASSIGN.value:
                next_char()
                if self.peek == Tag.ASSIGN.value:
                    next_char()
                    return Token(self.line, Tag.EQ)
                return Token(self.line, Tag.ASSIGN)
            case Tag.SUM.value:
                next_char()
                return Token(self.line, Tag.SUM)
            case Tag.SUB.value:
                next_char()
                return Token(self.line, Tag.SUB)
            case Tag.MUL.value:
                next_char()
                return Token(self.line, Tag.MUL)
            case Tag.OR.value:
                next_char()
                return Token(self.line, Tag.OR)
            case Tag.LT.value:
                next_char()
                return Token(self.line, Tag.LT)
            case Tag.GT.value:
                next_char()
                return Token(self.line, Tag.GT)
            case Tag.SEMI.value:
                next_char()
                return Token(self.line, Tag.SEMI)
            case Tag.DOT.value:
                next_char()
                return Token(self.line, Tag.DOT)
            case Tag.LPAREN.value:
                next_char()
                return Token(self.line, Tag.LPAREN)
            case Tag.RPAREN.value:
                next_char()
                return Token(self.line, Tag.RPAREN)
            case Lexer.EOF_CHAR:
                return Token(self.line, Tag.EOF)

        unk = self.peek
        next_char()
        return Token(self.line, Tag.UNK, unk)
```

O método `__init__()` recebe como argumento o o fluxo de entrada de dados do arquivo que contém o código-fonte. O atributo `line` manterá o controle da contagem de linhas e o atributo `peek` guarda o último caractere lido. O método `__next_char()` faz o controle da contagem das linhas e, principalmente, lê o próximo caractere do arquivo, guardando esse valor em `peek`.

O método mais importante de `Lexer` é o `next_token()`, pois é nele que os padrões são verificados e os _tokens_ são criados e retornados. É nele também que ignoramos espaços em branco e comentários.

Sempre que quisermos um novo _token_, chamamos `next_token()`. A cada chamada ele deve ignorar os espaços em branco, encontrar um padrão e retornar o _token_ correspondente. O primeiro comando `while` desse método está sendo responsável por ignorar os espaços em branco, pois ele só para quando encontra um caractere que não é considerado espaço em branco, avançando para a verificação dos padrões.

Por enquanto, estamos apenas verificando os padrões mais simples, esses padrões são de apenas um ou dois caracteres em ordem. Então para gerar um _token_ `<SUM>`, por exemplo, basta: (i) verificar se o caractere atual é `'+'`; (ii) avançar para o próximo caractere; (iii) criar e retornar o _token_. É importante lembrar de avançar para o próximo caractere sempre depois que o caractere atual for processado.

No caso de padrões com o mesmo prefixo, como `'='` e '`==`', só podemos retornar um _token_ `<ASSIGN>` depois de confirmar que o próximo caractere não forma o padrão do _token_ `<EQ>`. Note que quando um _token_ `<ASSIGN>` é retornado, antes não há avanço para o próximo caractere, isso acontece porque o caractere atual não faz parte desse _token_, sendo deixado para a próxima chamada.

Se o padrão encontrado na entrada não for reconhecido, o método `next_token()` retorna um _token_ desconhecido (_tag_ `UNK`), implicando em um erro léxico.


## 2.5 - Testando o _lexer_

Nesse momento o _lexer_ já deve poder gerar alguns _tokens_ de um código-fonte na linguagem DL. Para verificar isso, vamos novamente alterar o arquivo `__main__.py`, deixando-o da seguinte forma:

```diff
import sys
+from dlc.lex.lexer import Lexer, Tag

if __name__ == '__main__':
    #Entrada
    if len(sys.argv) != 2:
        print('Argumentos inválidos! Esperado um caminho ' +
              'de arquivo para um programa na linguagem DL.')
        exit()
    file_input = sys.argv[1]
-   print(file_input)
+
+   #Análise Léxica
+   lexer = Lexer(open(file_input, 'r'))
+   token = lexer.next_token()
+   while token.tag != Tag.EOF:
+       print(token)
+       token = lexer.next_token()
```

Agora execute o projeto e note que vários _tokens_ são impressos no terminal, sendo que a maioria deles é de tipo desconhecido. Verifique se os tipos de _tokens_ que já implementamos estão listados de acordo. Daqui pra frente vamos adicionar os tipos de _tokens_ que estão faltando.


## 2.6 - _Tokens_ para literais numéricos

A linguagem DL tem dois literais numéricos que queremos reconhecer: `inteiro` e `real`. Nessa linguagem, um lexema do tipo inteiro tem o padrão `digit+`, ou seja, uma sequência de um ou mais dígitos. Já o lexema do tipo real tem o padrão `digit+ . digit*` que é uma sequência de um ou mais dígitos concatenada com um ponto que por sua vez é concatenado com zero ou mais dígitos.

Sempre que quisermos gerar _tokens_ de tipos novos no nosso _lexer_ precisamos: (i) adicionar a nova _tag_ na classe `Tag`; (ii) verificar o padrão e criar o _token_ no método `next_token()` da classe `Lexer`.

 Então para reconhecer os literais numéricos precisamos adicionar as _tags_ correspondentes na enumeração da classe `Tag` da seguinte forma:

```diff
class Tag(Enum):
    ...
+   #Literais numéricos
+   LIT_INT = auto()
+   LIT_REAL = auto()
    ...
```

Agora no método `next_token()` da classe `Lexer` vamos adicionar um caso padrão na cláusula `match` para tratar os lexemas com padrões mais complexos. Acrescente esse novo caso de acordo com o código abaixo:

```diff
class Lexer:
    ...
    def next_token(self):
        pass 
        ...
        match self.peek: 
            ...
+           case _:
+               lex = ''
+               if self.peek.isdigit():
+                   while self.peek.isdigit():
+                       lex += self.peek
+                       next_char()
+                   if self.peek != '.':
+                       return Token(self.line, Tag.LIT_INT, lex)
+                   
+                   while True:
+                       lex += self.peek
+                       next_char()
+                       if not self.peek.isdigit():
+                           break
+                   return Token(self.line, Tag.LIT_REAL, lex)
            ...
```

Ao chamar o método `next_token()`, o fluxo de execução cai no caso padrão quando o caractere mais recente lido do código-fonte é um dígito, a partir daí todos os dígitos subsequentes são concatenados formando lexema de dígitos como `'1024'`, por exemplo. Quando o primeiro caractere não numérico é encontrado, temos duas possibilidades:
- Se esse caractere não é um ponto, então o lexema tem um padrão `LIT_INT`;
- Caso contrário, o ponto também é concatenado ao lexema e depois dele todos os dígitos numéricos subsequentes, formando no final um lexema com um padrão `LIT_REAL`.

Execute o projeto e note que agora os literais inteiros e reais presentes no código-fonte têm os seus respectivos _tokens_ reconhecidos e listados na saída.


## 2.7 - _Tokens_ para identificadores

Os identificadores (_tag_ `ID`) são unidades do código que dão nomes às variáveis, contantes, funções e etc. Os identificadores aqui têm o padrão `letter (letter | digit)*`. Então vamos adicionar o _tag_ `ID` na classe `Tag` da seguinte forma:

```diff
class Tag(Enum):
    ...
+   ID = auto()
    ...
```

Agora no método `next_token()` da classe `Lexer`, acrecente uma cláusula `elif` ao `if` que verifica os dígitos com o seguinte código:

```diff
class Lexer:
    ...
    def next_token(self):
        pass 
        ...
        match self.peek: 
            ...
            case _:
                lex = ''
                if self.peek.isdigit():
                    ...
                    return Token(self.line, Tag.LIT_REAL, lex)
+               elif ( self.peek.isalpha() or self.peek == '_' ):
+                   while( self.peek.isalnum() or self.peek == '_' ):
+                       lex += self.peek
+                       next_char()
+                   return Token(self.line, Tag.ID, lex)
            ...
```

Com essa alteração, o caso padrão após verificar que o caractere não é um dígito, ele verifica se ele é uma letra. Caso o caractere seja uma letra, ela é concatenada com as letras subsequentes, formando um lexema como `"nome_da_variavel"`, por exemplo.

Execute o projeto e note que não há mais _tokens_ desconhecidos e que os nomes das variáveis e do programa geraram um _tokens_ do tipo `ID`. Por outro lado, palavras-reservadas da linguagem também geraram _tokens_ do tipo `ID`. Vamos resolver isso na próxima seção.


## 2.8 - _Tokens_ para palavras reservadas

As palavras reservadas (como `programa`, `inicio`, `se`) têm o mesmo padrão dos identificadores. É por esse motivo que o nosso _lexer_ atual está gerando _tokens_ do tipo `ID` para elas. Entretanto, o correto é que cada palavra reservada gere um _token_ com um tipo específico.

Para corrigir isso, precisamos adicionar na enumeração da classe `Tag` um tipo para cada palavra reservada da seguinte forma:

```diff
class Tag(Enum):
    ...
+   #Reserved Words
+   PROGRAM = 'programa'
+   BEGIN = 'inicio'
+   END = 'fim'
+   WRITE = 'escreva'
+   IF = 'se'
+   INT = 'inteiro'
+   REAL = 'real'
+   BOOL = 'booleano'
+   LIT_TRUE = 'verdade'
+   LIT_FALSE = 'falso'
    ...
```

Para diferenciar as palavras reservadas dos identificadores, adicionamos cada palavra reservada como chave de um dicionário, tendo como valor a sua respectiva _tag_. Fazemos isso no método construtor da classe `Lexer`, adicionando um dicionário de palavras reservadas da seguinte forma:

```diff
class Lexer:
    EOF_CHAR = ''

    def __init__(self, file_name: str):
        self.__file = open(file_name, 'r')
        self.line = 1
        self.peek = ' '
+       #Keywords
+       self.__words = {}
+       self.__words[Tag.PROGRAM.value] = Tag.PROGRAM
+       self.__words[Tag.BEGIN.value] = Tag.BEGIN
+       self.__words[Tag.END.value] = Tag.END
+       self.__words[Tag.WRITE.value] = Tag.WRITE
+       self.__words[Tag.IF.value] = Tag.IF
+       self.__words[Tag.INT.value] = Tag.INT
+       self.__words[Tag.REAL.value] = Tag.REAL
+       self.__words[Tag.BOOL.value] = Tag.BOOL
+       self.__words[Tag.LIT_TRUE.value] = Tag.LIT_TRUE
+       self.__words[Tag.LIT_FALSE.value] = Tag.LIT_FALSE
```

Por fim, no método `next_token()`, antes de retornar um _token_ do tipo `ID`, precisa verificar se o lexema está presenta no dicionário de palavras reservadas. Se ele estiver no dicionário, o tipo do _token_ é o valor encontrado no dicionário (e portanto uma das palavras reservadas), caso contrário é um `ID`. Adicione essa funcionalidade da seguinte forma:

```diff
class Lexer:
    ...
    def next_token(self):
        pass 
        ...
        match self.peek: 
            ...
            case _:
                lex = ''
                if self.peek.isdigit():
                    ...
                    return Token(self.line, Tag.LIT_REAL, lex)
                elif ( self.peek.isalpha() or self.peek == '_' ):
                    while( self.peek.isalnum() or self.peek == '_' ):
                        lex += self.peek
                        next_char()
+                   if ( lex in self.__words ):
+                       return Token(self.line, self.__words[lex], lex)
                    return Token(self.line, Tag.ID, lex)

            ...
```

Execute o projeto e note que todos os _tokens_ foram devidamente obtidos para o código-fonte dado como entrada.