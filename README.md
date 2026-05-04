
# 📊 Zabbix Monitoring Lab – PNETLab

 Implementacion de una plataforma de monitorización  Zabbix en un laboratorio virtualizado, que permite la visibilidad de la infraestructura en tiempo real, la generación de alertas y el análisis del rendimiento, en consonancia con las prácticas de operaciones de TI y del SOC.

---

## 🧠 Objetivo

Desplegar un servidor de monitoreo capaz de visualizar el estado de sistemas, servicios y recursos dentro de una red.



<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/efb3e84d-d08a-41f6-a8ba-f3559d2117d8" />



---

## ⚙️ Componentes

* Zabbix Server (Ubuntu)
* Base de datos (MySQL/MariaDB)
* Servidor web (Apache)
* Frontend Zabbix

---


Configurar base de datos y credenciales en:

```bash
/etc/zabbix/zabbix_server.conf
```

Iniciar servicios:

```bash
systemctl start zabbix-server
systemctl start apache2
```

---

## 🌐 Acceso

Desde navegador:

```
http://IP_DEL_SERVIDOR/zabbix
```

Credenciales por defecto:

* Usuario: Admin
* Contraseña: zabbix

---

## 🧪 Validación

* Acceso al dashboard web
* Servicios activos (`systemctl status`)
* Conectividad en red

---

## 💡 Uso

* Monitoreo de hosts
* Alertas básicas
* Visualización de métricas

---

## 📌 Conclusión

Este lab permite implementar un sistema de monitoreo funcional, base para entornos empresariales y prácticas de ciberseguridad.

---
