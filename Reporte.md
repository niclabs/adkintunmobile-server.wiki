Módulo de procesamiento automático de datos. Es responsable de agrupar y clasificar la información una vez al día, guardando en la base de datos el reporte total y un reporte diario

# Módulos

### Reporte

El módulo de reporte consiste en:
- app/report
- app/views

#### app/report

Acá se encuentran los métodos que extraen los datos almacenados en la base de datos, los procesa y los guarda en el reporte total y diario.

#### app/views

Aquí se encuentra la visualización de los reportes generados por el procesamiento automático. Consiste en consultas a la base de datos, y posterior carga de templates con los datos obtenidos.

### Scheduler

Módulo encargado de ejecutar periódicamente los métodos ofrecidos por app/report. El inicio del scheduler se encuentra en app/init, de manera que al levantar el servidor se ejecute el servicio automáticamente.

### Test

Los test para los reportes se encuentran en el archivo tests/report/save_daily_report