# Домашнее задание к работе 18

## Условие задачи
Вариант 14. Создать запись «Игрок», заполнить её поля и вывести сведения на экран.

* Фамилия
* Дата и место рождения
* Амплуа
* Количество игр
* Количество жёлтых карточек

Вывести сведения о футболистах старше 20 лет, получающих не более одной карточки за 10 игр.

## 1. Алгоритм и блок-схема

### Алгоритм
## Алгоритм домашнего задания (Вариант 14)

Программа работает со структурой `Player`, содержащей сведения об игроке. Домашнее задание реализовано в функции `dz()`.

### 1. Создание и заполнение структуры
В структуре хранятся фамилия (`surname`), дата рождения (`day`, `month`, `year`), место рождения (`birthplace`), амплуа (`position`), количество игр (`games`) и жёлтых карточек (`cards`). Функция `read_player()` получает адрес структуры и заполняет её поля. При неверном вводе выводится сообщение об ошибке.

### 2. Определение возраста
Функции `time()` и `localtime()` возвращают текущую календарную дату. Функция `age()` вычисляет разность текущего года и года рождения. Если день рождения в текущем году ещё не наступил, возраст уменьшается на единицу.

### 3. Проверка условия и вывод
Игрок удовлетворяет условию, если его возраст в полных годах больше 20, количество сыгранных игр положительно и на каждые 10 игр приходится не более одной жёлтой карточки. Последнее условие проверяется выражением `10LL * player.cards <= player.games`. Оно позволяет избежать деления на ноль и потери точности. При выполнении всех условий функция `put_player()` выводит поля структуры. Иначе выводится сообщение о несоответствии условию.

**Пример.** Игрок 1990 года рождения, сыгравший 20 игр и получивший 2 карточки, удовлетворяет условию. При 3 карточках за 20 игр условие не выполняется.

В лабораторной части дополнительно реализованы работа с точками, вычисление расстояния, середины отрезка и координатной четверти. В задании 2.2 выполняется только пункт 5: «до воскресенья k дней и m часов». Вычисляется число полных часов до начала ближайшего воскресенья, затем оно делится на дни и часы. В воскресенье результат равен нулю. Текущее местное время и результат центрируются в окне шириной 80 символов и высотой 10 строк (задание 2.3).

### Блок-схема
![Блок-схема алгоритма](image.png)



## 2. Реализация программы(Лабораторная и домашняя)

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
#include <locale.h>
#include <time.h>

typedef struct {
    float x;
    float y;
    char name;
} Point;

typedef struct {
    char surname[50];
    int day, month, year;
    char birthplace[50];
    char position[30];
    int games;
    int cards;
} Player;

void put_point(Point z);
float dist(Point z, Point w);
Point middle(Point z, Point w);
int quarter(Point z);
void zd1(void);
void zd2(void);
int days_in_month(int month, int year);
void centered(const char* str);
int read_player(Player* p);
void put_player(Player p);
int age(Player p, struct tm today);
void dz(void);

int main(void) {
    setlocale(LC_CTYPE, "");
    int choice;
    puts("1 - Точки, 2 - Время, 3 - Домашнее задание, 0 - Выход");
    while (printf("Выбор: "), scanf("%d", &choice) == 1 && choice != 0) {
        switch (choice) {
            case 1: zd1(); break;
            case 2: zd2(); break;
            case 3: dz(); break;
            default: puts("Неверный номер");
        }
    }
    return 0;
}

void put_point(Point z) {
    printf("Точка %c (%.2f; %.2f)\n", z.name, z.x, z.y);
}

float dist(Point z, Point w) {
    return hypotf(z.x - w.x, z.y - w.y);
}

Point middle(Point z, Point w) {
    Point result = {(z.x + w.x) / 2, (z.y + w.y) / 2, 'M'};
    return result;
}

int quarter(Point z) {
    if (z.x > 0 && z.y > 0) return 1;
    if (z.x < 0 && z.y > 0) return 2;
    if (z.x < 0 && z.y < 0) return 3;
    if (z.x > 0 && z.y < 0) return 4;
    return 0;
}

void zd1(void) {
    Point a = {1, 2, 'A'};
    Point b = {5, -3, 'B'};
    printf("Введите координаты A и B (x y x y): ");
    if (scanf("%f%f%f%f", &a.x, &a.y, &b.x, &b.y) != 4)
        return;
    put_point(a);
    put_point(b);
    printf("Расстояние: %.2f\n", dist(a, b));
    put_point(middle(a, b));
    int q = quarter(a);
    if (q) printf("Четверть A: %d\n", q);
    else puts("Точка A лежит на оси");
}

int days_in_month(int month, int year) {
    int days[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (month == 2 && (year % 400 == 0 || (year % 4 == 0 && year % 100 != 0)))
        return 29;
    return days[month - 1];
}

void centered(const char* str) {
    int len = 0;
    for (size_t i = 0; str[i]; i++)
        if (((unsigned char)str[i] & 0xC0) != 0x80)
            len++;
    int left = (80 - len) / 2;
    int right = 80 - len - left;
    for (int i = 0; i < left; i++) putchar('*');
    printf("%s", str);
    for (int i = 0; i < right; i++) putchar('*');
    puts("");
}

void zd2(void) {
    time_t t = time(NULL);
    struct tm* mytime = localtime(&t);

    if (mytime == NULL) {
        puts("Ошибка получения времени");
        return;
    }

    int hours = 0;
    if (mytime->tm_wday != 0) {
        hours = (7 - mytime->tm_wday) * 24 - mytime->tm_hour;
        if (mytime->tm_min != 0 || mytime->tm_sec != 0)
            hours--;
    }

    int days = hours / 24;
    hours %= 24;

    char str[256];

    for (int i = 0; i < 4; i++)
        centered("");

    sprintf(str, "Местное время %02d:%02d:%02d",
            mytime->tm_hour, mytime->tm_min, mytime->tm_sec);
    centered(str);

    sprintf(str, "До воскресенья %d дней и %d часов", days, hours);
    centered(str);

    for (int i = 0; i < 4; i++)
        centered("");
}

int read_player(Player* p) {
    printf("Фамилия: ");
    if (scanf("%49s", p->surname) != 1) return 0;
    printf("Дата рождения (д м г): ");
    if (scanf("%d%d%d", &p->day, &p->month, &p->year) != 3 ||
        p->year < 1900 || p->month < 1 || p->month > 12 ||
        p->day < 1 || p->day > days_in_month(p->month, p->year)) return 0;
    printf("Место рождения (без пробелов): ");
    if (scanf("%49s", p->birthplace) != 1) return 0;
    printf("Амплуа (без пробелов): ");
    if (scanf("%29s", p->position) != 1) return 0;
    printf("Количество игр и желтых карточек: ");
    if (scanf("%d%d", &p->games, &p->cards) != 2 || p->games < 0 || p->cards < 0)
        return 0;
    return 1;
}

void put_player(Player p) {
    printf("Фамилия: %s\nДата рождения: %02d.%02d.%04d\nМесто рождения: %s\n"
           "Амплуа: %s\nИгры: %d\nЖелтые карточки: %d\n",
           p.surname, p.day, p.month, p.year, p.birthplace, p.position, p.games, p.cards);
}

int age(Player p, struct tm today) {
    int years = today.tm_year + 1900 - p.year;
    if (today.tm_mon + 1 < p.month ||
        (today.tm_mon + 1 == p.month && today.tm_mday < p.day))
        years--;
    return years;
}

void dz(void) {
    Player player;
    if (!read_player(&player)) {
        puts("Ошибка ввода");
        return;
    }
    time_t t = time(NULL);
    struct tm* today = localtime(&t);
    if (today == NULL) {
        puts("Ошибка получения даты");
        return;
    }
    int years = age(player, *today);
    if (years > 20 && player.games > 0 && 10LL * player.cards <= player.games)
        put_player(player);
    else
        puts("Игрок не соответствует условию");
}
```

## 4. Информация о разработчике

Медведкин Артём Александрович группа бТИИ-262
