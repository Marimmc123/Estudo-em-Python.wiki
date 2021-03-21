print("Programa calculador de idade")
nascimento = int(input("Digite seu ano de nascimento"))

idade = 2021 - nascimento

print(type(idade))

print("Idade igual {}".format(idade))

if idade >=18:
    print("Maior de idade!")
else:
    print("Menor de idade!")
