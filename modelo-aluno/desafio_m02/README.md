# Agenda PY

## Como rodar

    python main.py

## Arquivos

| Arquivo | O que tem |
|---|---|
| `contatos.py` | (escreva aqui) |
| `main.py` | (escreva aqui) |

## O que ele faz

(def adicionar_contato(contatos: list[dict]) -> None:
    nome = input("Nome: ").strip()
    telefone = input("Telefone: ").strip()

    if not nome or not telefone:
        print("Nome e telefone são obrigatórios.\n")
        return

    contatos.append({"nome": nome, "telefone": telefone})
    print(f"Contato '{nome}' adicionado com sucesso!\n")


def listar_contatos(contatos: list[dict]) -> None:
    if not contatos:
        print("Nenhum contato cadastrado.\n")
        return

    print("\n--- Lista de Contatos ---")
    for indice, contato in enumerate(contatos, start=1):
        print(f"{indice}. {contato['nome']} - {contato['telefone']}")
    print()


def main() -> None:
    contatos: list[dict] = []

    while True:
        print("1 - Adicionar contato")
        print("2 - Listar contatos")
        print("3 - Sair")
        opcao = input("Escolha uma opção: ").strip()

        if opcao == "1":
            adicionar_contato(contatos)
        elif opcao == "2":
            listar_contatos(contatos)
        elif opcao == "3":
            print("Saindo...")
            break
        else:
            print("Opção inválida.\n")


if __name__ == "__main__":
    main())

## Limitação conhecida

(escreva aqui)
