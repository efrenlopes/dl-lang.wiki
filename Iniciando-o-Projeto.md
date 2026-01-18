# Criação do Projeto

## Pré-requisitos
Para desenvolver esse projeto vamos precisar apenas do:
* Python
* VsCode com a extesão Python da Microsoft

## Estruturando o projeto
Crie uma pasta para o projeto chamada `dl-lang`, abra-a no VsCode e crie nela a seguinte estrutura:

```
dl-lang\
├── src\
│   └── dl\
│       └── __main__.py
└── tests\
```

O arquivo `__main__.py` é o ponto de entrada do módulo, para vermos se está tudo funcionando, coloque o seguinte código nele:

```python
if __name__ == "__main__":
    print('Hello compiler!')
```

Para executar o projeto, abra o terminal do VsCode e a partir da pasta `dl-lang`, faça:

```bash
PYTHONPATH=src python -m dl
```

Se você vir no terminal a saída `Hello compiler!` então está tudo certo.