Задания:
1) class Product:
    # Опишите инициализатор класса.
    # Инициализатор должен принять на вход
    # название (name) и количество (quantity) товара.
    # В теле инициализатора задайте соответствующие атрибуты экземпляра класса.
    def __init__(...):
        ...

    def get_basic_info(self):
        return f'{self.name} (в наличии: {self.quantity})'

    def get_full_info(self):
        pass


class Kettlebell(Product):
    # Опишите инициализатор класса и переопределите метод get_full_info()
    ...


class Clothing(Product):
    # Опишите инициализатор класса и переопределите метод get_full_info()
    ...


# Для проверки вашего кода создадим пару объектов...
small_kettlebell = Kettlebell('Гиря малая', 15, 2)
shirt = Clothing('Футболка', 5, 'L')

# ...и вызовем их методы:
print(small_kettlebell.get_full_info())
print(shirt.get_full_info())
2) # Импортируйте нужную библиотеку.


class Store:
    def __init__(self, address):
        self.address: str = address

    def is_open(self, date) -> bool:
        # Метод is_open() в родительском классе всегда возвращает False,
        # это "код-заглушка", метод, предназначенный для переопределения
        # в дочерних классах.
        return False

    def get_info(self, text_date) -> str:
        # С помощью шаблона даты преобразуйте строку text_date в объект даты:
        date_object = datetime.strptime(...)

        # Передайте в метод is_open() объект даты date_object и определите,
        # работает ли магазин в указанную дату.
        # В зависимости от результата будет выбрано значение
        # для переменной info.
        if self.is_open(date_object):
            info = 'работает'
        else:
            info = 'не работает'
        return f'Магазин по адресу {self.address} {text_date} {info}'


class MiniStore(Store):
    # Переопределите метод is_open().
    # Мини-маркеты работают только по будним дням (пн-пт)
    def is_open(self, date: datetime) -> bool:


class WeekendStore(Store):
    # Магазины выходного дня работают только по выходным (сб-вс)
    # Переопределите метод is_open().
    def is_open(self, date: datetime) -> bool:


class NonStopStore(Store):
    # Магазины non-stop работают всегда
    # Переопределите метод is_open().
    def is_open(self, date: datetime) -> bool:


mini_store = MiniStore('Улица Немига, 57')
print(mini_store.get_info('29.03.2024'))
print(mini_store.get_info('30.03.2024'))

weekend_store = WeekendStore('Улица Толе би, 321')
print(weekend_store.get_info('29.03.2024'))
print(weekend_store.get_info('30.03.2024'))

non_stop_store = NonStopStore('Улица Арбат, 60')
print(non_stop_store.get_info('29.03.2024'))
print(non_stop_store.get_info('30.03.2024'))

