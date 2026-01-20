# 4 - Análise sintática com árvore

![Descrição da Imagem](assets/nodes_hierarchy.png)


```tree
ProgramNode
\--> BlockNode
     \--> DeclNode
          \--> raio
     \--> AssignNode
          \--> raio
          \--> 4
     \--> IfNode
          \--> |
               \--> >
                    \--> raio
                    \--> 1
               \--> ==
                    \--> raio
                    \--> 1
          \--> BlockNode
               \--> DeclNode
                    \--> area
               \--> AssignNode
                    \--> area
                    \--> *
                         \--> *
                              \--> 3.1415
                              \--> raio
                         \--> raio
               \--> WriteNode
                    \--> area
```