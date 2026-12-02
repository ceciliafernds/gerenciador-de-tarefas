# gerenciador-de-tarefas
import json
import os
from datetime import datetime

ARQUIVO = "tarefas.json"


def carregar(caminho=ARQUIVO):
    if not os.path.exists(caminho):
        return []
    with open(caminho, "r", encoding="utf-8") as f:
        try:
            return json.load(f)
        except json.JSONDecodeError:
            return []


def salvar(tarefas, caminho=ARQUIVO):
    with open(caminho, "w", encoding="utf-8") as f:
        json.dump(tarefas, f, ensure_ascii=False, indent=2)


def adicionar_tarefa(tarefas, titulo):
    titulo = titulo.strip()
    if titulo == "":
        return False
    tarefas.append({
        "titulo": titulo,
        "concluida": False,
        "criada_em": datetime.now().strftime("%d/%m/%Y %H:%M"),
    })
    return True


def concluir_tarefa(tarefas, indice):
    if indice < 0 or indice >= len(tarefas):
        return False
    tarefas[indice]["concluida"] = True
    return True


def remover_tarefa(tarefas, indice):
    if indice < 0 or indice >= len(tarefas):
        return False
    tarefas.pop(indice)
    return True


def listar(tarefas):
    if len(tarefas) == 0:
        print("Nenhuma tarefa cadastrada.")
        return
    for i, t in enumerate(tarefas):
        marca = "[x]" if t["concluida"] else "[ ]"
        print("{} {} {} (criada em {})".format(i + 1, marca, t["titulo"], t["criada_em"]))


def ler_numero(mensagem):
    try:
        return int(input(mensagem)) - 1
    except ValueError:
        return -1


def menu():
    print("\n=== Gerenciador de Tarefas ===")
    print("1 - Adicionar tarefa")
    print("2 - Listar tarefas")
    print("3 - Concluir tarefa")
    print("4 - Remover tarefa")
    print("0 - Sair")


def main():
    tarefas = carregar()
    while True:
        menu()
        opcao = input("Escolha uma opção: ").strip()

        if opcao == "1":
            titulo = input("Título da tarefa: ")
            if adicionar_tarefa(tarefas, titulo):
                salvar(tarefas)
                print("Tarefa adicionada!")
            else:
                print("O título não pode ser vazio.")
        elif opcao == "2":
            listar(tarefas)
        elif opcao == "3":
            listar(tarefas)
            if concluir_tarefa(tarefas, ler_numero("Número da tarefa: ")):
                salvar(tarefas)
                print("Tarefa concluída!")
            else:
                print("Número inválido.")
        elif opcao == "4":
            listar(tarefas)
            if remover_tarefa(tarefas, ler_numero("Número da tarefa: ")):
                salvar(tarefas)
                print("Tarefa removida!")
            else:
                print("Número inválido.")
        elif opcao == "0":
            print("Até logo!")
            break
        else:
            print("Opção inválida.")


if __name__ == "__main__":
    main()
