# Mango Newt

Newt es el cliente de túneles WireGuard y el proxy TCP/UDP de Mango.
Conecta los recursos privados de un sitio al servidor Mango para habilitar
el acceso remoto.

Este proyecto deriva de [fosrl/newt](https://github.com/fosrl/newt), de
Fossorial, Inc., y se distribuye bajo la licencia [AGPL-3.0](LICENSE).
Mango se desarrolla de forma independiente y sin afiliación con Fossorial, Inc.

## Compilación

Con Go 1.26 y GNU Make instalados, ejecuta `make`. El binario se genera
en `bin/newt`. Para comprobar las opciones disponibles, ejecuta `./bin/newt --help`.

## Instalación

Ejecuta `sh ./get-newt.sh` para instalar el binario de la última
[versión de Mango Newt](https://github.com/MagnoDaza/mango-newt/releases).
La imagen de contenedor está disponible en `ghcr.io/magnodaza/mango-newt`.
