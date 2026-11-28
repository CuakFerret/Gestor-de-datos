# Gestor-de-datos
Es una libreta de gastos para la consola que permite registrar gastos, verlos, filtrarlos por categoría y consultar el total general y por categoría, validando las entradas para que el programa no falle.
gastos = [] 


def pedir_monto():
    """Pide un monto hasta que sea un número mayor a 0."""
    while True:
        try:
            monto = float(input("Monto ($): "))
            if monto <= 0:
                print("-> El monto debe ser mayor a 0.")
            else:
                return monto
        except ValueError:
            print("-> Entrada inválida. Escribe un número (ej. 12.50).")


def agregar_gasto():
    """Registra un nuevo gasto en la lista."""
    descripcion = input("Descripción del gasto: ").strip()
    while descripcion == "":
        print("-> La descripción no puede estar vacía.")
        descripcion = input("Descripción del gasto: ").strip()

    monto = pedir_monto()

    categoria = input("Categoría (Comida/Transporte/Ocio/Otros): ").strip()
    if categoria == "":
        categoria = "Otros"
    categoria = categoria.capitalize()

    gasto = {
        "descripcion": descripcion,
        "monto": monto,
        "categoria": categoria,
    }
    gastos.append(gasto)
    print("-> Gasto registrado con éxito.")


def mostrar_gastos():
    """Muestra todos los gastos numerados."""
    if len(gastos) == 0:
        print("-> No hay gastos registrados todavía.")
        return

    print("\n--- LISTA DE GASTOS ---")
    numero = 1
    for gasto in gastos:
        print(f"{numero}. {gasto['descripcion']} | "
              f"${gasto['monto']:.2f} | {gasto['categoria']}")
        numero += 1


def filtrar_por_categoria():
    """Muestra solo los gastos de la categoría indicada."""
    if len(gastos) == 0:
        print("-> No hay gastos registrados todavía.")
        return

    categoria = input("Categoría a filtrar: ").strip().capitalize()
    encontrados = 0

    print(f"\n--- GASTOS DE {categoria.upper()} ---")
    for gasto in gastos:
        if gasto["categoria"] == categoria:
            encontrados += 1
            print(f"{encontrados}. {gasto['descripcion']} | "
                  f"${gasto['monto']:.2f}")

    if encontrados == 0:
        print("-> No hay gastos en esa categoría.")


def calcular_resumen():
    """Calcula el total general y el total por categoría."""
    if len(gastos) == 0:
        print("-> No hay gastos registrados todavía.")
        return

    total = 0
    por_categoria = {}

    for gasto in gastos:
        total += gasto["monto"]
        categoria = gasto["categoria"]
        if categoria in por_categoria:
            por_categoria[categoria] += gasto["monto"]
        else:
            por_categoria[categoria] = gasto["monto"]

    print("\n--- RESUMEN DE GASTOS ---")
    print(f"Total general: ${total:.2f}")
    for categoria in por_categoria:
        print(f"* {categoria}: ${por_categoria[categoria]:.2f}")


def mostrar_menu():
    print("\n=== GESTOR DE GASTOS ===")
    print("1. Registrar gasto")
    print("2. Ver todos los gastos")
    print("3. Filtrar por categoría")
    print("4. Ver resumen total")
    print("5. Salir")


def main():
    while True:
        mostrar_menu()
        try:
            opcion = int(input("Elige una opción: "))
        except ValueError:
            print("-> Entrada inválida. Escribe un número del 1 al 5.")
            continue

        if opcion == 1:
            agregar_gasto()
        elif opcion == 2:
            mostrar_gastos()
        elif opcion == 3:
            filtrar_por_categoria()
        elif opcion == 4:
            calcular_resumen()
        elif opcion == 5:
            print("¡Hasta pronto! Cuida tus finanzas.")
            break
        else:
            print("-> Opción fuera de rango. Elige del 1 al 5.")


main()
