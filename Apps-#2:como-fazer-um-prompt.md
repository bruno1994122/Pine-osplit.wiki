Olá! Bem-vindos de novo! Eu vou te ensinar como fazer um prompt para criar apps para o Pine os.

# Começando:
Vamos fazer uma função no python e depois colocar o prompt dentro.
```python
from Colorama import Fore,Style
import os
Def home():
   here = os.getcwd
   cmd = input(Fore.GREEN + here + Fore.MAGENTA + "$ ")
   cod = cmd.split()
   If cod[0] == "echo" and len(cod) > 2:
     print(f"{cod[1]}")
     home()
   elif cod[0] == "exit":
     os.system("python main.py")
   else:
     print("comando inválido")
     home()
home()
```
Esse é um exemplo de um app com comandos.
Você pode copiar os outros scripts clássicos do main.py como `cd`,`ls`,`clear` e `pog`.
Tchau!