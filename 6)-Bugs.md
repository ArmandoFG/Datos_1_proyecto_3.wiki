## Estos son los bugs encontrados:

1. El servidor daba error 500 se soluciono instalando librerías.
2. El servidor producía errores al intentar acceder a diferentes path de diferentes clases, se soluciona utilizando una sola clase para los diferentes path.
3. El servidor no permite utilizar el método DELETE, se soluciona no enviendo ningun parametro a la hora de ejecutar el método.
4. El servidor no se ejecuta, se soluciona regresando a un commit anterior y agregando los nuevos metodos del commit con el error.