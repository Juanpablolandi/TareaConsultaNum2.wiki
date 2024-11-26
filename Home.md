> > > # TAREA DE CONSULTA
> > ## Juan Pablo Landi
> > ## 16-11-2024
> ### Simpson 1/3
***
Esta aproximación es denominada “simple” debido a que utiliza tan solo un polinomio. Requiere el conocimiento de tres puntos equiespaciados: los extremos y un punto central. Aplicando esta expresión utilizando mayor cantidad de puntos intermedios(es decir, realizando más de un Simpson 1/3 dentro del intervalo)puede definirse la variante “compuesta” del método para el cual se utilizan N puntos que corresponden a n=N−1 sub intervalos.
***
CODIGO:
***
def integracionSimpson(f: (Double => Double), a: Double, b: Double): Double = {

  val divi: Double = (a + b) / 2

  ((b - a) * ((f(a) + 4 * f(divi) + f(b)))) / 6

}

//var n: Double => Double = (x: Double) => math.pow(2.72,x)

var n: Double => Double = (x: Double) => 1/(1 + (x * x))


def margenError(e : Double, o: Double) : Double = (e - o).abs


//var seEspera: Double = 1.71

var seEspera: Double = 0.7853

var obtengo: Double = integracionSimpson(n, 0, 1)


println("El valor que se obtuvo es de: " + obtengo)

println("El valor que se esperaba es de: " + seEspera)

println("El margen de error es de: " + margenError(obtengo, seEspera))

***
RESULTADO: 

El valor que se obtuvo es de: 1.7194948334980429

El valor que se esperaba es de: 1.71

El margen de error es de: 0.00949483349804292
***
El tipo de dato que devolverá la función integracion:
***
La función IntegraciónSimpson devuelve un Real (Double), ya que me devolerá la ejecución de dicha función
***
¿Cuáles son los parámetros que recibe la función?
***
Los parámetros que recibe son 3, una función la cual es la que se pretende resolver y dos Reales(Double) los cuales son los límites de la función definida

