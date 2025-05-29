## objetivo
tratar de realizar las siguientes tareas:
crear o usar `pull-request`, `issues`, `github-actions`, `proyects`, `labels`, `milestones`, `workflows`, `tokens` entre otros

## Tareas
- [X] crear un proyecto
	- [x] agregar colaboradores
	- [x] asignar issues
	- [x] cerrar issues
	- [x] crear vistas (layouts)
	- [x] crear campos adicionales para la tabla del proyecto
- [x] crear issues
	- [x] linea (horizontal, vertical y oblicua)
	- [x] rectangulo
	- [x] cuadrado
	- [x] crear template para los issues
		- [x] para nueva caracteristica
		- [x] para corregir errores
- [x] crear `milestones` para  lineas
- [x] crer un test de la salida de las funciones
- [x] hacer el uso de alguna libreria de marketplace
- [x] crear un PAT
- [x] crear workflows
	- [x] para realizar el test
	- [x] crear un `artifact`
	- [x] crear una `discussion` usando un workflow y PAT
- [x] agregarle una wiki

### Crear proyecto

Ya cree el proyecto le agregue lo campos de `prioridad`y `fecha limite`

![Image](https://github.com/user-attachments/assets/70cea493-85e7-48bf-9d8e-aef68567310f)

ademas de agregar vistas `Listado`, `Estado Tarea` y `Fecha Limite`

#### LAYOUT

##### Table

![Image](https://github.com/user-attachments/assets/56da7594-46a7-4f72-83c4-5761d692583a)

##### Board

![Image](https://github.com/user-attachments/assets/af0072eb-a26f-4ef6-b8b3-f3c22e5b182d)

##### Roadmap

![Image](https://github.com/user-attachments/assets/3b4dd166-be6d-43ae-97e7-db6059116efd)

ya se asigno la tareas en `estado tareas` para completar los `issues`

### Resolviendo `issues`
cerrar el issue por medio de la vista `board` arrastrando la tarea a `done`

![Image](https://github.com/user-attachments/assets/4a8b8311-beee-436e-8335-c16f83d37a1d)

cerrar por medio de un comentario en el `issue`

![Image](https://github.com/user-attachments/assets/3dc2242d-071a-4085-b15c-82231183434d)

ademas se puede cerrar directamente desde el comentario del `pull-request` y el resultado se ve reflejado e el proyecto

![Image](https://github.com/user-attachments/assets/cd864fa1-f7cc-4603-810f-68607bb89dba)

#### creacion de `issue` desde una plantilla

he creado dos plantillas `Bug Report` y `Feature Request`

![Image](https://github.com/user-attachments/assets/07af1702-9d69-42b4-82cc-b4a90f61937d)

### Milestones `graficar lineas`

este se compone de tres tarea sobre lineas (2 abiertos, 1 cerrado)

![Image](https://github.com/user-attachments/assets/cf6c7b4f-b3db-4dbd-b15c-bbbe883edc56)


### Crear Workflows

#### para ejecutar el Test

consiste en ejecutar el archivo `test.py` y se generara un `artifact` con los resultados del **test**

![Image](https://github.com/user-attachments/assets/b3e040d0-6999-4be7-8e4d-77f1adbd5121)

se ejecuto de forma correcta generando el `artifact` **test gen**, los actions de marketplace que use fueron `checkout@v4` y `setup-python@v5` 

#### para crear Discussion

para crear una discusion con el tema  de los ultimos 5 commits, para esto necesite crear un token PAT y crear variables de repositorio

![Image](https://github.com/user-attachments/assets/6ea24d0b-d2e4-4934-9dea-3b349df79eeb)

se ejecuto de forma correcta generando el tema en `Discussion` en la categoria `ultimos-commits`




