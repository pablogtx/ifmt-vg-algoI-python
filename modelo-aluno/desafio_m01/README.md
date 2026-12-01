# Calculadora PY

## Como rodar

    python calculadora.py

## O que ela faz

(escreva aqui)

## Limitação conhecida

(def somar(a: float, b: float) -> float:
    return a + b


def subtrair(a: float, b: float) -> float:
    return a - b


def multiplicar(a: float, b: float) -> float:
    return a * b


def dividir(a: float, b: float) -> float:
    if b == 0:
        raise ZeroDivisionError("Não é possível dividir por zero.")
    return a / b


OPERACOES = {
    "+": somar,
    "-": subtrair,
    "*": multiplicar,
    "/": dividir,
}


def executar_calculadora() -> None:
    print("=== Calculadora Python ===")
    while True:
        operador = input("Escolha a operação (+, -, *, /) ou 'sair': ").strip().lower()
        if operador == "sair":
            print("Encerrando...")
            break

        if operador not in OPERACOES:
            print("Operação inválida. Tente novamente.")
            continue

        try:
            num1 = float(input("Digite o primeiro número: ").replace(",", "."))
            num2 = float(input("Digite o segundo número: ").replace(",", "."))
            resultado = OPERACOES[operador](num1, num2)
            print(f"Resultado: {resultado:g}\n")
        except ValueError:
            print("Entrada inválida. Digite apenas números.\n")
        except ZeroDivisionError as erro:
            print(f"Erro: {erro}\n")


if __name__ == "__main__":
    executar_calculadora())

## Um bug que encontrei

(qual foi o erro, como você achou — traceback ou breakpoint — e como corrigiu)
