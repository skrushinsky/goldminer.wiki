# Примеры запуска

Для справки:

```
$ python scripts/main.py --help

usage: main.py [-h] [-c CONF] [-l LOGFILE] [-v] [-o] [-f {json,text}]

optional arguments:
  -h, --help            show this help message and exit
  -c CONF, --conf CONF  configuration file
  -l LOGFILE, --logfile LOGFILE
                        log file
  -v, --verbose         increase output verbosity
  -o, --once            get one row of data and exit
  -f {json,text}, --format {json,text}
                        output format
```

Получить одну строчку (котировки только на текущий момент):

```
$ python scripts/main.py --once

2017-03-12T09:19:48|58.978|62.992|1204.500|17.030
```

Запустить в цикле, чтобы запросы производились через интервалы, заданные в конфигурации:

```
$ python scripts/main.py 
2017-03-12T09:05:21|58.978|62.992|1204.500|17.030
2017-03-12T09:39:22|58.978|62.992|1204.500|17.030
...
2017-03-12T13:30:18|58.978|62.992|1204.500|17.030
...
2017-03-12T18:56:57|59.214|63.523|1204.500|17.030
```
Как видно, на протяжении нескольких часов котировки не менялись. Лишь к вечеру стоимость доллара и евро повысились. Имеет смысл увеличить в конфигурации паузы между запросами.

Использовать стандартную конфигурацию:

```
$ scripts/main.py -c conf/default.conf 
```

Записывать котировки в текстовый файл так, чтобы каждая серия данных представляла собой строку

```
$ python scripts/main.py >> ./quotes.txt
```