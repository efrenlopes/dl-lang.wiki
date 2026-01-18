# Criação do Projeto

## Pré-requisitos
Para desenvolver esse projeto vamos precisar apenas do:
* Python
* VsCode com a extensão Python da Microsoft


## Estrutura do projeto
Vamos usar a convenção _src layout_ para organizar nosso projeto. Teremos a pasta `src` para conter o código do compilador, a pasta `tests` para o caso de precisarmos fazer algum teste unitário, e a pasta 'tests/inputs' para guardarmos os códigos fontes que servirão de entrada para o compilador durante os testes. Portanto, crie uma pasta para o projeto chamada `dl-lang`, abra-a no VsCode e crie nela a seguinte estrutura:

```
dl-lang
├── README.md
├── src/
│   └── dl/
│       └── __main__.py
└── tests/
    └── inputs/
```

O arquivo `__main__.py` é o ponto de entrada do módulo, para vermos se está tudo funcionando, coloque o seguinte código nele:

```python
if __name__ == "__main__":
    print('Hello compiler!')
```


## Executar
Para executar o projeto, abra o terminal do VsCode e a partir da pasta `dl-lang`, faça:

```bash
python -m src.dl
```

Se você vir no terminal a saída **Hello compiler!** então está tudo certo.