# trabajo-final-
Se realiza la presente entrega como trabajo final del curso de Fundamentos de Programación.
# Problema 5 - Registro de horas laborales

# Matriz de trabajadores
# Nombre, lunes, martes, miercoles, jueves, viernes

recursos = [
    ["Carlos", 8, 8, 8, 8, 8],
    ["Maria", 9, 8, 10, 8, 9],
    ["Andres", 7, 8, 7, 8, 8],
    ["Laura", 10, 9, 8, 9, 10]
]

# Funcion para calcular y clasificar la jornada

def calcular_jornada(recurso):

    nombre = recurso[0]
    total_horas = sum(recurso[1:])

    if total_horas > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estándar"

    return nombre, total_horas, clasificacion


# Mostrar los resultados

print("--- REGISTRO DE HORAS LABORALES ---")

for recurso in recursos:

    nombre, total, clasificacion = calcular_jornada(recurso)

    print("\nNombre:", nombre)
    print("Total de horas semanales:", total)
    print("Clasificación:", clasificacion)

print("\nFin del programa.")
