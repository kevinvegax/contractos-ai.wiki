Al configurar las variables de entorno, únicamente necesitas ejecutar:

```bash
vercel pull
```

Este comando descargará las variables que hayas configurado en Vercel para el entorno de **Development**.

También pueden existir variables asignadas a los entornos de **Preview** o **Production**. Vercel utilizará automáticamente las variables correspondientes según el ambiente en el que se ejecute la aplicación.

En caso de que hayas eliminado o modificado una variable de **Production** y el cambio no se refleje correctamente, solo necesitas realizar un **redeploy** para actualizar el entorno.

# At the moment to use docker you have to specify the env file in vercel or you can also create a symlink

`docker compose --env-file .vercel/.env.development.local up`

`docker compose --env-file .vercel/.env.development.local down -v`