# 3 - Análise Sintática

## 3.1 - Papel da análise sintática

A análise sintática é considerada como a segunda etapa do processo de compilação, apesar de funcionar em paralelo com a análise léxica. O componente responsável pela análise sintática é chamado de **_parser_** e **ele recebe como entrada uma sequência de _tokens_ dada pelo _lexer_ e retorna uma árvore sintática**.

O _parser_ analisa a sequência de _tokens_ para determinar se a sua estrutura gramatical está de acordo com uma determinada gramática, apontando erros caso eles ocorram.

A gramática da linguagem é fundamental nesta etapa, pois ela serve de guia. Por isso, a gramática da linguagem DL é apresentada abaixo. Crie o arquivo `README.md` na raiz do projeto e coloque a gramática em um bloco `bnf`.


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

De forma mais explícita, o _parser_ tem três tarefas principais: (i) verificar a sintaxe; (ii) apontar e descrever erros; (iii) gerar a árvore sintática. Por outro lado, por uma questão didática, primeiramente vamos implementar o _parser_ focando apenas nas duas primeiras tarefas. Posteriormente faremos pequenas alterações no _parser_ para construir a árvore sintática.


## 3.2 - Classe `Parser`

Praticamente toda a verificação de sintaxe se dá no módulo `Parser`, que será implementado como um **analisador sintático preditivo**. Para isso, precisamos que a gramática esteja na forma LL(1), sendo que a gramática apresentada acima não está neste forma. Transformaremos as regras dessa gramática para LL(1) sempre que necessário, a medida que formos implementado suas regras no _parser_.

Crie o arquivo `src/dlc/syntax/parser.py` e nele a classe `Parser` com o seguinte código:

```python
from dlc.lex.tag import Tag

class Parser:
    
    def __init__(self, lex):
        self.lexer = lex
        self.lookahead = None
        self.__move()
        self.__parse()

    def __error(self, line: int, msg: str):
        print(f'Erro sintático na linha {line}: {msg}')
        exit()

    def __move(self):
        save = self.lookahead
        self.lookahead = self.lexer.next_token()
        return save
    
    def __match(self, tag: Tag):
        if self.lookahead.tag == tag:
            return self.__move()
        if self.lookahead.lexeme:
            s = self.lookahead.lexeme
        else:
            s = self.lookahead.tag.value
        self.__error(self.lookahead.line, f'"{s}" inesperado')


    def __parse(self):
        self.__program()
```

O método `__init__()` do _parser_ recebe um `lexer` que serve como o provedor dos _tokens_, sendo que o último _token_ obtido sempre ficará armazenado em `lookahead`.

O método `__move()` avança incondicionalmente para o próximo _token_, sendo chamado no construtor para que o `lookahead` já inicie no primeiro _token_. Já o método `__match()` só avança para o próximo _token_ se o _token_ atual é de um tipo específico, lançando um erro caso não combine (chamando o método `__error()`). Esses dois métodos serão amplamente utilizados durante a verificação da sintaxe.

O método `__parser()` é o responsável por iniciar a análise sintática. Esse é chamado no final do construtor, i.e., a análise já começa na construção do `Parser`. Esse chama o método `__program()` (ainda não implementado), que será responsável por imitar as regras de produção do não-terminal `PROGRAM` da gramática.


## 3.3 - Análise sintática de `PROGRAM`

O não-terminal `PROGRAM` representa a estrutura principal do programa, tendo a seguinte forma:

```bnf
<PROGRAM> ::= "programa" ID <STMT> "."
```

Lembremos que na análise sintática preditiva, cada não-terminal da gramática ganha um método equivalente que imita suas regras, escolhendo a regra certa de acordo com o _lookahead_ e imitando o corpo da produção da esquerda para a direita da seguinte forma: (i) se há um não-terminal, chama o seu método equivalente; (ii) se há um terminal, combine-o com o _lookahead_. 

Sendo assim, o método equivalente ao não-terminal `PROGRAM` fica como colocado abaixo. Imitamos sua regra fazendo um _match_ para cada terminal e chamando o método equivalente de cada não-terminal. Um detalhe adicional é que o último _match_ é feito com `EOF` para garantir que todo o arquivo de entrada foi processado.

Para podermos rodar um teste desde já, acrescentamos também o método `__stmt()` vazio, assim poderemos verificar a sintaxe apenas do cabeçalho de um programa DL. Acrescente os métodos abaixo à classe `Parser`.

```python
    def __program(self):
        match = self.__match
        match(Tag.PROGRAM)
        match(Tag.ID)
        self.__stmt()
        match(Tag.DOT)
        match(Tag.EOF)

    def __stmt(self):
        pass
```

Para nosso compilador começar a fazer a análise léxica, precisamos chamar o _parser_ no módulo `__main__.py`, fazendo as seguintes alterações:

```diff
import sys
- from dlc.lex.lexer import Lexer, Tag
+ from dlc.lex.lexer import Lexer
+ from dlc.syntax.parser import Parser
 
if __name__ == '__main__':
 
     #Análise Léxica
     lexer = Lexer(open(file_input, 'r'))
-    token = lexer.next_token()
-    while token.tag != Tag.EOF:
-        print(token)
-        token = lexer.next_token()
+
+    #Análise Sintática
+    parser = Parser(lexer)
+
+    #Fim
+    print('Compilação concluída com sucesso!')
```

Também precisamos alterar o código-fonte no arquivo `prog.dl` para deixá-lo apenas com o cabeçalho, pois é só o que estamos analisando até o momento. Deixe o conteúdo desse arquivo da seguinte forma:

```text
programa area_circulo.
```
Ao executar o projeto, você deve ver a mensagem "Compilação concluída com sucesso!", uma vez que a análise sintática verificou todo o código-fonte e não encontrou erros. Entretanto, se erros forem encontrados nesse cabeçalho, como escrever "pograma" em vez de "programa" ou esquecer o ponto final, uma mensagem de erro é gerada. Faça alguns testes!



## 3.4 - Análise sintática do `DECL`

O comando com a sintaxe mais simples que temos é a declaração de variável, ditada pela regra do não terminal `DECL`. Ela consiste apenas de um tipo seguido de um identificador, como mostra na gramática abaixo.

```bnf
<STMT>	    ::= <BLOCK> | <DECL> | <ASSIGN> | <WRITE> | <IF>
<DECL>      ::= TYPE ID
```

Essa gramática também mostra as regras do não-terminal `STMT`, em que cada regra corresponde a um comando da linguagem DL. Até o momento, o método `__stmt()`, que corresponde a esse não-terminal, está vazio, pois ainda não temos comandos. Como estamos implementando o _parser_ gradativamente, à medida que novos comandos forem analisados, eles serão incluídos nesse método.

Então vamos verificar a sintaxe da declaração de variáveis dada por `DECL` adicionando ao `Parser` o método `__decl()` com o seguinte código:

```python
    def __decl(self):
        self.__move()
        self.__match(Tag.ID)
```

Precisamos adicionar a declaração de variável como um comando, fazendo as seguintes alterações no método `__stmt()`:

```diff
     def __stmt(self):
-        pass
+        match self.lookahead.tag:
+            case Tag.INT | Tag.REAL | Tag.BOOL: 
+                return self.__decl()
+            case _: 
+                self.__error(self.lookahead.line, 'comando inválido!')
```

Agora podemos verificar a sintaxe de um programa DL com uma única declaração de variável. Coloque o seguinte código em `prog.dl`:

```text
programa area_circulo 
  inteiro raio
.
```

Execute o projeto e veja que a compilação será finalizada sem erros. Você pode declarar essa variável com qualquer tipo da linguagem e com qualquer nome, desde que respeite a sintaxe. Faça alguns testes!


## 3.5 - Análise sintática do `BLOCK`

Até o momento nosso compilador consegue reconhecer apenas o cabeçalho do programa com uma única declaração de variável. A ideia agora é superar o limite do comando unitário, possibilitando o uso de múltiplos comandos. Isso é feito a partir de blocos que delimitam uma lista de comandos, como mostrado no fragmento de gramática abaixo:

```bnf
<BLOCK>     ::= "inicio" <STMTS> "fim"
<STMTS>     ::= <STMT> ";" <STMTS> | ε
```

Os não terminais `BLOCK` e `STMT` poderiam ser implementados separadamente, cada um com o seu próprio método. Mas o método para `STMT` teria uma recursão na calda, possibilitando que esse método seja integrado ao método de `BLOCK`. Acrescente o código abaixo à classe `Parser`.

```python
    def __block(self):
        match = self.__match
        match(Tag.BEGIN)
        while self.lookahead.tag != Tag.END:
            self.__stmt()
            match(Tag.SEMI)
        match(Tag.END)
```

Para que o bloco seja reconhecido, ele precisa ser adicionado como um comando, fazendo as seguinte alteração no método `__stmt()`:

```diff
     def __stmt(self):
        match self.lookahead.tag:
+           case Tag.BEGIN: 
+               return self.__block()
            case Tag.INT | Tag.REAL | Tag.BOOL: 
                return self.__decl()
            case _: 
                self.__error(self.lookahead.line, 'comando inválido!')
```


Os blocos possibilitam ter vários comandos separados por ponto e vírgula. Então vamos deixar nosso `prog.dl` da seguinte forma:

```text
programa area_circulo inicio
  inteiro raio;
  booleano positivo;
  real area;
fim.
```

Execute o projeto que você pode declarar múltiplas variáveis, desde que esses comandos estejam em um bloco. Faça alguns testes!


## 3.6 - Análise sintática do `ASSIGN`

Todos os três comandos que nos restam (`ASSIGN`, `IF`, e `WRITE`) envolvem expressões. Os comandos em si tem sintaxe simples, mas indiretamente eles se tornam mais complicadas porque dependem que as expressões sejam verificadas antes.

Sendo assim, vamos fazer o comando `ASSIGN` juntamente com as expressões, que são representados pelo fragmento de gramática abaixo. 

```bnf
<ASSIGN>    ::= ID "=" <EXPR>
<EXPR>      ::= <EXPR> "|" <EQUAL> | <EQUAL>
<EQUAL>     ::= <EQUAL> "==" <REL> | <REL>
<REL>       ::= <REL> "<" <ARITH> | <REL> ">" <ARITH> | <ARITH>
<ARITH>     ::= <ARITH> "+" <TERM> | <ARITH> "-" <TERM> | <TERM>
<TERM>      ::= <TERM> "*" <FACTOR>
<FACTOR>    ::= "(" <EXPR> ")" | ID | LIT_INT | LIT_REAL | LIT_BOOL
```

A regra de sintaxe de `ASSIGN` é simples como mostrado no método `__assign()`, porém ele só poderá ser chamado depois de implementar o método `__expr()` e os posteriores a ele. Por enquanto, acrescente o método `__assign()` à classe `Parser`:

```python
    def __assign(self):
        match = self.__match
        match(Tag.ID)
        match(Tag.ASSIGN)
        self.__expr()
```

Faça também as alterações abaixo no método `__stmt()` para reconhecer `ASSIGN` como um comando.

```diff
     def __stmt(self):
        match self.lookahead.tag:
            case Tag.BEGIN: 
                return self.__block()
            case Tag.INT | Tag.REAL | Tag.BOOL: 
                return self.__decl()
+           case Tag.ID: 
+               return self.__assign()
            case _: 
                self.__error(self.lookahead.line, 'comando inválido!')
```



### 3.6.1 - `EXPR`

Do conjunto de expressões previstas para esta versão da linguagem DL, a operação lógica **_or_** é a que tem menor prioridade, por isso ela fica no nível mais alto da gramática, sendo representada pelo não-terminal `EXPR`. 

Como podemos ver neste fragmento de gramática 
```bnf
<EXPR>  ::= <EXPR> "|" <EQUAL> | <EQUAL>
```
uma de suas regras tem recursão à esquerda, demandando que ela seja ajustada, ficando da seguinte forma
```bnf
<EXPR>  ::= <EQUAL> <EXPR'>
<EXPR'> ::= "|" <EQUAL> <EXPR'> | ε
```

Depois de implementar os métodos para esses não-terminais e reduzir o código, chegamos ao método a seguir que você deve adicionar à classe `Parser`

```python
    def __expr(self):
        self.__equal()
        while self.lookahead.tag == Tag.OR:
            self.__move()
            self.__equal()
```


### 3.6.2 - `EQUAL`

O não-terminal `EQUAL` representa o operador relacional de igualdade, tendo a forma
```bnf
<EQUAL> ::= <EQUAL> "==" <REL> | <REL>
```
ela também tem recursão à esquerda e por isso também é ajustada para ter a forma
```bnf
<EQUAL>   ::= <REL> <EQUAL'>
<EQUAL'>  ::= "==" <REL> <EQUAL'> | ε
```

Depois de implementar os métodos para esses não-terminais e reduzir o código, chegamos ao método a seguir que você deve adicionar à classe `Parser`

```python
    def __equal(self):
        self.__rel()
        while self.lookahead.tag == Tag.EQ:
            self.__move()
            self.__rel()
```


### 3.6.3 - `REL`

O não-terminal `REL` representa os operadores relacionais maior e menor, tendo a forma
```bnf
<REL> ::= <REL> "<" <ARITH> | <REL> ">" <ARITH> | <ARITH>
```

ela tem recursão à esquerda e por isso também é ajustada para ter a forma
```bnf
<REL>   ::= <ARITH> <REL'>
<REL'>  ::= "<" <ARITH> <REL'> | ">" <ARITH> <REL'> | ε
```

Depois de implementar os métodos para esses não-terminais e reduzir o código, chegamos ao método a seguir que você deve adicionar à classe `Parser`

```python
    def __rel(self):
        self.__arith()
        while self.lookahead.tag in (Tag.LT, Tag.GT):
            self.__move()
            self.__arith()
```


### 3.6.4 - `ARITH`

O não-terminal `ARITH` representa os operadores binários de soma e subtração, tendo a forma
```bnf
<ARITH> ::= <ARITH> "+" <TERM> | <ARITH> "-" <TERM> | <TERM>
```

ele tem recursão à esquerda e por isso também é ajustada para ter a forma
```bnf
<ARITH>  ::= <TERM> <ARITH'>
<ARITH'> ::= "+" <TERM> <ARITH'> | "-" <TERM> <ARITH'> | ε
```

Depois de implementar os métodos para esses não-terminais e reduzir o código, chegamos ao método a seguir que você deve adicionar à classe `Parser`

```python
    def __arith(self):
        self.__term()
        while self.lookahead.tag in (Tag.SUM, Tag.SUB):
            self.__move()
            self.__term()
```

### 3.6.5 - `TERM`

O não-terminal `TERM` representa o operador de multiplicação, tendo a forma
```bnf
<TERM> ::= <TERM> "*" <FACTOR>
```

ele tem recursão à esquerda e por isso também é ajustado para ter a forma
```bnf
<TERM>  ::= <FACTOR> <TERM'>
<TERM'> ::= "*" <FACTOR> <TERM'> | ε
```

Depois de implementar os métodos para esses não-terminais e reduzir o código, chegamos ao método a seguir que você deve adicionar à classe `Parser`

```python
    def __term(self):
        self.__factor()
        while self.lookahead.tag == Tag.MUL:
            self.__move()
            self.__factor()
```

### 3.6.6 - `FACTOR`

O não-terminal `FACTOR` é o último nível das expressões e consequentemente aquele com maior prioridade. Ele representa os literais, variáveis e expressões entre parênteses, tendo a seguinte forma
```bnf
<FACTOR> ::= "(" <EXPR> ")" | ID | LIT_INT | LIT_REAL | LIT_BOOL
```

Suas regras não têm recursões à esquerda então seu método pode ser implementado sem qualquer transformação na gramática. Adicione o método `__factor()` à classe `Parser`
```python
    def __factor(self):
        match = self.__match
        match self.lookahead.tag:
            case Tag.LPAREN:
                match(Tag.LPAREN)
                self.__expr()
                match(Tag.RPAREN)
            case Tag.LIT_INT | Tag.LIT_REAL | Tag.LIT_TRUE | Tag.LIT_FALSE:
                self.__move()
            case Tag.ID:
                self.__move()
            case _:
                self.__error(self.lookahead.line, 'Expressão inválida!')    
```

### 3.6.7 - Testando a atribuição

Com as expressões finalizadas, podemos fazer atribuições usando qualquer uma das expressões previstas. Vamos alterar o conteúdo do arquivo `prog.dl` para o seguinte

```texto
programa area_circulo inicio
    inteiro raio;
    booleano positivo;
    real area;
    raio = (4 + 3) * 2;
    positivo = (raio > 1 | raio == 1);
    area = 3.1415 * raio * raio;
fim.
```

Execute o projeto e note que a análise sintática agora verifica múltiplas declarações de variáveis e atribuições com diferentes tipos de expressões. Faça alguns testes variando as expressões e adicionando alguns erros para o _parser_ acusar.


## 3.7 - Análise sintática do `IF`

Com as expressões finalizadas fica muito mais tranquilo verificar os comandos restantes. A sintaxe da seleção condicional dado pelo não-terminal `IF` tem a seguinte forma:

```bnf
<IF> ::= "se" "(" <EXPR> ")" <STMT>
```

Então, de acordo com essa regra, o método `__if()` abaixo verifica a sintaxe do não terminal `IF`. Adicione esse método à classe `Parser`.
```python
    def __if(self):
        match = self.__match
        match(Tag.IF)
        match(Tag.LPAREN)
        self.__expr()
        match(Tag.RPAREN)
        self.__stmt()
```

Temos também que fazer as modificações abaixo no método `__stmt()` para reconhecer `IF` como um comando.

```diff
    def __stmt(self):
        match self.lookahead.tag:
            case Tag.BEGIN: 
                return self.__block()
            case Tag.INT | Tag.REAL | Tag.BOOL: 
                return self.__decl()
            case Tag.ID: 
                return self.__assign()
+           case Tag.IF: 
+               return self.__if()
            case _: 
                self.__error(self.lookahead.line, 'comando inválido!')
```

O _parser_ agora aceita seleções condicionais com ou sem bloco. Para testar esse novo comando, mude o conteúdo do arquivo `prog.dl` para o seguinte:
```text
programa area_circulo inicio
    inteiro raio;
    booleano positivo;
    raio = (4 + 3) * 2;
    positivo = (raio > 1 | raio == 1);
    se (positivo == verdade) inicio
        real area;
        area = 3.1415 * raio * raio;
    fim;
fim.
```

Execute o projeto e faça alguns testes variando a sintaxe e introduzindo alguns erros para o _parser_ acusar.


## 3.8 - Análise sintática do `WRITE`

Chegamos ao último comando desta versão simplificada da linguagem DL. Trata-se de um comando de saída, cuja sintaxe é dada pelo não terminal `WRITE` que tem a seguinte forma:

```bnf
<WRITE> ::= "escreva" "(" <EXPR> ")"
```

De acordo com essa regra, o método `__write()` abaixo verifica a sintaxe. Adicione esse método à classe `Parser`.

```python
    def __write(self):
        match = self.__match
        match(Tag.WRITE)
        match(Tag.LPAREN)
        self.__expr()
        match(Tag.RPAREN)
```

Temos também que fazer as modificações abaixo no método `__stmt()` para reconhecer `WRITE` como um comando.

```diff
    def __stmt(self):
        match self.lookahead.tag:
            case Tag.BEGIN: 
                return self.__block()
            case Tag.INT | Tag.REAL | Tag.BOOL: 
                return self.__decl()
            case Tag.ID: 
                return self.__assign()
            case Tag.IF: 
                return self.__if()
+           case Tag.WRITE: 
+               return self.__write()                
            case _: 
                self.__error(self.lookahead.line, 'comando inválido!')
```


O _parser_ agora aceita comandos de saída. Para testar esse novo comando, mude o conteúdo do arquivo `prog.dl` para o seguinte:
```text
programa area_circulo inicio
    inteiro raio;
    booleano positivo;
    raio = (4 + 3) * 2;
    positivo = (raio > 1 | raio == 1);
    se (positivo == verdade) inicio
        real area;
        area = 3.1415 * raio * raio;
        escreva(area);
    fim;
fim.
```

Execute o projeto e faça alguns testes. O comando escreva aceita qualquer tipo de expressão, não apenas variáveis.

## 3.9 - Considerações finais

Como dito antes, além de verificar a sintaxe e avisar sobre erros, o _parser_ também precisa gerar como saída uma árvore sintática. Neste capítulo focamos apenas na sintaxe, mas no próximo capítulo faremos o _parser_ produzir a árvore sintática.
