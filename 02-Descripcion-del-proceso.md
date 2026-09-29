# 2. Descripción del proceso

## Proceso actual (manual)

1. Los operarios reciben contenedores con la cosecha.
2. Seleccionan a simple vista las mandarinas con calidad de exportación y las ponen en una primera banda.
3. Otros operarios las recogen y las empacan en cajas de 50.
4. Un operario activa a mano una segunda banda con las cajas vacías a medida que se llenan.
5. Las mandarinas que no son de exportación siguen un proceso similar para el consumo local.

## Proceso automatizado propuesto

```text
LOCAL                    CENTRO                    EXPORTACIÓN
[IR-L] <----------------- 🍊 -----------------> [IR-E]
                         [IR-C]
               <---- banda bidireccional ---->
[CAJA LOCAL]                                  [CAJA EXPORT]
```

1. El operador pone el sistema en marcha con **START**. El piloto **verde** indica que el sistema está activo.
2. Se coloca una mandarina en el **centro** de la banda; el sensor **IR-C** la detecta y el PLC inicia un ciclo.
3. El PLC indica que está **listo para clasificar**. El sistema de **visión por computador** toma la imagen y envía el resultado: **1 = exportación**, **2 = local**, **3 = error**.
4. El PLC valida las condiciones de seguridad y mueve la banda:
   - Exportación → motor hacia la **derecha**.
   - Local → motor hacia la **izquierda**.
5. El sensor del extremo (**IR-E** o **IR-L**) confirma la llegada; el motor se detiene y se suma una mandarina al destino.
6. Cada **50 mandarinas** en un destino se cuenta **una caja**.
7. El ciclo termina y el sistema queda listo para la siguiente fruta.

Si hay emergencia, resultado de visión inválido o un tiempo excedido, el motor se detiene y se enciende el piloto **rojo**.

## Filosofía de control

La visión por computador **no controla el motor**: solo entrega una clasificación. El PLC decide si el movimiento está permitido según el estado del sistema, la parada de emergencia, las alarmas, los sensores y el estado del ciclo.
