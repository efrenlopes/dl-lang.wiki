# Código fonte de entrada

No contexto de compiladores, o código fonte (ou _source code_) se refere ao código dado como entrada para o compilador processar. Nesse caso, vamos precisar passar um arquivo contendo esse código como argumento para o compilador no momento da sua execução.

Portanto, primeiramente vamos criar o arquivo `tests/inputs/test_prog.dl`. Nesse arquivo vamos colocar o código em linguagem DL abaixo que contém quase todas as estruturas que iremos implementar.

```
programa area_circulo inicio
    inteiro raio;
    raio = 5;
    se (raio > 1 | raio == 1) inicio
        real area;
        area = 3.1415 * raio * raio;
        escreva(area);
    fim;
    escreva(area);
fim.
```

Vamos modificar o arquivo `__main__.py` para receber o caminho de um arquivo como argumento do sistema.


<table width="100%">
<tr>
<th width="50%">Json 1</th>
<th width="50%">Markdown</th>
</tr>
<tr>
<td>

```python
import sys

if __name__ == "__main__":
    #Entrada
    if len(sys.argv) != 2:
        print("Argumentos inválidos! Esperado um caminho de arquivo para um programa na linguagem DL.")
        exit()
    file_input = sys.argv[1]
    print(file_input)
```

</td>

<td>

```diff
+import sys
+
 if __name__ == "__main__":
-    print('Hello compiler!')
+    #Entrada
+    if len(sys.argv) != 2:
+        print("Argumentos inválidos! Esperado um caminho de arquivo para um programa na linguagem DL.")
+        exit()
+    file_input = sys.argv[1]
+    print(file_input)
```

</td>

</tr>
</table>