# Documentación De Ambiente De Desarrollo
## Stack de tecnologías 
En este apartado están establecidas las tecnologías y herramientas a utilizar para el aplicativo **TEMARIOS-APP**:

### Backend
* `JavaScript`
* `NodeJs 20.9.0 LTS`
* `ExpressJs 4.18.0`
* `PostgreSQL 16.1`
### Frontend
* `React 18.2.0`
* `HTML/CSS`
### Diseño
* `Figma`
## Instalación
> ❗ Procura tener instalado el gestor de paquetes [NPM](https://www.npmjs.com/package/npm) y [NVM](https://github.com/nvm-sh/nvm)

>⚠️ Puede que en alguno de los ejemplos no se están utilizando las versiones requeridas adáptalo a la versión especificado arriba

> 🖊️ Esta documentación está específicamente enfocada en Mac y Ubuntu ya que Windows es posible instalar estas tecnologías vía interfaz grafica aunque les dejaré el link de cada tecnología

## **NVM y NodeJS**
### Linux
***
Para instalar o actualizar nvm, debe ejecutar el script de instalación. Para hacerlo, puede descargar y ejecutar el script manualmente o usar el siguiente comando cURL o Wget:
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```
```sh
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```
### Uso
Para descargar, compilar e instalar la última versión de node, haga esto:
```sh
nvm install node # "node" is an alias for the latest version
```
Para instalar una versión específica de node:
```sh
nvm install 20.9.0 # or 16.3.0, 12.22.1, etc
```
### MAC OS
> ❗ Es necesario que tengas instalado Homebrew para poder instalar NodeJs y NVM en esta documentación 
***
Una vez que haya instalado `Homebrew`, puede usarlo para instalar nvm ejecutando el siguiente comando:
```sh
brew install nvm
```
### Uso
Una vez instalado `nvm`, puede usarlo para instalar la última versión de Node.js ejecutando el siguiente comando:
```sh
nvm install node
```
Para instalar una versión específica de node:
```sh
nvm install 20.9.0
```
Una vez instalada la versión deseada de Node.js, puede usarla ejecutando el siguiente comando:
```sh
nvm use 20.9.0
```
## ExpressJs

Si tienes NPM instalado no importa en que SO estes puedes ejecutar el siguiente comando:
```sh
# Instalación global de Express.js
npm install -g express@4.18.0

```
## ReactJs
Si tienes instalado NPM puedes ejecutar el siguiente comando para instalar react:
```sh
# Instalar React 18.2.0
npm install react@18.2.0 react-dom@18.2.0
```
## PostgreSQL 
### Mac OS
Para instalar el motor de postgreSQL de una versión en especifica ejecuta el siguiente comando:
```sh
# Instalación con Homebrew
brew install postgresql@16.1
```
### Ubuntu
Para instalar el motor de postgreSQL de una versión en especifica ejecuta el siguiente comando:
```sh
# Instalación en Ubuntu
sudo apt-get update
sudo apt-get install postgresql-16
```