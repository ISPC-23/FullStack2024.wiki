# Script para inicializar Base de Datos

## Importante

Nos conectamos a un servicio en la nube de clevercloud para alojar nuestra DB, el schema se llama `birbwlmtgx9foskz7htp`. En el caso de querer levantarlo en local se adjunta el script para inicializar con productos de prueba

## Tipos

```sql
INSERT INTO tipo_color VALUES 
(1,'Rojo'),
(2,'Negro'),
(3,'Azul'),
(4,'Blanco');
```

```sql
INSERT INTO tipo_estado_entrega VALUES 
('1', 'Pendiente'), 
('2', 'Entregado');
```

```sql
INSERT INTO tipo_estilo VALUES 
(1,'Mountain Bike'),
(2,'BMX'),
(3,'Playera');
```

```sql
INSERT INTO tipo_marca VALUES 
(1,'Venzo'),
(2,'Oxea'),
(3,'Specialized');
```

```sql
INSERT INTO tipo_material VALUES 
(1,'Hierro'),
(2,'Aluminio'),
(3,'Carbono');
```

```sql
INSERT INTO tipo_modo_pago VALUES 
(1,'Efectivo'),
(2,'Tarjeta de crédito'),
(3,'Tarjeta de débito'),
(4,'Transferencia');
```

```sql
INSERT INTO tipo_rodado VALUES 
(1,'20"'),
(2,'26"'),
(3,'27.5"'),
(4,'29"');
```

```sql
INSERT INTO producto VALUES 
(1,'Frida',349999,24,'https://github.com/ISPC-23/FullStack2024/blob/main/frontend/src/assets/venzo-frida-1.jpg?raw=true',
'Frida viene a revolucionar el mercado del entry level, con su cómodo cuadro podrás...'
,3,1,1,2,3),
(2,'Wave',300000,100,'https://d22fxaf9t8d39k.cloudfront.net/98a3a2a32923fe069d4c17ae601468f6913db2496222120a83e198513a94bb4f128925.png',
'Cuadro: Oxea Aluminio \r\n\r\n• Horquilla: Con Suspensión  \r\n\r\n• Freno: Disco Mecánico \r\n\r\n• Manija de cambio: Integrales 
Shimano Tourney 21 Vel. \r\n\r\n• Descarrilador: Shimano Tourney. \r\n\r\n• Cambio: Shimano 3 x 7\r\n\r\n• Llantas: Doble Pared',
2,1,2,1,3);
```