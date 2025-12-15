# Чтение qr

### Библиотеки:
- <b>pyzbar</b> - декодирование штрих- и qr-кодов
- <b>math</b> - Расширенная математика
- <b>CvBridge</b> - перевод sensor_msgs.Image(класс изображений, который выдает дрон) в читабельный для программы вид

### Служебные переменные:
- <b>bridge</b> - функция для перевода в формат, читабельный для программы вид
- <b>qr_code</b> - хранит в себе данные из последнего прочитанного qr-кода
- <b>printed_color</b> - текущий цвет на камере
- <b>image_sub</b> - каждый новый кадр с камеры "image_raw" проходит через самописную функцию "color_callback", для определения цвета.Структура: image_sub = rospy.Subscriber(*ссылка на камеру*, *Тип обрабатываемого изображения(Image)*, *Фнкция обработки камеры*, *Размер очереди. Пре перегрузке программы неактуальные фото удаляются(если равно 1, то оставляет в очереди лишь 1 кадр))
- <b>color_sub</b> - каждый новый кадр с камеры "image_raw" проходит через самописную функцию "qr_callback", для поиска и чтения qr-кода.Структура: image_sub = rospy.Subscriber(*ссылка на камеру*, *Тип обрабатываемого изображения(Image)*, *Фнкция обработки камеры*, *Размер очереди. Пре перегрузке программы неактуальные фото удаляются(если равно 1, то оставляет в очереди лишь 1 кадр))

### Функция поиска и чтения QR-кода:
```
def qr_callback(msg): - Создание функции qr_callback. msg - переменная с изображением с камеры
    global qr_code - Говорит функции использовать переменную с доступом для всего кода, а не только для qr_callback
    img = bridge.imgmsg_to_cv2(msg, 'bgr8') - Перевод изоюражения в читаемый для программы формат
    barcodes = pyzbar.decode(img) - Поиск qr-кодов в кадре
    for barcode in barcodes: - Цикл, который проходится по все найденным qr-кодам
        b_data = barcode.data.decode('utf-8') - Прочтение qr-кода и помещение его данных в переменную b_data
        b_type = barcode.type - Тип переменной
        (x, y, w, h) = barcode.rect - Координаты qr-кода
        xc = x + w/2
        yc = y + h/2
        qr_code = b_data # ДОБАВЛЕНО - Присваивание расшифрованных значений qr-кода глобальной переменной qr_code.
```
#### &emsp;&emsp;&emsp;&emsp;Как модифицировать код из документации:
&emsp;&emsp;&emsp;&emsp;1. Добавить строку "global qr_code" в начале <br>
&emsp;&emsp;&emsp;&emsp;2. Добавить строку "qr_code = b_data"

### Функция определения цвета:
```
def color_callback(msg): - Создание функции color_callback. msg - переменная с изображением с камеры
    global printed_color - Говорит функции использовать переменную с доступом для всего кода, а не только для color_callback
    img = bridge.imgmsg_to_cv2(msg, 'bgr8') - Перевод изоюражения в читаемый для программы формат

    img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV) - Перевод цветовой модели кадра из BGR в HSV
    
    h = img.shape[0] - Определение кол-ва пикселей кадра по вертикали
    w = img.shape[1] - Определение кол-ва пикселей кадра по горизонтали
    r = 20 - Длина половины грани обрезаемого квадрата
    center = img_hsv[h // 2 - r:h // 2 + r, w // 2 - r:w // 2 + r] - Вырезание квадрата нужного размера из кадра

    # Определение средних значений на изображении
    mean_h = center[:, :, 0].mean() - Вычисление среднего значения цветового тона в цветовой модели HSV
    mean_s = center[:, :, 1].mean() - Вычисление среднего значения насыщенности в цветовой модели HSV
    mean_v = center[:, :, 2].mean() - Вычисление среднего значения яркости в цветовой модели HSV
    
    color = get_color_name(mean_h, mean_s, mean_v) - Определение названия цвета через функцию "get_color_name"
    if color != printed_color: - Если цвет изменился обновляем значение в переменной
        printed_color = color
```
#### &emsp;&emsp;&emsp;&emsp;Как модифицировать код из документации:
&emsp;&emsp;&emsp;&emsp;1. Прописать строку "global printed_color" <br>
&emsp;&emsp;&emsp;&emsp;2. Добавить вычисление среднего значения двух параметров hsv:<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;```
    mean_s = center[:, :, 1].mean() 
    mean_v = center[:, :, 2].mean()``` <br>
&emsp;&emsp;&emsp;&emsp;3. Изменить ```color = get_color_name(mean_h)``` -> ```color = get_color_name(mean_h, mean_s, mean_v)```<br>

### Функция перевода кода цвета в его название:
```
def get_color_name(h, s, v): - Создание функции
    if s < 40 or v < 40: - Проверка на темноту и насыщенность цвета
        return 'unknown' - Если цвет слишко темный или недостаточно насыщенный, функция возвращает "unknown", останавливая работу
    
    # Определение названия по значению цвета в цветовой системе HSV
    if h < 15: return 'red'
    elif h < 30: return 'orange'
    elif h < 60: return 'yellow'
    elif h < 90: return 'green'
    elif h < 120: return 'blue'
    elif h < 150: return 'blue'
    elif h < 170: return 'magenta'
    else: return 'unknown'
```
#### &emsp;&emsp;&emsp;&emsp;Как модифицировать код из документации:
&emsp;&emsp;&emsp;&emsp;1. Добавить в у функции аргументы s и v (get_color_name(h) -> get_color_name(h, s, v)) <br>
&emsp;&emsp;&emsp;&emsp;2. Добавить проверку на чрезмерную темноту или насыщенность цвета:<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;```
if s < 40 or v < 40:
  return 'unknown'
    ``` <br>
&emsp;&emsp;&emsp;&emsp;3. В определении названия по значению цвета поменять "cyan" на "blue"<br>
&emsp;&emsp;&emsp;&emsp;4. В последней строке поменять ```else: return 'red'``` на ```else: return 'unknown'```<br> 
&emsp;&emsp;&emsp;&emsp;*Учтите, что диапазоны h в определении названия цвета возможно придется подстраивать под камеру дрона, поэтому стоит почитать про систему [HSV](https://ru.wikipedia.org/wiki/HSV_(цветовая_модель))*

### Краткое объяснение работы распознования qr-кода:
Ссылка "image_raw" передает новый кадр в программу<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br>
 Программа посылает новый кадр в функцию qr_callback 
 ``` 
 image_sub = rospy.Subscriber('main_camera/image_raw', Image, qr_callback, queue_size=1)
 ```
 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br> 
  Функция переводит фото в читабельный вариант и ищет qr-код
  ```
    img = bridge.imgmsg_to_cv2(data, 'bgr8') - Перевод в формат "bgr8
    barcodes = pyzbar.decode(img) - Поиск qr-кодов
  ```
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br> 
 Найденные qr-коды читаются, а результаты записываются в переменную qr_code
 ```
for barcode in barcodes:
        qr_code = barcode.data.decode('utf-8')
 ```

### Краткое объяснение работы определения цвета:
Ссылка "image_raw" передает новый кадр в программу<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br>
 Программа посылает новый кадр в функцию image_callback 
 ``` 
 image_sub = rospy.Subscriber('main_camera/image_raw', Image, color_callback, queue_size=1)
 ```
 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br> 
  Функция переводит фото в читабельный вариант и меняет цветовую модель на HSV
  ```
    img = bridge.imgmsg_to_cv2(data, 'bgr8') - Перевод в формат "bgr8
    img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
  ```
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br> 
В центре фото вырезается квадрат, в котором мы считаем средние знаечния h, s и v. 
```
    h = img.shape[0]
    w = img.shape[1]
    r = 20
    center = img_hsv[h // 2 - r:h // 2 + r, w // 2 - r:w // 2 + r]
  ```
  *Квадрат вырезается для того, чтобы не обрабатывать все изображение, т.к. тогда цвет паркета и aruco меток будут мешать правильному определению цвета*<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;🡇<br> 
Определяется среднее значение h, для определния по нему цвета, через функцию get_color_name:
```
mean_h = center[:, :, 0].mean()
    mean_s = center[:, :, 1].mean()
    mean_v = center[:, :, 2].mean()
    
    color = get_color_name(mean_h, mean_s, mean_v)
    if color != printed_color:
        printed_color = color
```
*Определение цвета раболтает так: цвета в HSV определяются идет в определенном диапазоне. Мы считываем среднее h квадрата и смотрим, в диапазоне какого цвета надохится найденное число*

### Где взять оригинальные коды:
- Чтение qr-кодов: Документация clover -> Программирование -> Компьютерное зрение -> Раздел "Примеры"
- Определение цвета: Файлы -> examples -> camera.py
