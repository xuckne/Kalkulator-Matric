# Калькулятор матриц Торговцева ИС-323
---
- первые строк икода импортируют главный пакет кода main
- далее происходит импорт компонента
- fmt для ввода и вывода


- через функцию main происходит вход в программу

fmt.Println("Выберите операцию:")
fmt.Println("1. Сложение матриц")
fmt.Println("2. Вычитание матриц")
fmt.Println("3. Умножение матрицы на число")
fmt.Println("4. Умножение матриц")
- данные строки показывают пользователю список команд, которые он может использовать для дейтсвий с матрицами

var choice int
- объясление переменной и ее данные хранятся в целых числах, так же хранит выбор пользователя

fmt.Scan(&choice)
-чтение числа и его вывод в choice

switch choice
-начало конструкции по выбранному варианту

case 1:
executeMatrixOperation(addMatrices, "сложения")
-если choice = 1, вызывается функция executeMatrixOperation, в неё передаётся функция addMatrices для сложения чисел

case 2:
executeMatrixOperation(subtractMatrices, "вычитания")
-если choice == 2, то для вычитания передаётся функция subtractMatrices


case 3:
multiplyByScalar()
-если choice == 3, вызывается функция умножения матрицы на число multiplyByScalar

case 3:
multiplyByScalar()
-если choice == 3, вызывается функция умножения матрицы на число multiplyByScalar

default:
fmt.Println("Неверный выбор")
-во всех остальных случаях выводится сообщение о неверном выборе

-дальше происходит зкрытие switch и main()

func readMatrix(name string) [][]float64 
-объявление функции readMatrix, принимающей name и возвращающей матрицу типа [][]float64 (число с плавающей точкой)

var rows, cols int
-объявление переменных rows и cols - числа строк и столбцов

fmt.Printf("Введите размерность матрицы %s (строки столбцы): ", name)
-вывод ввода размеры матрицы (например, "A" или "B")

fmt.Scan(&rows, &cols)
-строка кода принимает два целых числа (строки и столбцы) из ввода

matrix := make([][]float64, rows)
-каждое пустое отделение заполнится рядом чисел количества rows

fmt.Printf("Введите элементы матрицы %s построчно:\n", name)
-объявление пользователю вводить элементы построчно

for i := 0; i < rows; i++ 
-начало цикла по строкам

matrix[i] = make([]float64, cols)
-для каждой строки создаём срез из cols элементов типа float64

for j := 0; j < cols; j++ 
fmt.Scan(&matrix[i][j])
-вложенный цикл по столбцам: читаем по одному числу в matrix[i][j]

-конец цикла строк

return matrix
-возвращаем заполненную матрицу и конец функции readMatrix

func printMatrix(matrix [][]float64) 
-объявление функции для вывода матрицы в консоль

for _, row := range matrix
for _, val := range row {
fmt.Printf("%.2f\t", val)
}
fmt.Println()
-это двойной цикл range. для каждой строки и каждой ячейки печатаем значение с %.2f (2 знака после запятой), затем табуляция. после каждой строки печатаем перевод строки
конец printMatrix

func addMatrices(a, b [][]float64) [][]float64 {
return elementWiseOperation(a, b, func(x, y float64) float64 { return x + y })
}
-функция addMatrices возвращает результат операции сложения, реализованной через elementWiseOperation. тут передаётся функция func(x,y) x+y

func subtractMatrices(a, b [][]float64) [][]float64 {
return elementWiseOperation(a, b, func(x, y float64) float64 { return x - y })
}
- такая же функция для вычитания (передаётся x - y)

func elementWiseOperation(a, b [][]float64, op func(float64, float64) float64) [][]float64
-общая функция для операций, выполняемых над двумя матрицами одинаковой размерности
-op — функция, описывающая операцию над двумя числами

rows := len(a)
-количество строк первой матрицы

cols := len(a[0])
-количество столбцов первой матрицы (предполагается, что a не пустая и все строки одинаковой длины)

result := make([][]float64, rows)
-создаём результат — верхний срез строк длины rows

for i := 0; i < rows; i++ {
result[i] = make([]float64, cols)
for j := 0; j < cols; j++ {
result[i][j] = op(a[i][j], b[i][j])
-для каждой ячейки result[i][j] вызываем op(a[i][j], b[i][j]) и записываем результат

return result
-возвращаем результирующую матрицу
-конец elementWiseOperation

func multiplyByScalar()
-функция для умножения матрицы на скаляр не принимает аргументов, сама запрашивает матрицу и число

matrix := readMatrix("")
-читаем матрицу в аргумент name передаётся пустая строка

var scalar float64
-объявление переменной scalar типа float64 — множитель.

fmt.Print("Введите число для умножения: ")
fmt.Scan(&scalar)
-вывод просьбы ввести число и чтение скалярного множителя

result := make([][]float64, len(matrix))
for i := range matrix
result[i] = make([]float64, len(matrix[i]))
for j := range matrix[i]
result[i][j] = matrix[i][j] * scalar
-создаём матрицу той же формы и умножаем каждое значение на scalar

fmt.Println("Результат умножения на число:")
printMatrix(result)
-выводим результат
-конец multiplyByScalar

func multiplyMatrices()
-функция для умножения двух матриц

a := readMatrix("A")
b := readMatrix("B")
-чтение матриц A и B

if len(a[0]) != len(b)
fmt.Println("Ошибка: Количество столбцов матрицы A должно совпадать с количеством строк матрицы B")
return
-проверка размерностей: число столбцов A (len(a[0])) должно равняться числу строк B (len(b)). если нет — сообщение об ошибке и выход из функции

result := make([][]float64, len(a))
for i := range result
result[i] = make([]float64, len(b[0]))
for j := range result[i]
for k := 0; k < len(b); k++ 
result[i][j] += a[i][k] * b[k][j]
-алгоритм умножения матриц: result размером (rows of A) x (cols of B). Для каждой ячейки result[i][j] суммируем произведения a[i][k]*b[k][j] по k от 0 до len(b)-1 (количество строк B, оно же число столбцов A)

fmt.Println("Результат умножения матриц:")
printMatrix(result)
-выводим результат
-конец multiplyMatrices

type matrixOperation func([][]float64, [][]float64) [][]float64
-определение нового типа matrixOperation — это функция, принимающая две матрицы [][]float64 и возвращающая матрицу [][]float64. используется для передачи функций как параметров

func executeMatrixOperation(op matrixOperation, operationName string)
-функция для выполнения поэлементных операций (сложение/вычитание). Принимает op (функция операции) и operationName (для вывода)

fmt.Printf("Введите матрицы для %s\n", operationName)
-подсказка пользователю о вводе матрицы для указанной операции

a := readMatrix("A")
b := readMatrix("B")
-чтение матриц A и B

if len(a) != len(b) || len(a[0]) != len(b[0])
fmt.Println("Ошибка: Матрицы должны иметь одинаковую размерность")
return
-проверка количества строк и столбцов обеих матриц, оно должно быть одинаковым, иначе ошибка и выход

result := op(a, b)
fmt.Printf("Результат %s:\n", operationName)
printMatrix(result)
-вызов переданной операции op для a и b и вывод результата
-конец executeMatrixOperation

# Спасибо за внимание, аминь