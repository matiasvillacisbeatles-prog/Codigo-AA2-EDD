# Codigo-AA2-EDD
Actividad 2 estructura de datos
import csv
from dataclasses import dataclass

# ===============================
# PARTE A - Manipulación de cadenas
# ===============================

texto_crudo = """ juan perez ; jperez@unach.edu.ec ; 2 ; Ciencia de datos
, maria LOPEZ; mlopez@unach.edu.ec;3; ciencia de datos
, ana suarez; asuarez@unach.edu.ec ;1; inteligencia artificial """

def normalizar_linea(linea):
    """
    Normaliza una línea de datos de estudiante:
    - Elimina espacios extra
    - Convierte nombre a Title Case
    - Valida correo simple (debe contener '@')
    - Convierte carrera a mayúsculas
    """
    # Dividir por ';' y eliminar espacios en cada campo
    campos = [campo.strip() for campo in linea.split(';')]
    
    # Aplicar transformaciones específicas
    campos[0] = campos[0].title()  # Nombre en Title Case
    campos[3] = campos[3].upper()  # Carrera en mayúsculas
    
    # Validación simple de email
    if '@' not in campos[1]:
        raise ValueError(f"Email inválido: {campos[1]}")
    
    # Convertir semestre a entero
    campos[2] = int(campos[2])
    
    return campos

def procesar_texto(texto):
    """Procesa todo el texto crudo y devuelve lista de estudiantes normalizados"""
    estudiantes = []
    lineas = texto.strip().split('\n')
    
    for linea in lineas:
        # Limpiar línea y procesar
        linea_limpia = linea.strip(' ,')  # Eliminar comas y espacios al inicio/fin
        if linea_limpia:  # Si la línea no está vacía
            estudiante_normalizado = normalizar_linea(linea_limpia)
            estudiantes.append(estudiante_normalizado)
    
    return estudiantes

# Procesar el texto inicial
estudiantes_normalizados = procesar_texto(texto_crudo)
print("=== PARTE A - Estudiantes normalizados ===")
for est in estudiantes_normalizados:
    print(est)

# ===============================
# PARTE B - Cálculos estadísticos
# ===============================

def calcular_estadisticas(estudiantes):
    """Calcula promedio, mínimo y máximo de semestres"""
    semestres = [est[2] for est in estudiantes]  # Extraer semestres
    
    if not semestres:
        return 0, 0, 0
    
    promedio = sum(semestres) / len(semestres)
    minimo = min(semestres)
    maximo = max(semestres)
    
    return promedio, minimo, maximo

# Calcular y mostrar estadísticas
promedio, min_sem, max_sem = calcular_estadisticas(estudiantes_normalizados)
print(f"\n=== PARTE B - Estadísticas de semestres ===")
print(f"Promedio: {promedio:.2f}")
print(f"Mínimo: {min_sem}")
print(f"Máximo: {max_sem}")

# ===============================
# PARTE C - Registros con @dataclass
# ===============================

@dataclass
class Estudiante:
    """Registro que representa un estudiante con validaciones automáticas"""
    nombre: str
    email: str
    semestre: int
    carrera: str
    
    def __post_init__(self):
        """Se ejecuta después de crear el objeto para normalizar datos"""
        self.nombre = self.nombre.title()
        self.carrera = self.carrera.upper()
    
    def to_row(self):
        """Convierte el estudiante a tupla para exportación"""
        return (self.nombre, self.email, self.semestre, self.carrera)

# Convertir los datos normalizados a objetos Estudiante
estudiantes_objetos = []
for datos in estudiantes_normalizados:
    estudiante = Estudiante(
        nombre=datos[0],
        email=datos[1],
        semestre=datos[2],
        carrera=datos[3]
    )
    estudiantes_objetos.append(estudiante)

print(f"\n=== PARTE C - Objetos Estudiante creados ===")
for est in estudiantes_objetos:
    print(f"Nombre: {est.nombre}, Email: {est.email}, Semestre: {est.semestre}, Carrera: {est.carrera}")

# ===============================
# PARTE D - Operaciones CRUD
# ===============================

class GestorEstudiantes:
    """Maneja todas las operaciones sobre la lista de estudiantes"""
    
    @staticmethod
    def agregar(estudiantes, nuevo_estudiante):
        """Agrega un estudiante si no existe otro con el mismo email"""
        for est in estudiantes:
            if est.email == nuevo_estudiante.email:
                print(f"Error: Ya existe un estudiante con email {nuevo_estudiante.email}")
                return False
        
        estudiantes.append(nuevo_estudiante)
        print(f"Estudiante {nuevo_estudiante.nombre} agregado exitosamente")
        return True
    
    @staticmethod
    def buscar_por_email(estudiantes, email):
        """Busca un estudiante por su email"""
        for est in estudiantes:
            if est.email == email:
                return est
        return None
    
    @staticmethod
    def filtrar_por_carrera(estudiantes, carrera):
        """Filtra estudiantes por carrera"""
        carrera = carrera.upper()
        return [est for est in estudiantes if est.carrera == carrera]
    
    @staticmethod
    def actualizar_semestre(estudiantes, email, nuevo_semestre):
        """Actualiza el semestre de un estudiante"""
        estudiante = GestorEstudiantes.buscar_por_email(estudiantes, email)
        if estudiante:
            estudiante.semestre = nuevo_semestre
            print(f"Semestre actualizado para {estudiante.nombre}")
            return True
        else:
            print(f"No se encontró estudiante con email {email}")
            return False
    
    @staticmethod
    def eliminar_por_email(estudiantes, email):
        """Elimina un estudiante por su email"""
        for i, est in enumerate(estudiantes):
            if est.email == email:
                estudiante_eliminado = estudiantes.pop(i)
                print(f"Estudiante {estudiante_eliminado.nombre} eliminado")
                return True
        print(f"No se encontró estudiante con email {email}")
        return False
    
    @staticmethod
    def ordenar_por_semestre_y_nombre(estudiantes):
        """Ordena la lista por semestre y luego por nombre"""
        estudiantes.sort(key=lambda x: (x.semestre, x.nombre))
        print("Lista ordenada por semestre y nombre")
    
    @staticmethod
    def exportar_csv(estudiantes, ruta):
        """Exporta la lista de estudiantes a un archivo CSV"""
        with open(ruta, 'w', newline='', encoding='utf-8') as archivo:
            writer = csv.writer(archivo, delimiter=';')
            writer.writerow(['Nombre', 'Email', 'Semestre', 'Carrera'])  # Encabezados
            for est in estudiantes:
                writer.writerow(est.to_row())
        print(f"Datos exportados a {ruta}")

# Probar las operaciones CRUD
print(f"\n=== PARTE D - Operaciones CRUD ===")

# 1. Agregar un nuevo estudiante
nuevo_est = Estudiante("carlos gomez", "cgomez@unach.edu.ec", 4, "ciencia de datos")
GestorEstudiantes.agregar(estudiantes_objetos, nuevo_est)

# 2. Buscar por email
encontrado = GestorEstudiantes.buscar_por_email(estudiantes_objetos, "mlopez@unach.edu.ec")
print(f"Búsqueda por email: {encontrado.nombre if encontrado else 'No encontrado'}")

# 3. Filtrar por carrera
ciencia_datos = GestorEstudiantes.filtrar_por_carrera(estudiantes_objetos, "CIENCIA DE DATOS")
print(f"Estudiantes de Ciencia de Datos: {[est.nombre for est in ciencia_datos]}")

# 4. Actualizar semestre
GestorEstudiantes.actualizar_semestre(estudiantes_objetos, "jperez@unach.edu.ec", 3)

# 5. Ordenar
GestorEstudiantes.ordenar_por_semestre_y_nombre(estudiantes_objetos)

# 6. Exportar a CSV
GestorEstudiantes.exportar_csv(estudiantes_objetos, "estudiantes.csv")

# Mostrar estado final
print(f"\n=== Estado final de estudiantes ===")
for est in estudiantes_objetos:
    print(f"{est.nombre} - {est.email} - Semestre {est.semestre} - {est.carrera}")
