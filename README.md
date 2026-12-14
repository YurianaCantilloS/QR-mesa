# QR Mesa

Buscador móvil de mesas para eventos. El invitado escribe su nombre, selecciona una coincidencia y ve el número de mesa asignado.

## Vista previa

![Pantalla que asigna la mesa 7 a una invitada ficticia](vista-real.png)

Captura de la interfaz en ejecución con datos de demostración.

## Arquitectura y datos

```mermaid
flowchart LR
  Invitado --> Buscador[Interfaz web]
  Buscador --> DB[(Supabase: invitados)]
  DB --> Buscador
  Buscador --> Vista[Resultado de mesa]
```

La interfaz consulta la tabla configurada, `invitados` por defecto, y muestra la asignación de mesa. Usa HTML, CSS, JavaScript y Supabase.

## Cómo probarlo

Sirve [index.html](index.html) como archivo estático. Para hacer pruebas integradas, configura una instancia de Supabase con registros ficticios y ajusta el objeto de configuración de la página. Revisa la política de lectura de la tabla antes de utilizar una lista real.

```mermaid
sequenceDiagram
  actor U as Invitado
  participant P as Página
  participant S as Supabase
  U->>P: Escribir nombre
  P->>S: Consultar coincidencias
  S-->>P: Devolver coincidencias
  U->>P: Elegir una coincidencia
  P-->>U: Mostrar la mesa asignada
```
