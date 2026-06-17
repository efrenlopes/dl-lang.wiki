criar o projeto
$ uv init --lib dl-compiler

se o projeto foi clonado (nao foi criado do zero), temos que fazer
$ uv sync

no vscode, criar o launch.json e selecionar como interpreter o .venv/bin/python. Assim será possível executar o projeto com F5.

rodar o projeto no terminal
$ uv run python -m dlc tests/inputs/prog.dl


launch.json

{
    "version": "0.2.0",
    "configurations": [

        {
            "name": "Python Debugger: dlc (module)",
            "type": "debugpy",
            "request": "launch",
            "module": "dlc",
            "args": [
                "tests/inputs/prog.dl"
            ],
            "console": "integratedTerminal"
        }
    ]
}