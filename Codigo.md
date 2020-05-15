### Ejemplo
import org.apache.spark.ml.classification.LinearSVC

// Cargamos los datos
val training = spark.read.format("libsvm").load("data/mllib/sample_libsvm_data.txt")

val lsvc = new LinearSVC()
  .setMaxIter(10)
  .setRegParam(0.1)

// Se ajusta al modelo
val lsvcModel = lsvc.fit(training)

// Imprime los coeficientes y los interpreta
println(s"Coefficients: ${lsvcModel.coefficients} Intercept: ${lsvcModel.intercept}")
