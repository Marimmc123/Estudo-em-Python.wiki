idade = int(input("Informe sua idade"))

if idade <16:
    print("Você ainda não pode votar!")
else:
    if idade >=18:
        print("Você é obrigado a votar!")
    #else:
    #    print("Você pode optar por votar!")
if idade >16 and idade <18:
    print("Você pode optar por votar!")