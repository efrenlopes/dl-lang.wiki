criar o projeto
uv init --lib dl-compiler

rodar o projeto
uv run python -m dlc tests/inputs/prog.dl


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