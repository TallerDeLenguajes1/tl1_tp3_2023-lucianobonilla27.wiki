Welcome to the tl1_tp3_2023-lucianobonilla27 wiki!
## Una wiki es como una pagina ligada a nuestro proyecto en GitHub y sirven para agregar documentación de nuestro proyecto.


# Diferencias entre memoria dinámica y memoria estática
la memoria estatica es sacada de la de la zona de memoria llamada 'stack', tiene un acceso mas rapido que la memoria dinamica y tiene este nombre ya que la informacion es almacenada de manera secuencial. En la memoria stack es donde existen las variables locales, funciones, etc. donde es conocido el tamaño al compilar.
la memoria dinamica es sacada de la zona de memoria 'heap', tiene un acceso mas lento y es utilizada cuando no conocemos el tamaño de las variables que utilizamos en el programa, luego de hacer una reserva de memoria dinamica esta tiene que ser liberada.

`p = malloc(tama*sizeof(int)); //asignacion`
`free(p); //liberacion de la memoria`
