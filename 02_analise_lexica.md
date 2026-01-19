# Análise Léxica

## Entrada e saída da análise léxica
A **Análise Léxica** é a primeira etapa do processo de compilação que consiste em percorrer todo o código-fonte para gerar uma sequência de _tokens_ que representam as menores unidades significativas da linguagem. Um componente chamado **_lexer_** é o responsável por fazer a análise léxica e ele tem como entrada o código-fonte e como saída a sequência de _tokens_.

Um _token_ é uma estrutura formada por um tipo e um valor, geralmente sendo representados na forma $<tag,~lexema>$. A _tag_ é um símbolo abstrato que define um tipo para o lexema, que por sua vez é uma sequência de texto do código-fonte com um padrão específico. O _token_ também pode guardar a linha no qual o lexema foi encontrado dentro do código-fonte. A seguir vemos a sequência de tokens que deve ser gerada para o código-fonte em linguagem DL dado como exemplo.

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
    raio = 5;
    se (raio > 1 | raio == 1) inicio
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
<ID,'raio'> <ASSIGN> <LIT_INT,'5'> <SEMI>
<IF> <LPAREN> <ID,'raio'> <GT> <LIT_INT,'1'> <OR> <ID,'raio'> <EQ> <LIT_INT,'1'> <RPAREN> <BEGIN>
<REAL> <ID,'area'> <SEMI>
<ID,'area'> <ASSIGN> <LIT_REAL,'3.1415'> <MUL> <ID,'raio'> <MUL> <ID,'raio'> <SEMI>
<WRITE> <LPAREN> <ID,'area'> <RPAREN> <SEMI>
<END> <SEMI>
<END> <DOT> <EOF>
```

</td>

</tr>
</table>


## Classe `Tag`

Para iniciar a implementação do nosso _lexer_, criaremos uma classe chamada `Tag` para enumerar todos os _tags_ de que precisaremos. Vamos começar por aqueles que têm um padrão mais simples, como os _tags_ para operadores e delimitadores. Para isso, crie o arquivo `src/dl/lex/tag.py` com o seguinte código:

```python
from enum import Enum, auto

class Tag(Enum):

    #Operadores e delimitadores
    ASSIGN = auto()
    SUM = auto()
    SUB = auto()
    MUL = auto()
    EQ = auto()
    LT = auto()
    GT = auto()
    OR = auto()
    SEMI = auto()
    DOT = auto()
    LPAREN = auto()
    RPAREN = auto()

    #Outros
    EOF = auto()
    UNK = auto()

    def __str__(self):
        return self.name
    
    def __repr__(self):
        return f'<Tag: {str(self)}>'
```

Adicionamos também dois _tags_ especiais: `EOF` e `UNK`. A _tag_ `EOF` serve para retornarmos um _token_ que representa o fim do arquivo, sendo importante para indicar que o código-fonte foi todo processado. Já a _tag_ `UNK` será usada para criarmos _tokens_ para padrões desconhecidos presentes na entrada, a presença de um _token_ desse tipo acusa um erro léxico.

Sempre que precisarmos detectar algum outro tipo de _token_, voltaremos nessa classe para adicionar uma nova _tag_.


## Classe `Token`

A classe `Token` deve ser uma estrutura para guardar a _tag_, o lexema e a linha de um _token_. Para isso, crie o arquivo `src/dl/lex/token.py` com o seguinte conteúdo:

```python
from dl.lex.tag import Tag

class Token:
    
    def __init__(self, tag: Tag, lexeme: str, line: int):
        self.tag = tag
        self.lexeme = lexeme
        self.line = line

    def __str__(self):
        return f"<{self.tag}, '{self.lexeme}'>"

    def __repr__(self):
        return f'<Token: {str(self)} at line {self.line}>'
```

A partir da da classe `Token` já podemos criar qualquer tipo de _token_ que esteja enumerado em `Tag`.


## Classe `Lexer`
A classe `Lexer` é a que de fato processa o código-fonte procurando por padrões. Crie o arquivo `src/dl/lex/lexer.py` com o seguinte conteúdo:

```python
from dl.lex.tag import Tag
from dl.lex.token import Token

class Lexer:
    EOF_CHAR = ''

    def __init__(self, file_name: str):
        self.__file = open(file_name, 'r')
        self.line = 1
        self.peek = ' '

    def __next_char(self):
        if (self.peek == '\n'):
            self.line += 1
        self.peek = self.__file.read(1)
        return self.peek

    def next_token(self):
        next_char = self.__next_char

        while self.peek in [' ', '\n', '\t', '\r']:
            next_char()

        match self.peek:
            case '=':
                next_char()
                if self.peek == '=':
                    next_char()
                    return Token(Tag.EQ, '==', self.line)
                return Token(Tag.ASSIGN, '=', self.line)
            case '+':
                next_char()
                return Token(Tag.SUM, '+', self.line)
            case '-':
                next_char()
                return Token(Tag.SUB, '-', self.line)
            case '*':
                next_char()
                return Token(Tag.MUL, '*', self.line)
            case '|':
                next_char()
                return Token(Tag.OR, '|', self.line)
            case '<':
                next_char()                
                return Token(Tag.LT, '<', self.line)
            case '>':
                next_char()
                return Token(Tag.GT, '>', self.line)
            case ';':
                next_char()
                return Token(Tag.SEMI, ';', self.line)
            case '.':
                next_char()
                return Token(Tag.DOT, '.', self.line)
            case '(':
                next_char()
                return Token(Tag.LPAREN, '(', self.line)
            case ')':
                next_char()
                return Token(Tag.RPAREN, ')', self.line)
            case Lexer.EOF_CHAR:
                return Token(Tag.EOF, Lexer.EOF_CHAR, self.line)

        unk = self.peek
        next_char()
        return Token(Tag.UNK, unk, self.line)
```

