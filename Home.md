
# Tarea 2 

## Creamos commits , ramas y utilizamos push y pull


Vamos a crear varios commits en la rama master para empezar a trabajar con la tarea.

Hago una explicación de uno de ellos.

Para ello vamos a utilizar:
```sh
$ git add <nombre_archivo>
$ git commit -m "comentario"
$ git push origin master
```
Con esto lo que vamos a conseguir es hacer un seguimiento de un archivo, hacer un commit con su respectivo comentario "m" y subirlo a la rama master.

![imagen](https://user-images.githubusercontent.com/71660964/95476890-0b04d380-0988-11eb-9c6e-5b265dcecb71.png)

El archivo en GitHub quedaría de esta manera:

![imagen](https://user-images.githubusercontent.com/71660964/95477906-26241300-0989-11eb-8f78-b9c61c39b2d5.png)

Creamos una nueva rama -> la llamamos devel y nos posicionamos en ella para crear un archivo llamado " rama.html"
```sh
$ git branch devel
$ git log --oneline --decorate
$ git checkout devel
```

![imagen](https://user-images.githubusercontent.com/71660964/95478830-55874f80-098a-11eb-9609-ef6f1ebd5ad7.png)

Creamos un archivo en master llamado cod05.html

![imagen](https://user-images.githubusercontent.com/71660964/95479500-245b4f00-098b-11eb-98c5-d8b94863afde.png)

Vemos como va quedando en GitHub

![imagen](https://user-images.githubusercontent.com/71660964/95479844-8320c880-098b-11eb-9b00-0a83fcd74d72.png)


![imagen](https://user-images.githubusercontent.com/71660964/95479959-a186c400-098b-11eb-86a4-5b4149679644.png)

Aquí lo vemos desde la terminal

```sh
$ git log --all --oneline --decorate --graph

```
![imagen](https://user-images.githubusercontent.com/71660964/95480479-3d183480-098c-11eb-82fe-798268257c32.png)

Ahora realizo un commit desde mi GitHub y así actualizo mi repositorio del ordenador.


Realizo primero el cambio -> 

![imagen](https://user-images.githubusercontent.com/71660964/95481094-e828ee00-098c-11eb-9e73-250b0b990453.png)

Y ahora actualizamos nuestro archivo

```sh
$ git pull origin master

```
![imagen](https://user-images.githubusercontent.com/71660964/95481416-4524a400-098d-11eb-8da3-92fc254ae54e.png)

## Crear repositorios desde GitHub

Accedemos a GitHub y creamos un repositorio nuevo llamado "cheatsheet1" y en este caso lo hacemos público.7

![imagen](https://user-images.githubusercontent.com/71660964/95489909-c123e980-0997-11eb-9129-f1811ea83d48.png)

Y ahora haremos un push sobre un repositorio existente

```sh
$ git remote add origin <url>
$ git push -u origin master


```

![imagen](https://user-images.githubusercontent.com/71660964/95490171-28419e00-0998-11eb-921d-66535265080d.png)

Definimos un "remote" a nuestro repositorio local


```sh
$ git remote -v
$ git remote add <url>
$ git remote -v

```
![imagen](https://user-images.githubusercontent.com/71660964/95494172-c5530580-099d-11eb-9a93-f74c97e811a1.png)

Ahora vamos a realizar push de mi repositorio local al repositorio remoto  de GitHub

![imagen](https://user-images.githubusercontent.com/71660964/95494532-5a55fe80-099e-11eb-9d9d-15d2af633629.png)

creamos un nuevo archivo y lo subimos a nuestro proyecto <nuevo.html>

![imagen](https://user-images.githubusercontent.com/71660964/95495427-b66d5280-099f-11eb-8811-41be0f678bce.png)

![imagen](https://user-images.githubusercontent.com/71660964/95495769-2da2e680-09a0-11eb-9c7b-08ee470d81fc.png)
```sh
$ git fetch origin

```
git fetch descargará el contenido remoto sin modificar el estado del repositorio local.
En cambio, git pull descargará el contenido remoto y tratará inmediatamente de cambiar el estado del repositorio local para reflejar ese contenido.

![imagen](https://user-images.githubusercontent.com/71660964/95496344-f7b23200-09a0-11eb-91b7-9c181f5386e1.png)

```sh
$ git diff origin/master


```
Vemos la diferencia en los archivos

![imagen](https://user-images.githubusercontent.com/71660964/95496388-0b5d9880-09a1-11eb-8c5d-48a22c00c8e3.png)


Se pueden ver los servidores remotes que se tienen configurados 

```sh
$ git remote -v
```

![imagen](https://user-images.githubusercontent.com/71660964/95496897-c84ff500-09a1-11eb-9636-c282ace74511.png)

**_**anotación_**

```sh
$ git pull =git fetch + git merge
```