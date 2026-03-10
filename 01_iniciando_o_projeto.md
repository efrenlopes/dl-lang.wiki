# 1 - Iniciando o projeto

## 1.1 - Pré-requisitos
Para desenvolver esse projeto vamos precisar apenas do:
* Ubuntu 24.04
* Python 3.10
* VSCode + extensão Python da Microsoft

Com alguns pequenos ajustes este projeto também pode ser desenvolvido no Windows sem problemas.

## 1.2 - Criando e estruturando do projeto
Vamos usar a convenção _src layout_ para organizar nosso projeto. Teremos a pasta `src` para conter o código do compilador e a pasta `inputs` para guardar os códigos-fonte que servirão de entrada para o compilador durante os testes. Portanto, crie uma pasta para o projeto chamada `dl-compiler`, abra-a no VSCode e crie nela a seguinte estrutura:

```
dl-compiler
├── src/
│   └── dlc/
│       └── __main__.py
└── inputs/
```

O arquivo `__main__.py` é o ponto de entrada do módulo, para vermos se está tudo funcionando, coloque o seguinte código nele:

```python
if __name__ == '__main__':
    print('Hello compiler!')
```


## 1.3 - Executar
Para executar o projeto, abra o terminal do VSCode e a partir da pasta `dl-compiler` e execute o comando abaixo.
```bash
PYTHONPATH=src python -m dlc
```

Se você vir no terminal a saída **Hello compiler!** então está tudo certo.


## 1.4 - Código-fonte de entrada

No contexto de compiladores, o código-fonte (ou _source-code_) se refere ao código dado como entrada para o compilador processar. Nesse caso, vamos precisar passar um arquivo contendo esse código como argumento para o compilador no momento da sua execução.

Portanto, primeiramente vamos criar o arquivo `inputs/prog.dl`. Nesse arquivo vamos colocar o código em linguagem DL abaixo que contém quase todas as estruturas que iremos implementar.

```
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

Vamos modificar o arquivo `__main__.py` para receber o caminho de um arquivo como argumento do sistema.


```python
import sys

if __name__ == '__main__':
    #Entrada
    if len(sys.argv) != 2:
        print('Argumentos inválidos! Esperado um caminho de arquivo para um programa na linguagem DL.')
        exit()
    file_input = sys.argv[1]
    print(file_input)
```

Se executarmos o projeto sem passar o argumento, obtemos uma mensagem de erro, como no caso abaixo.


```bash
$ PYTHONPATH=src python -m dlc
Argumentos inválidos! Esperado um caminho de arquivo para um programa na linguagem DL.
```

Mas se executarmos o projeto passando corretamente o argumento, o texto desse argumento é impresso no terminal, como no caso abaixo.

```bash
$ PYTHONPATH=src python -m dlc inputs/prog.dl
tests/inputs/prog.dl
``` 

## 1.5 - Execução pela IDE

Para executarmos o projeto mais rapidamente usando os botões ou atalhos do VSCode, a partir do menu lateral esquerdo do VSCode, acessamos a opção **Run and Debug -> create a launch.json file -> Python Debugger -> Python File** e deixe-o com o seguinte conteúdo:

```json
{
    "version": "0.2.0",
    "configurations": [

        {
            "name": "Python Debugger: dlc (module)",
            "type": "debugpy",
            "request": "launch",
            "module": "dlc",
            "env": {
                "PYTHONPATH": "src"
            },            
            "args": [
                "inputs/prog.dl"
            ],
            "console": "integratedTerminal"
        }
    ]
}
```

Com isso é possível executar o compilador com o atalho Ctrl+F5.

[Análise Léxica](02_analise_lexica)