# ДЗ-4

Карамов Карим Артурович 263  
Сделано на 8 баллов. Бонус за Terraform - 0.

## 4 и 6 баллов

Вошёл в консоль Yandex Cloud и создал каталог `hw4`.

![Консоль](my_evid/1.png)

Создал сеть `my-network` и подсеть `subnet-1` (`10.52.0.0/24`). В ней поднял Ubuntu на ВМ `balancer`. Внутренний IP - `10.52.0.6`, внешний - `89.169.148.161`.

![Сеть](my_evid/2.png)

![ВМ](my_evid/4.png)

![Адреса](my_evid/5.png)

Зашёл по SSH и проверил имя и адрес.

```console
karich@balancer:~$ hostname
balancer
karich@balancer:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.52.0.6/24 metric 100 fe80::d20d:29ff:fe4b:6ddb/64 
karich@balancer:~$
```

## 8 баллов

На `vm-1` и `vm-2` поднял Python-сервер, который в ответ на запрос отдаёт имя машины. По SSH заходил через `balancer`.

```console
karich@vm-1:~$ hostname
vm-1
karich@vm-1:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.52.1.9/24 metric 100 fe80::d20d:17ff:fe71:f754/64 
```

```console
karich@vm-2:~$ hostname
vm-2
karich@vm-2:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.52.2.33/24 metric 100 fe80::d20d:9fff:fec9:18ed/64 
```

Запросы на публичный адрес принимает `vm-alb` и отправляет их на одну из двух ВМ. Обе слушают порт 8080. Балансировщик проверяет их по пути `/`.

![Роутер](my_evid/7.png)

## Проверки

**Через балансировщик.** Сделал 14 запросов на один адрес. Шесть раз ответила `vm-1`, восемь раз - `vm-2`.

```console
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-1
❯ curl http://89.169.134.242/
Hello from vm-1
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-1
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-1
❯ curl http://89.169.134.242/
Hello from vm-1
❯ curl http://89.169.134.242/
Hello from vm-1
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
```

![Проверки](my_evid/8.png)

**После остановки сервиса.** Остановил сервер на `vm-1` и дождался статуса `UNHEALTHY`. Все 9 следующих запросов попали на `vm-2`.

```console
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
❯ curl http://89.169.134.242/
Hello from vm-2
```

![Отказ](my_evid/9.png)

**Напрямую.** У обеих веб-ВМ только внутренние IP.

![Машины](my_evid/10.png)

В `vm-rules` открыл TCP 8080 только для группы балансировщика `alb-309`, а SSH - для `balancer-rules`.

![Правила](my_evid/11.png)

С машины `balancer` попробовал открыть страницу на работающей `vm-2` по внутреннему IP. Через пять секунд получил тайм-аут.

```console
karich@balancer:~$ hostname
balancer
karich@balancer:~$ curl -v --connect-timeout 5 http://10.52.2.33:8080/
*   Trying 10.52.2.33:8080...
* Connection timed out after 5002 milliseconds
* closing connection #0
curl: (28) Connection timed out after 5002 milliseconds
karich@balancer:~$ 
```
