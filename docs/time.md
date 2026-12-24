# Time (`time.h`)

Модуль кроссплатформенной реализации времени.

Структуры:
```c
// Текущее время:
struct TimeCurrent {
    uint64_t ticks;
    uint32_t year;
    uint32_t month;
    uint32_t day;
    uint32_t hour;
    uint32_t min;
    uint32_t sec;
    uint32_t ms;
};
```

```c
// Смещение пояса UTC:
struct TimeOffsetUTC {
    int32_t offset;
    int32_t hour;
    int32_t min;
};
```

Макросы:
- `Time_cpu_pause()` - Аппаратная микро-пауза CPU для циклов активного ожидания (без переключения контекста).

Функции:
- `uint64_t Time_ticks(void)` - Получить наносекунды от старта программы.
- `double Time_monotonic(void)` - Монотонный таймер высокого разрешения в секундах.
- `double Time_time(uint64_t ticks)` - Получить секунды.
- `double Time_time_ms(uint64_t ticks)` - Получить миллисекунды.
- `uint64_t Time_time_ns(uint64_t ticks)` - Получить наносекунды.
- `void Time_sleep_ns(uint64_t ns)` - Сон на заданное число наносекунд (высокая точность на Windows 10/11 и POSIX).
- `void Time_sleep(double seconds)` - Остановить выполнение кода на определенное время в секундах с дробной частью.
- `void Time_delay(double seconds)` - Задержать выполнение кода на определенное время в секундах с дробной частью (большая точность чем у Time_sleep). Комбинированный sleep (по возможности) + active wait для докрутки ожидания в коде.
- `double Time_now(double *x)` - Возвращает время с начала Unix-эпохи в секундах (double) с точностью до мс.
- `TimeOffsetUTC Time_get_utc_offset(void)` - Узнать у устройства смещение часового пояса.
- `TimeCurrent Time_get_current(bool local_time)` - Получить дату и время.
- `void Time_init(void)` - Инициализация времени. Вызывается при инициализации ядра.
