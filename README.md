# Lista de respostas consideradas como "sim" para o cartão de membro
respostas_sim = ["sim", "s", "yes", "y"]

# Função para validar a idade
def validar_idade(idade_str):
    if not idade_str.isdigit():
        return False
    idade = int(idade_str)
    return 0 <= idade <= 120

while True:
    idade_input = input("Digite sua idade (0 a 120): ")
    if validar_idade(idade_input):
        idade = int(idade_input)
        break
    else:
        print("Idade inválida! Por favor, digite um número entre 0 e 120.")

cartao = input("Você tem cartão de membro? (sim/não): ").strip().lower()

# Verifica se tem cartão de membro
tem_cartao = cartao in respostas_sim

# Define preço base e acessos
if idade <= 12:
    preco = 10.0
    acessos = ["parquinho"]
elif 13 <= idade <= 17:
    preco = 15.0
    acessos = ["área de games"]
elif 18 <= idade <= 59:
    preco = 30.0
    acessos = []
else:  # 60 ou mais
    preco = 15.0
    acessos = ["área sênior"]

# Aplica desconto se tiver cartão
if tem_cartao:
    preco *= 0.9  # 10% de desconto

# Verifica acesso ao lounge VIP para adultos com cartão
if 18 <= idade <= 59 and tem_cartao:
    acessos.append("lounge VIP")

# Formata a lista de acessos para exibir
if acessos:
    acessos_str = ", ".join(acessos)
else:
    acessos_str = "nenhum acesso especial"

print(f"Você tem {idade} anos. Preço: R$ {preco:.2f}. Acessos: {acessos_str}.")
