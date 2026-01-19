# Iniciando o projeto

## Pré-requisitos
Para desenvolver esse projeto vamos precisar apenas do:
* Python 3.10+
* VsCode com a extensão Python da Microsoft


## Criando e estruturando do projeto
Vamos usar a convenção _src layout_ para organizar nosso projeto. Teremos a pasta `src` para conter o código do compilador, a pasta `tests` para o caso de precisarmos fazer algum teste unitário, e a pasta 'tests/inputs' para guardar os códigos fontes que servirão de entrada para o compilador durante os testes. Portanto, crie uma pasta para o projeto chamada `dl-lang`, abra-a no VsCode e crie nela a seguinte estrutura:

```
dl-lang
├── src/
│   └── dl/
│       └── __main__.py
└── tests/
    └── inputs/
```

O arquivo `__main__.py` é o ponto de entrada do módulo, para vermos se está tudo funcionando, coloque o seguinte código nele:

```python
if __name__ == '__main__':
    print('Hello compiler!')
```


## Executar
Para executar o projeto, abra o terminal do VsCode e a partir da pasta `dl-lang` e rode o comando abaixo caso esteja usando Ubuntu
```bash
PYTHONPATH=src python -m dl
```

se estiver usando o Windows rode o comando
```powershell
$env:PYTHONPATH="src"; python -m dl
```

Se você vir no terminal a saída **Hello compiler!** então está tudo certo.


## Código fonte de entrada

No contexto de compiladores, o código fonte (ou _source code_) se refere ao código dado como entrada para o compilador processar. Nesse caso, vamos precisar passar um arquivo contendo esse código como argumento para o compilador no momento da sua execução.

Portanto, primeiramente vamos criar o arquivo `tests/inputs/test_prog.dl`. Nesse arquivo vamos colocar o código em linguagem DL abaixo que contém quase todas as estruturas que iremos implementar.

```
programa area_circulo inicio
    inteiro raio;
    booleano positivo;
    area = 5;
    positivo = (raio > 1 | raio == 1);
    se (positivo == verdade) inicio
        real area;
        area = 3.1415 * raio * raio;
        escreva(area);
    fim;
fim.
```

Vamos modificar o arquivo `__main__.py` para receber o caminho de um arquivo como argumento do sistema.


<table width="100%">
<tr>
<th width="50%"> Código </th>
<th width="50%"> Diff </th>
</tr>
<tr>
<td>

```python
import sys

if __name__ == '__main__':
    #Entrada
    if len(sys.argv) != 2:
        print('Argumentos inválidos! Esperado um caminho ' +
              'de arquivo para um programa na linguagem DL.')
        exit()
    file_input = sys.argv[1]
    print(file_input)
```

</td>

<td>

```diff
+import sys
+
 if __name__ == '__main__':
-    print('Hello compiler!')
+    #Entrada
+    if len(sys.argv) != 2:
+       print('Argumentos inválidos! Esperado um caminho ' +
+             'de arquivo para um programa na linguagem DL.')
+        exit()
+    file_input = sys.argv[1]
+    print(file_input)
```

</td>

</tr>
</table>

Agora ao executarmos o código sem argumentos, obtemos uma mensagem de erro, mas se recebermos o argumento, o texto do argumento é impresso no terminal.

```bash
$ PYTHONPATH=src python -m dl
Argumentos inválidos! Esperado um caminho de arquivo para um programa na linguagem DL.

$ PYTHONPATH=src python -m dl tests/inputs/prog.dl
tests/inputs/prog.dl
``` 

## Execução pela IDE

Se quisermos executar o projeto mais rapidamente usando os botões ou atalhos do VsCode, a partir do menu lateral esquerdo do VsCode, acessamos a opção **Run and Debug -> create a launch.json file -> Python Debugger -> Python File** e deixe-o com o seguinte conteúdo:

```json
{
    "version": "0.2.0",
    "configurations": [

        {
            "name": "Python Debugger: dl (module)",
            "type": "debugpy",
            "request": "launch",
            "module": "src.dl",
            "env": {
                "PYTHONPATH": "src"
            },            
            "args": [
                "tests/inputs/prog.dl"
            ],
            "console": "integratedTerminal"
        }
    ]
}
```

Agora podemos executar nosso programa a qualquer momento com o atalho Ctrl+F5.

[Análise Léxica](02_analise_lexica)