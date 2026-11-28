# homework-1.1
import numpy as np

 
np.random.seed(42)

matrix = np.random.randint(-100, 101, size=(10, 10))

print("1. Исходная матрица:")
print(matrix)
print()

print("2. Среднее арифметическое по каждой строке:")
print(matrix.mean(axis=1))
print()

print("3. Среднее арифметическое по каждому столбцу:")
print(matrix.mean(axis=0))
print()

max_value = matrix.max()
max_index = np.unravel_index(np.argmax(matrix), matrix.shape)

print(f"4. Глобальный максимум: {max_value}")
print(f"   Индекс (строка, столбец): {max_index}")
print()

row_sums = matrix.sum(axis=1)
mask = row_sums > 0
filtered_matrix = matrix[mask]

print("5. Строки, у которых сумма элементов > 0:")
print(filtered_matrix)
print()

print("6. Форма filtered_matrix:", filtered_matrix.shape)
