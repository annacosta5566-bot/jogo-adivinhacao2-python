[pythonzinho.py](https://github.com/user-attachments/files/28979311/pythonzinho.py)
# jogo-adivinhacao2-python
jogo-adivinhacao-python
from random import randint

numero_secreto = randint(1, 10)
vidas = 3

while vidas > 0:
    palpite = int(input('Escolha um número de 1 a 10: '))

    if palpite == numero_secreto:
        print('Parabéns, você acertou!')
        break

    if palpite > numero_secreto:
        print('Digite um número menor.')
    else:
        print('Digite um número maior.')

    vidas -= 1

    if vidas == 0:
        print(f'Você perdeu! :C O número era {numero_secreto}.')
