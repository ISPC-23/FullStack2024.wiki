-- reemplace "birbwlmtgx9foskz7htp" por el nombre del esquema local
use birbwlmtgx9foskz7htp;

INSERT INTO usuario VALUES (1,'pbkdf2_sha256$600000$qtrJIEFkhf8wqZtJ0miTrA$zSkpQKOOi3XgQIpS8WpdVu44mxDPIJ9Ks14KKygfqg4=','2024-05-21 23:51:40.246508',1,'admin','Administrador','Administrador',1,1,'2024-05-18 17:32:25.000000','admin@admin.com',111111,NULL),(2,'pbkdf2_sha256$600000$1qvvh2xYi369QPJwXVQE1t$hFRpXA9ApX1UjWI+r0/ltx7WmvGOp2NTqrMELI3MCvE=','2024-05-20 03:53:39.264654',0,'fkrenn','Federico','Krenn',0,1,'2024-05-20 02:08:24.000000','fedekrenn@gmail.com',NULL,NULL);

INSERT INTO django_admin_log VALUES (1,'2024-05-18 17:34:19.707991','1','Venzo',1,'[{\"added\": {}}]',7,1),(2,'2024-05-18 17:34:57.522233','2','Oxea',1,'[{\"added\": {}}]',7,1),(3,'2024-05-18 17:35:15.062927','3','Specialized',1,'[{\"added\": {}}]',7,1),(4,'2024-05-18 17:35:41.181568','1','Rojo',1,'[{\"added\": {}}]',8,1),(5,'2024-05-18 17:35:54.896967','2','Negro',1,'[{\"added\": {}}]',8,1),(6,'2024-05-18 17:36:14.793588','3','Azul',1,'[{\"added\": {}}]',8,1),(7,'2024-05-18 17:36:47.773302','4','Blanco',1,'[{\"added\": {}}]',8,1),(8,'2024-05-18 17:37:22.395942','1','Mountain Bike',1,'[{\"added\": {}}]',14,1),(9,'2024-05-18 17:37:35.589682','2','BMX',1,'[{\"added\": {}}]',14,1),(10,'2024-05-18 17:38:02.377518','3','Playera',1,'[{\"added\": {}}]',14,1),(11,'2024-05-18 17:41:33.662222','3','Carbono',2,'[{\"changed\": {\"fields\": [\"Descripcion\"]}}]',10,1),(12,'2024-05-18 17:41:59.795285','2','Aluminio',2,'[{\"changed\": {\"fields\": [\"Descripcion\"]}}]',10,1),(13,'2024-05-18 17:42:27.181849','1','Hierro',2,'[{\"changed\": {\"fields\": [\"Descripcion\"]}}]',10,1),(14,'2024-05-18 17:43:32.611648','5','Mechita',1,'[{\"added\": {}}]',11,1),(15,'2024-05-18 17:45:52.631266','1','admin@admin.com',2,'[{\"changed\": {\"fields\": [\"First name\", \"Last name\"]}}]',6,1),(16,'2024-05-18 17:48:07.027397','1','Frida',1,'[{\"added\": {}}]',12,1),(17,'2024-05-20 02:08:27.063170','2','',1,'[{\"added\": {}}]',6,1),(18,'2024-05-20 02:10:49.557208','2','fedekrenn@gmail.com',2,'[{\"changed\": {\"fields\": [\"Username\", \"First name\", \"Last name\", \"Email\"]}}]',6,1),(19,'2024-05-20 02:11:33.888974','1','fedekrenn@gmail.com - 2024-05-19',1,'[{\"added\": {}}]',18,1),(20,'2024-05-20 02:17:03.767169','2','Producto: Frida - Cantidad: 2',1,'[{\"added\": {}}]',19,1),(21,'2024-05-21 02:14:24.093379','2','Wave',1,'[{\"added\": {}}]',12,1);

INSERT INTO django_content_type VALUES (1,'admin','logentry'),(7,'app_tiendafull','brandtype'),(18,'app_tiendafull','cart'),(19,'app_tiendafull','cartdetail'),(8,'app_tiendafull','colortype'),(6,'app_tiendafull','customuser'),(17,'app_tiendafull','delivery'),(9,'app_tiendafull','deliverystatustype'),(10,'app_tiendafull','materialtype'),(11,'app_tiendafull','paymentmodetype'),(12,'app_tiendafull','product'),(13,'app_tiendafull','purchase'),(16,'app_tiendafull','purchasedetail'),(14,'app_tiendafull','styletype'),(15,'app_tiendafull','wheelsizetype'),(3,'auth','group'),(2,'auth','permission'),(4,'contenttypes','contenttype'),(5,'sessions','session');

INSERT INTO django_migrations VALUES (1,'contenttypes','0001_initial','2024-05-18 17:28:58.314580'),(2,'contenttypes','0002_remove_content_type_name','2024-05-18 17:29:02.329834'),(3,'auth','0001_initial','2024-05-18 17:29:12.232325'),(4,'auth','0002_alter_permission_name_max_length','2024-05-18 17:29:14.267499'),(5,'auth','0003_alter_user_email_max_length','2024-05-18 17:29:15.447205'),(6,'auth','0004_alter_user_username_opts','2024-05-18 17:29:16.323755'),(7,'auth','0005_alter_user_last_login_null','2024-05-18 17:29:17.148012'),(8,'auth','0006_require_contenttypes_0002','2024-05-18 17:29:17.972040'),(9,'auth','0007_alter_validators_add_error_messages','2024-05-18 17:29:18.805784'),(10,'auth','0008_alter_user_username_max_length','2024-05-18 17:29:19.629672'),(11,'auth','0009_alter_user_last_name_max_length','2024-05-18 17:29:20.464188'),(12,'auth','0010_alter_group_name_max_length','2024-05-18 17:29:21.749144'),(13,'auth','0011_update_proxy_permissions','2024-05-18 17:29:23.191171'),(14,'auth','0012_alter_user_first_name_max_length','2024-05-18 17:29:24.016187'),(15,'app_tiendafull','0001_initial','2024-05-18 17:29:47.392698'),(16,'admin','0001_initial','2024-05-18 17:29:50.498298'),(17,'admin','0002_logentry_remove_auto_add','2024-05-18 17:29:51.325740'),(18,'admin','0003_logentry_add_action_flag_choices','2024-05-18 17:29:52.154346'),(19,'sessions','0001_initial','2024-05-18 17:29:54.294269'),(20,'app_tiendafull','0002_cart_alter_purchase_fecha_cartdetail','2024-05-20 01:52:57.153589'),(21,'app_tiendafull','0003_alter_customuser_nro_documento','2024-05-20 02:07:04.746038'),(22,'app_tiendafull','0004_purchasedetail_precio_compra','2024-05-21 23:06:55.787764');

INSERT INTO django_session VALUES ('7wldc9x0uyzhag5hcyka53yku2k38p5o','.eJxVjDsOwjAQBe_iGln-rH-U9DmDZXtXOIBsKU4qxN1JpBTQvpl5bxbTtta4DVrijOzKJLv8bjmVJ7UD4CO1e-elt3WZMz8UftLBp470up3u30FNo-51DpY0KGdQkgenIaMi4yAUk4xVKWQi8MrDjgNoEEohimKlMVoL6dnnC8TlNok:1s9ZGe:7xKSudeJVoigBhhR9EfFbGeMNQM4hg__NS-nVVHP3TE','2024-06-04 23:51:40.866742'),('8pynhpla9c8cnm852qpuytoo1c3uyz7e','.eJxVjDkOwjAURO_iGlnxSkxJzxmsv9g4gGwpTirE3UmkFFDOvDfzFhHWpcS1pzlOLC5Ci9Nvh0DPVHfAD6j3JqnVZZ5Q7oo8aJe3xul1Pdy_gwK9bGtUqLJGJu-YsrMGgjOe_ZC9R6sThURKae8AzyOCTkGBGY0bLG0xa_H5AvwTOFE:1s8u0o:3thH39-TzpWpnPy0VhLzeqeYmyXZUVFdwsba98fGIRM','2024-06-03 03:48:34.590249'),('jt4otz3r9c55a3ihqphxzzbumxxv474v','.eJxVjDsOwjAQBe_iGln-rH-U9DmDZXtXOIBsKU4qxN1JpBTQvpl5bxbTtta4DVrijOzKJLv8bjmVJ7UD4CO1e-elt3WZMz8UftLBp470up3u30FNo-51DpY0KGdQkgenIaMi4yAUk4xVKWQi8MrDjgNoEEohimKlMVoL6dnnC8TlNok:1s9Ewm:J57HeuxQqEscXO95e7CUOcfogVhvr1T91pffnGHQnQI','2024-06-04 02:09:48.053568');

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





