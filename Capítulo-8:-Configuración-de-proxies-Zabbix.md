No se puede predicar sobre Zabbix sin predicar sobre el uso de proxies Zabbix - una buena adición al principio, pero una obviedad a estas alturas. Cualquiera que espere configurar un entorno Zabbix de tamaño medio/grande necesitará proxies. La razón principal para utilizar proxies es la escalabilidad, ya que los proxies Zabbix descargan la recogida de datos y la carga de preprocesamiento del servidor Zabbix. De esta forma podemos escalar más y con mayor facilidad nuestro entorno Zabbix.

En este capítulo, primero aprenderemos cómo configurar un proxy Zabbix. Luego aprenderemos cómo trabajar con proxies Zabbix pasivos y activos, y también cómo monitorizar hosts con cualquiera de las dos formas del proxy Zabbix. También cubriremos algo de descubrimiento de red Zabbix usando los proxies, y aprenderemos a monitorizar los proxies Zabbix para mantenerlos sanos. Después de estas recetas, no tendrás más excusas para no configurar los proxies, ya que cubriremos la mayoría de las formas posibles de uso de proxies en este capítulo.

Por lo tanto, vamos a ir a través de las siguientes recetas y comprobar cómo trabajar con proxies Zabbix:
* Configuración de un proxy Zabbix
* Trabajar con proxies Zabbix pasivos
* Trabajar con proxies Zabbix activos
* Monitorización de hosts con un proxy Zabbix
* Uso del descubrimiento con proxies Zabbix
* Monitorizando tus proxies Zabbix

## Requisitos técnicos
Vamos a necesitar varios hosts Linux nuevos para este capítulo, ya que los construiremos como proxies Zabbix