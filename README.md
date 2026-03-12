# Лабораторная работа №2
# Вариант 4
## Мазур София группа ИТ-15

## Задание 1
### Изменения и исправления

1. **Epic Games код-стайл**  
   - Классы: `Node` → `FNode`, `Stack` → `FStack`.  
   - Методы PascalCase: `Push`, `Pop`, `Print`, `ClearStack`, `GetTop`.  
   - Поля класса PascalCase: `Top`, `Data`, `Next`.  
   - Дружественная функция: `AddElementAndPrintAddress`.
   - Исправлено расположение фигурных скобок.

2. **Конструкторы и деструкторы**  
   - Деструктор `~FStack()` автоматически очищает стек, предотвращая утечки памяти.

3. **Исправление const**  
   - Метод `GetTop()` объявлен и определён как `FNode* GetTop() const;`, чтобы избежать ошибок компиляции.

4. **Удаление `using namespace std;`**  
   - Все вызовы `cout`, `cin`, `endl` заменены на `std::cout`, `std::cin`, `std::endl`.

5. **Валидация ввода с клавиатуры**  
   - Функция `GetValidatedInt(const std::string& Prompt)` проверяет корректность ввода целых чисел.  
   - При ошибочном вводе поток очищается, и пользователь получает предупреждение.

6. **Поддержка UTF-8 для Windows**  
   - Используются `setlocale(LC_ALL, "Russian");` для отображение русских символов.
7. **Разделение на файлы**  
   - `Node.h` — класс узла стека (`FNode`).  
   - `Stack.h` — описание стека (`FStack`) и дружественной функции.  
   - `Stack.cpp` — реализация методов стека.  
   - `Lab2_task1.cpp` — основной файл.

## Задание 2

1. **Epic Games код-стайл**
  - Переименован класс `Queue` → `FQueue`
  - `Node` → `FNode`
  - `P1` → `head`
  - `P2` → `tail`
  - методы приведены к PascalCase (Push, Pop, Show и т.д.).
  - Исправлено расположение фигурных скобок.
  - Использован `nullptr` вместо `NULL`. 

2. **Разделение на файлы** 
  - `Queue.h` - описание очереди.
  - `Queue.cpp` - реализация методов очереди.
  - `Utils.h` - описание вспомогательных функций.
  - `Utils.cpp` - реализация вспомогательных функций.
  - `Lab2_task2.cpp` - основной файл.

3. **Удаление `using namespace std;`**  
  - Все вызовы `cout`, `cin`, `endl` заменены на `std::cout`, `std::cin`, `std::endl`.

4. **Исправление двойного присваивания next**
  - В функции Push выполнялось лишнее присваивание next.

5. **Исправление потенциального обращения к nullptr**
Функции PrintHeadData(в прошлом getP1data) и PrintTailData(в прошлом getP2data) могли вызывать ошибку при пустой очереди.
Добавлена проверка указателя.

## Задание 4
1. **Epic Games код-стайл**  
   - Классы: `Uzel` → `FNode`, `Spisok` → `FDoublyLinkedList`.  
   - Методы PascalCase: `AddNode`, `PrintList`, `Clear`, `PrintBetweenMinMax`.  
   - Поля класса lowerPascalCase: `head`, `value`, `previous`, `next`.  
   - Исправлено расположение фигурных скобок по стилю Epic Games.  
   - Исправлено множество транслитных переменных по типу `Znachenie`

2. **Конструкторы и деструкторы**  
   - Деструктор `~FDoublyLinkedList()` автоматически очищает список, предотвращая утечки памяти.  
   - Добавлен конструктор по умолчанию с вызовом `Initialize()`.  

3. **Исправление const**  
   - Методы, не изменяющие состояние списка, объявлены как `const`:  
     `PrintList() const`, `PrintBetweenMinMax() const`, `FindMinMax(FNode*& OutMin, FNode*& OutMax) const`, `IsFirst(FNode* A, FNode* B) const`.  

4. **Удаление `using namespace std;`**  
   - Все вызовы `cout`, `cin`, `endl` заменены на `std::cout`, `std::cin`, `std::endl`.  

5. **Разделение на файлы**  
   - `DoublyLinkedList.h` — описание класса `FDoublyLinkedList`.  
   - `DoublyLinkedList.cpp` — реализация методов списка.
   - `Node.h` - описание структуры `FNode`
   - `Lab2_task4.cpp` — основной файл с точкой входа.  

6. **Исправление логики**  
   - Метод `PrintBetweenMinMax()` корректно выводит элементы между минимальным и максимальным узлом.  
   - Проверка, какой элемент встречается первым, вынесена в отдельный метод `IsFirst(FNode* A, FNode* B) const`.  
   - Булевы переменные переименованы по стандарту Epic Games (`EstElementy` → `bHasElements`).  
