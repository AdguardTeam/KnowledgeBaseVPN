---
title: Solución de problemas de conexión VPN de AdGuard
sidebar_position: 2
---

Los problemas de conexión de AdGuard VPN generalmente están relacionados con la red (afectan a redes Wi-Fi específicas) o con el dispositivo (ocurren en todas las conexiones). Las siguientes secciones le ayudarán a identificar y resolver estos problemas. Antes de continuar, asegúrate de que estás utilizando la última versión de AdGuard VPN y de que has probado a reiniciar tanto el dispositivo como el router.

## Problemas de conexión en determinadas redes Wi-Fi

Cuando AdGuard VPN no funciona correctamente en una red Wi-Fi concreta:

1. Comprueba la configuración del router y los servicios activos. Algunos de ellos pueden interferir con AdGuard VPN:

   - Otras VPN (funcionando simultáneamente)
   - Cortafuegos (bloqueo del tráfico VPN)
   - Filtros de red (por ejemplo, filtros de Internet integrados en los routers Keenetic; consulte la [guía del fabricante](https://help.keenetic.com/hc/en-us/articles/4415711575698-Content-filtering-and-ad-blocking-options) para obtener más información)

2. Deshabilitar servicios y configuraciones conflictivos

3. Reinicia tu router y vuelve a iniciar AdGuard VPN

Si los problemas persisten, por favor contacte con el equipo de soporte de AdGuard VPN en soporte@adguard-vpn.com.

## Problemas de conexión en un dispositivo

Compruebe la configuración de la hora del sistema: una fecha y hora incorrectas pueden impedir que la aplicación se conecte al servidor.

- Habilitar la sincronización horaria automática
- Establezca manualmente la hora correcta si es necesario

If the problem persists, follow the steps:

1. Temporarily disable other software. The most frequent conflicts are:

   - Antivirus programs (especially Kaspersky, Dr.Web, Bitdefender, Avast, ESET)
   - Proxy tools (for example, Proxifier)
   - Firewalls and third-party DNS services

2. Restart your PC and check if the issue is resolved.

If the problem persists, please contact the AdGuard VPN support team at support@adguard-vpn.com.

## Related articles

- [How to collect and send logs](/adguard-vpn-for-windows/solving-problems/logs/)
- [Advanced settings](/adguard-vpn-for-windows/features/advanced-settings/)
