-- reemplace "birbwlmtgx9foskz7htp" por el nombre del esquema local
use birbwlmtgx9foskz7htp;

INSERT INTO usuario VALUES (1,'pbkdf2_sha256$600000$qtrJIEFkhf8wqZtJ0miTrA$zSkpQKOOi3XgQIpS8WpdVu44mxDPIJ9Ks14KKygfqg4=','2024-05-21 23:51:40.246508',1,'admin','Administrador','Administrador',1,1,'2024-05-18 17:32:25.000000','admin@admin.com',111111,NULL),(2,'pbkdf2_sha256$600000$1qvvh2xYi369QPJwXVQE1t$hFRpXA9ApX1UjWI+r0/ltx7WmvGOp2NTqrMELI3MCvE=','2024-05-20 03:53:39.264654',0,'fkrenn','Federico','Krenn',0,1,'2024-05-20 02:08:24.000000','fedekrenn@gmail.com',NULL,NULL);

INSERT INTO tipo_color VALUES (1,'Rojo'),(2,'Negro'),(3,'Azul'),(4,'Blanco');

INSERT INTO tipo_estado_entrega VALUES ('1', 'Pendiente') , ('2', 'Entregado');

INSERT INTO tipo_estilo VALUES (1,'Mountain Bike'),(2,'BMX'),(3,'Playera');

INSERT INTO tipo_marca VALUES (1,'Venzo'),(2,'Oxea'),(3,'Specialized');

INSERT INTO tipo_material VALUES (1,'Hierro'),(2,'Aluminio'),(3,'Carbono');

INSERT INTO tipo_modo_pago VALUES (1,'Efectivo'),(2,'Tarjeta de crédito'),(3,'Tarjeta de débito'),(4,'Transferencia');

INSERT INTO tipo_rodado VALUES (1,'20\"'),(2,'26\"'),(3,'27.5\"'),(4,'29\"');

INSERT INTO producto VALUES (1,'Frida',349999,24,'https://github.com/ISPC-23/FullStack2024/blob/main/frontend/src/assets/venzo-frida-1.jpg?raw=true','Frida viene a revolucionar el mercado del entry level, con su cómodo cuadro podrás...',3,1,1,2,3),(2,'Wave',300000,100,'https://d22fxaf9t8d39k.cloudfront.net/98a3a2a32923fe069d4c17ae601468f6913db2496222120a83e198513a94bb4f128925.png','• Cuadro: Oxea Aluminio \r\n\r\n• Horquilla: Con Suspensión  \r\n\r\n• Freno: Disco Mecánico \r\n\r\n• Manija de cambio: Integrales Shimano Tourney 21 Vel. \r\n\r\n• Descarrilador: Shimano Tourney. \r\n\r\n• Cambio: Shimano 3 x 7\r\n\r\n• Llantas: Doble Pared',2,1,2,1,3);

INSERT INTO carrito VALUES (1,'2024-05-19',2);

INSERT INTO detalle_carrito VALUES (2,2,1,1);

INSERT INTO compra VALUES ('1', '2214', '2024-05-19', '2', '1');

INSERT INTO detalle_compra VALUES ('1', '2', '1', '1', '25000');





