# Sistema-Gerenciamento-Loja

import produtos
import clientes


def menu_produtos():
    while True:
        print("\n--- MENU DE PRODUTOS ---")
        print("1 - Cadastrar")
        print("2 - Listar")
        print("3 - Buscar")
        print("4 - Alterar")
        print("5 - Excluir")
        print("0 - Voltar")

        opcao = input("Escolha: ")

        if opcao == "1":
            produtos.cadastrar_produto()

        elif opcao == "2":
            produtos.listar_produtos()

        elif opcao == "3":
            produtos.buscar_produto()

        elif opcao == "4":
            produtos.alterar_produto()

        elif opcao == "5":
            produtos.excluir_produto()

        elif opcao == "0":
            break

        else:
            print("Opção inválida!")


def menu_clientes():
    while True:
        print("\n--- MENU DE CLIENTES ---")
        print("1 - Cadastrar")
        print("2 - Listar")
        print("3 - Buscar")
        print("4 - Alterar")
        print("5 - Excluir")
        print("0 - Voltar")

        opcao = input("Escolha: ")

        if opcao == "1":
            clientes.cadastrar_cliente()
 
        elif opcao == "2":
            clientes.listar_clientes()

        elif opcao == "3":
            clientes.buscar_cliente()

        elif opcao == "4":
            clientes.alterar_cliente()

        elif opcao == "5":
            clientes.excluir_cliente()

        elif opcao == "0":
            break

        else:
            print("Opção inválida!")


def menu_principal():
    while True:
        print("\n==============================")
        print("     SISTEMA DE GERENCIAMENTO")
        print("             DE LOJA")
        print("==============================")
        print("1 - Gerenciar produtos")
        print("2 - Gerenciar clientes")
        print("0 - Sair")

        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            menu_produtos()

        elif opcao == "2":
            menu_clientes()

        elif opcao == "0":
            print("Sistema encerrado!")
            break

        else:
            print("Opção inválida!")





            from dados import produtos


def cadastrar_produto():
    print("\n--- CADASTRAR PRODUTO ---")

    nome = input("Nome: ").strip()

    if not nome:
        print("O nome é obrigatório!")
        return

    try:
        preco = float(input("Preço: "))
        quantidade = int(input("Quantidade: "))

        if preco <= 0 or quantidade < 0:
            print("Preço deve ser positivo e quantidade não pode ser negativa!")
            return

    except ValueError:
        print("Digite valores numéricos válidos!")
        return

    codigo = max(
        [p["codigo"] for p in produtos],
        default=0
    ) + 1

    produto = {
        "codigo": codigo,
        "nome": nome,
        "preco": preco,
        "quantidade": quantidade
    }

    produtos.append(produto)

    print("Produto cadastrado com sucesso!")


def listar_produtos():
    print("\n--- LISTA DE PRODUTOS ---")

    if not produtos:
        print("Nenhum produto cadastrado!")
        return

    for produto in produtos:
        print(
            f"Código: {produto['codigo']} | "
            f"Nome: {produto['nome']} | "
            f"Preço: R$ {produto['preco']:.2f} | "
            f"Estoque: {produto['quantidade']}"
        )


def buscar_produto():
    codigo = input("Digite o código do produto: ")

    if not codigo.isdigit():
        print("Código inválido!")
        return

    for produto in produtos:
        if produto["codigo"] == int(codigo):
            print(produto)
            return

    print("Produto não encontrado!")


def alterar_produto():
    codigo = input("Código do produto: ")

    if not codigo.isdigit():
        print("Código inválido!")
        return

    for produto in produtos:
        if produto["codigo"] == int(codigo):

            nome = input("Novo nome: ").strip()

            try:
                preco = float(input("Novo preço: "))
                quantidade = int(input("Nova quantidade: "))

                if not nome or preco <= 0 or quantidade < 0:
                    print("Dados inválidos!")
                    return

            except ValueError:
                print("Digite valores válidos!")
                return

            produto["nome"] = nome
            produto["preco"] = preco
            produto["quantidade"] = quantidade

            print("Produto atualizado!")
            return

    print("Produto não encontrado!")


def excluir_produto():
    codigo = input("Código do produto: ")

    if not codigo.isdigit():
        print("Código inválido!")
        return

    for produto in produtos:
        if produto["codigo"] == int(codigo):
            produtos.remove(produto)
            print("Produto excluído!")
            return

    print("Produto não encontrado!")



    from dados import clientes


def cadastrar_cliente():
    print("\n--- CADASTRAR CLIENTE ---")

    nome = input("Nome: ").strip()
    telefone = input("Telefone: ").strip()

    if not nome or not telefone:
        print("Preencha todos os campos!")
        return

    codigo = max(
        [c["codigo"] for c in clientes],
        default=0
    ) + 1

    cliente = {
        "codigo": codigo,
        "nome": nome,
        "telefone": telefone
    }

    clientes.append(cliente)

    print("Cliente cadastrado com sucesso!")


def listar_clientes():
    print("\n--- LISTA DE CLIENTES ---")

    if not clientes:
        print("Nenhum cliente cadastrado!")
        return

    for cliente in clientes:
        print(
            f"Código: {cliente['codigo']} | "
            f"Nome: {cliente['nome']} | "
            f"Telefone: {cliente['telefone']}"
        )


def buscar_cliente():
    codigo = input("Digite o código do cliente: ")

    if not codigo.isdigit():
        print("Código inválido!")
        return

    for cliente in clientes:
        if cliente["codigo"] == int(codigo):
            print(cliente)
            return

    print("Cliente não encontrado!")


def alterar_cliente():
    codigo = input("Código do cliente: ")

    if not codigo.isdigit():
        print("Código inválido!")
        return

    for cliente in clientes:
        if cliente["codigo"] == int(codigo):

            nome = input("Novo nome: ").strip()
            telefone = input("Novo telefone: ").strip()

            if not nome or not telefone:
                print("Preencha todos os campos!")
                return

            cliente["nome"] = nome
            cliente["telefone"] = telefone

            print("Cliente atualizado!")
            return

    print("Cliente não encontrado!")


def excluir_cliente():
    codigo = input("Código do cliente: ")

    if not codigo.isdigit():
        print("Código inválido!")
        return

    for cliente in clientes:
        if cliente["codigo"] == int(codigo):
            clientes.remove(cliente)
            print("Cliente excluído!")
            return

    print("Cliente não encontrado!")

    produtos = []
clientes = []


if __name__ == "__main__":
    menu_principal()
