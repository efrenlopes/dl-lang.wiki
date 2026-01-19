# Análise Léxica

## Entrada e saída da análise léxica
A **Análise Léxica** é a primeira etapa do processo de compilação que consiste em percorrer todo o código-fonte para gerar uma sequência de _tokens_ que representam as menores unidades significativas da linguagem. Um componente chamado **_lexer_** é o responsável por fazer a análise léxica e ele tem como entrada o código-fonte e como saída a sequência de _tokens_.

Um _token_ é uma estrutura formada por um tipo e um valor, geralmente sendo representados na forma $<tag,~lexema>$. A _tag_ é um símbolo abstrato que define um tipo para o _lexema_, que por sua vez é uma sequência de texto do código-fonte com um padrão específico. O _token_ também pode guardar a linha no qual o lexema foi encontrado dentro do código-fonte.

A **Análise Léxica** é a primeira etapa do processo de compilação e é realizada por um componente chamado **lexer**.  
Seu papel é percorrer o código-fonte e transformá-lo em uma sequência de **tokens**, que são as menores unidades significativas da linguagem.
