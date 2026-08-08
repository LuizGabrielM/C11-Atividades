import math

print("==================================================")
print("             QUESTÃO 1: Manipulação de Strings    ")
print("==================================================")
nome = input("Digite seu nome completo: ").strip()

print(f"Maiúsculas: {nome.upper()}")
print(f"Minúsculas: {nome.lower()}")

total_letras = len(nome.replace(" ", ""))
print(f"Total de letras (sem espaços): {total_letras}")

partes_nome = nome.split()
partes_nome[-1] = "do Inatel"
nome_inatel = " ".join(partes_nome)
print(f"Nome modificado: {nome_inatel}\n")


print("==================================================")
print("             QUESTÃO 2: Tabuada com Intervalo     ")
print("==================================================")
num = int(input("Digite o número para ver a tabuada: "))
inicio = int(input("Digite o início do intervalo: "))
fim = int(input("Digite o fim do intervalo: "))

print(f"\n--- Tabuada do {num} (de {inicio} até {fim}) ---")
for i in range(inicio, fim + 1):
    print(f"{num} x {i} = {num * i}")
print()


print("==================================================")
print("             QUESTÃO 3: Validação de Sexo         ")
print("==================================================")
while True:
    sexo = input("Digite o sexo [M/F]: ").strip().upper()
    if sexo == 'M':
        print("Sexo validado: Homem\n")
        break
    elif sexo == 'F':
        print("Sexo validado: Mulher\n")
        break
    else:
        print("Entrada inválida! Digite apenas 'M' ou 'F'. Tente novamente.")


print("==================================================")
print("             QUESTÃO 4: Cálculo de Passagem      ")
print("==================================================")
distancia = float(input("Digite a distância da viagem em Km: "))

if distancia <= 200:
    preco = distancia * 0.50
else:
    preco = distancia * 0.45

print(f"O preço da passagem para {distancia:.1f} Km é: R$ {preco:.2f}\n")


print("==================================================")
print("             QUESTÃO 5: Decomposição Numérica    ")
print("==================================================")
num_4dig = int(input("Digite um número entre 1000 e 9999: "))

unidade = num_4dig % 10
dezena = (num_4dig // 10) % 10
centena = (num_4dig // 100) % 10
milhar = (num_4dig // 1000) % 10

print(f"Unidade: {unidade}")
print(f"Dezena:  {dezena}")
print(f"Centena: {centena}")
print(f"Milhar:  {milhar}\n")


print("==================================================")
print("             QUESTÃO 6: Operações Matemáticas    ")
print("==================================================")
num_dec = float(input("Digite um número decimal: "))

print(f"Raiz quadrada: {math.sqrt(num_dec):.4f}")
print(f"Função Teto (ceil): {math.ceil(num_dec)}")
print(f"Função Chão (floor): {math.floor(num_dec)}")
print(f"Parte inteira (trunc): {math.trunc(num_dec)}\n")


print("==================================================")
print("             QUESTÃO 7: Análise de Palavra       ")
print("==================================================")
palavra = input("Digite uma palavra: ").strip()

vogais = "aeiouAEIOUáàãâéêíóôõú"
total_vogais = 0
tem_letra_a = False

print("\n--- Letras em Maiúsculo ---")
for letra in palavra:
    print(letra.upper())
    if letra in vogais:
        total_vogais += 1
    if letra.lower() in ('a', 'á', 'à', 'ã', 'â'):
        tem_letra_a = True

print("---------------------------")
print(f"Total de vogais na palavra: {total_vogais}")
print(f"A letra 'a' está presente? {'Sim' if tem_letra_a else 'Não'}\n")


print("==================================================")
print("             QUESTÃO 8: Operadores Aritméticos    ")
print("==================================================")
n1 = float(input("Digite o primeiro número: "))
n2 = float(input("Digite o segundo número: "))

soma = n1 + n2
subtracao = n1 - n2
multiplicacao = n1 * n2
divisao = n1 / n2 if n2 != 0 else "Divisão por zero indefinida"
resto = n1 % n2 if n2 != 0 else "N/A"
potencia = n1 ** n2

print("\n--- Resultados das Operações ---")
print(f"Adição: {soma}")
print(f"Subtração: {subtracao}")
print(f"Multiplicação: {multiplicacao}")
print(f"Divisão: {divisao}")
print(f"Resto da divisão: {resto}")
print(f"Potência ({n1}^{n2}): {potencia}")

soma_int = int(soma)
par_ou_impar = "Par" if soma_int % 2 == 0 else "Ímpar"
print(f"O resultado da adição ({soma}) é {par_ou_impar} (parte inteira {soma_int}).")
