# Мой коспект

# Мой первый калькулятор

```
print("Введите первое число: ")
numberA = int(input())

print("Введите второе число: ")
numberB = int(input())

print(f"Сумма чисел {numberA} и {numberB} = {numberA + numberB}")
print(f"Разность чисел {numberA} и {numberB} = {numberA - numberB}")
print(f"Произведение чисел {numberA} и {numberB} = {numberA * numberB}")
print(f"Частное чисел {numberA} и {numberB} = {numberA / numberB}")
```

# Конвертация

```
print(type(str(55)))
print(type(str(0.32)))
print(type(float(432)))
print(type(float(23)))
print(type(int(6.44)))
print(type(int(23.22)))
```

# Дополнительные операторы деления

```
print(f"Результат остаточного деления числа 432 на 23 =", 435 % 23)

print(f"Результат остаточного деления числа 543 на 246 =", 543 % 246)

print(f"Результат остаточного деления числа 400 на 20 =", 400 // 20)
```

# Работа с условиями

```
myAge = int(input("Введите ваш возраст: "))

if (myAge >= 0 and myAge < 13):
    print ("Вы ребенок!")
elif (myAge >= 13 and myAge < 20):
    print ("Вы подросток.")
elif (myAge >= 20 and myAge < 60):
    print ("Вы взрослый.")
else:
    print ("Вы пенсионер.")
```

# Игра с числом

```
print ("Игра - Отгадай число!\n")
sluchch = 5
inputch = int(input("Угадай какое число я загадал. (1 - 10) "))

while sluchch != inputch:
    if sluchch < inputch:
        print("Ты не угадал! Загаданное число меньше!")
    else:
        print("Ты не угадал! Загаданное число больше!")
    inputch = int(input("Попробуй еще раз! "))

print("Вы угадали. Поздравляем!")
```

# For

```
for i in range(0, 51):
    print(i)
```

# Суммы числе от одного до m

```
summa = 0
ch = int(input("Введите ваше число: "))

for i in range(1, ch + 1):
    summa += i

print(summa)
```

# Задания с числами

```
proiz = 1
vvodchicslo = 1

while vvodchicslo != 0:
    proiz *= vvodchicslo
    print ("При вводу 0, программа остановиться.")
    vvodchicslo = int(input("Можете вводить свое число: "))

print("Произведение ваших чисел равно:", proiz)

for i in range(1, 101):
    if i % 3 != 0 and i % 5 != 0:
        print(i, end = "")
```

# Использование индексов

```
st = "Я использую индексы прямо сейчас в этом примере."

print(st[-1])
print(st[-7;-1])
print(st[:-13])
print(st[-13:])
print(st[::-1])
```


# Списки и как работать с ними

```
fruits = ["apple", "banana" "banana", "cherry"]

fruits.append ("orange")
fruits.insert(1, "lemon")
fruits.pop(2)

print(fruits)

grades = [85, 90, 78, 92, 88, 76, 95, 89, 100, 72]

print(max(grades))
print(min(grades))
vse = sum(grades)
print(vse / 10)
grades.sort()
print(grades)
```

# Импорт библиотеки math

```
import math

part_1_1 = math.cos(math.pi/3) + math.log2(16)
part_1_2 = sum([math.factorial(n) + 1 for n in range(0,4)])
part_1 = part_1_1 * part_1_2

print(part_1)
```

# Импорт библиотеки random

```
import random

life = 5
rand_num = random.randint(1, 50)
isWin = False

print("Было загаданно число от 0 до 50. Попробуй угадать!")
while life != 0:
    num = int(input("Введите число: "))
    
    if num == rand_num:
        print("Вы победили!")
        isWin = True
        break

    elif num < rand_num:
        print("Загаданное число больше.")
        life -= 1

    elif num > rand_num:
        print("Загаданное число меньше.")
        life -= 1
    
print("Вы проиграли!")
```

# Генерация пароля по параметрам

```
import random
import string

def password_generation(lenPas, iSnums, isUpAlpha):
    symbols = string.ascii_lowercase
    password = ''
    if isUpAlpha:
        symbols += string.ascii_uppercase
    if iSnums:
        symbols += '1234567890'
    for _ in range(lenPas):
        password += random.choice(symbols)
    return password


print(password_generation(999, True, True))
```

# Задания

```
def chetnost(num):
    if num % 2 == 0
        return True
    else:
        return False

print(chetnost(10))


def Count_Wovels_Symbols(word):
    wovelsSymbols = "аеёиоуыэюя"
    count = 0
    for sym in wovelsSymbols:
        count += word.count(sym)

    return count


def SumDigitsOfNumber(number):
    strNumber = str(number)
    for i in strNumber:
        summa += int(i)
        
    return(summa)
```



# Приложение, трансформирующее величины длин
```
def Convert(metrics1, metrics2, value, result):
    if len(metrics1) == 0 or len(metrics2) == 0:
        result.config(text="Одна из метрик не выбрана")
    elif not value.isdigit():
        result.config(text="В строке есть нечисловые символы")

    elif metrics1 == "Миллиметры":
        if metrics2 == "Миллиметры":
            result.config(text="Результат: " + value)
        elif metrics2 == "Сантиметры":
            result.config(text="Результат: " + str(int(value) / 10))
        elif metrics2 == "Дециметры":
            result.config(text="Результат: " + str(int(value) / 100))
        elif metrics2 == "Метры":
            result.config(text="Результат: " + str(int(value) / 1000))
        elif metrics2 == "Километры":
            result.config(text="Результат: " + str(int(value) / 1000000))


from tkinter import *
from tkinter import ttk
from funcs import Convert

root = Tk()
root.title("Первое приложение")
root.geometry("500x300")

text1 = ttk.Label(text="из")
text1.place(relx=0.1,rely=0.11)

text1 = ttk.Label(text="в")
text1.place(relx=0.5,rely=0.11)

metrics = ["Миллиметры", "Сантиметры", "Дециметры", "Метры", "Километры"]

items1 = ttk.Combobox(values=metrics)
items1.place(relx=0.15, rely=0.1, width=150, height = 30)

items2 = ttk.Combobox(values=metrics)
items2.place(relx=0.55, rely=0.1, width=150, height = 30)

text3 = ttk.Label(text="Введите значение:")
text3.place(relx=0.15, rely=0.3)

input_num = ttk.Entry()
input_num.place(relx=0.15, rely=0.4, width=150, height=30)

result = ttk.Label(text="Результат: ")
result.place(relx=0.55, rely = 0.4)

convert = ttk.Button(text="Конвертировать",
                     command=lambda: Convert(items1.get(), items2.get(), input_num.get(), result))
convert.place(relx=0.35, rely=0.6, width = 150, height = 50)

root.mainloop()
```



# Приложение с картинками

```
from PIL import ImageTk

def img_size(sc1, sc2, var, canvas, variant, imgs):
    w = sc2.get()
    h = sc1.get()
    a = var.get()
    if a in variant:
        orig_img = imgs[a]
        resized_img = orig_img.resize((w, h))
        img_tk = ImageTk.PhotoImage(resized_img)
        canvas.image = img_tk
        canvas.delete("all")
        canvas.create_image(0, 0, anchor='nw', image=img_tk)

def choise(sc1, sc2, var, canvas, variant, imgs):
    a = var.get()
    canvas.create_image(0, 0, anchor='nw', image=variant[a])
    img_size(sc1, sc2, var, canvas, variant, imgs)

def canvas_size(sc1, sc2, var, canvas, varian, imgs):
    w = sc2.get()
    h = sc1.get()
    canvas.config(width=w, height=h)
    img_size(sc1, sc2, var, canvas, varian, imgs)


from tkinter import *
from PIL import ImageTk, Image
from funcs import choise, canvas_size

root = Tk()
root.title("Котики")
root.geometry("800x720")
root.resizable(width=False, height=False)

var = IntVar()
var.set(0)

imgs = {1: Image.open('Python/kesson2/images/cat1.jpg'),
        2: Image.open('Python/kesson2/images/cat2.jpg'),
        3: Image.open('Python/kesson2/images/cat3.jpg'),
        4: Image.open('Python/kesson2/images/cot4.jpg')}

img_b1 = imgs[1].resize((150, 150))
img_b1 = ImageTk.PhotoImage(img_b1)

img_b2 = imgs[2].resize((150, 150))
img_b2 = ImageTk.PhotoImage(img_b2)

img_b3 = imgs[3].resize((150, 150))
img_b3 = ImageTk.PhotoImage(img_b3)

img_b4 = imgs[4].resize((150, 150))
img_b4 = ImageTk.PhotoImage(img_b4)

variant = {1: img_b1,
           2: img_b2,
           3: img_b3,
           4: img_b4,}

b1 = Radiobutton(width=150, height=150, indicatoron=0, variable=var, value=1, image=img_b1, 
                 command=lambda: choise(sc1, sc2, var, canvas, variant, imgs))
b1.place(relx=0.1, rely=0.75)

b2 = Radiobutton(width=150, height=150, indicatoron=0, variable=var, value=2, image=img_b2,
                 command=lambda: choise(sc1, sc2, var, canvas, variant, imgs))
b2.place(relx=0.3, rely=0.75)

b3 = Radiobutton(width=150, height=150, indicatoron=0, variable=var, value=3, image=img_b3, 
                 command=lambda: choise(sc1, sc2, var, canvas, variant, imgs))
b3.place(relx=0.5, rely=0.75)

b4 = Radiobutton(width=150, height=150, indicatoron=0, variable=var, value=4, image=img_b4, 
                 command=lambda: choise(sc1, sc2, var, canvas, variant, imgs))
b4.place(relx=0.7, rely=0.75)

sc1 = Scale(from_=50, to=400, length=400, 
            command=lambda val: canvas_size(sc1, sc2, var, canvas, variant, imgs))
sc1.place(relx=0.18, rely=0.1)

sc2 = Scale(from_=50, to=400, length=400, orient='horizontal', 
            command=lambda val: canvas_size(sc1, sc2, var, canvas, variant, imgs))
sc2.place(relx=0.25, rely=0.03)

canvas = Canvas(width=50, height=50, bg="white")
canvas.place(relx=0.25, rely=0.1)

root.mainloop()
```