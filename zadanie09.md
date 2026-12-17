PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec prometheus wget -qO- http://log:5001/metrics
# HELP python_gc_objects_collected_total Objects collected during gc
# TYPE python_gc_objects_collected_total counter
python_gc_objects_collected_total{generation="0"} 607.0
python_gc_objects_collected_total{generation="1"} 256.0
python_gc_objects_collected_total{generation="2"} 0.0
# HELP python_gc_objects_uncollectable_total Uncollectable objects found during GC
# TYPE python_gc_objects_uncollectable_total counter
python_gc_objects_uncollectable_total{generation="0"} 0.0
python_gc_objects_uncollectable_total{generation="1"} 0.0
python_gc_objects_uncollectable_total{generation="2"} 0.0
# HELP python_gc_collections_total Number of times this generation was collected
# TYPE python_gc_collections_total counter
python_gc_collections_total{generation="0"} 74.0
python_gc_collections_total{generation="1"} 6.0
python_gc_collections_total{generation="2"} 0.0
# HELP python_info Python platform information
# TYPE python_info gauge
python_info{implementation="CPython",major="3",minor="12",patchlevel="16",version="3.12.16"} 1.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 4.5592576e+07
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 3.360768e+07
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.79745754032e+09
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 0.17
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 9.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 1.048576e+06
# HELP log_attempts_total Liczba zarejestrowanych prób sprawdzenia hasła
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 5.0
log_attempts_total{found="false"} 1.0
# HELP log_attempts_created Liczba zarejestrowanych prób sprawdzenia hasła
# TYPE log_attempts_created gauge
log_attempts_created{found="true"} 1.7974575773918602e+09
log_attempts_created{found="false"} 1.7974575896236086e+09
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 

























Test dymny sprawdza log usługi log, aby upewnić się, że backend faktycznie wysłał informację o próbie i że usługa log odebrała oraz zapisała ją poprawnie. Sam endpoint /check mógłby zwrócić odpowiedź użytkownikowi nawet wtedy, gdy wysyłka do usługi log zawiedzie.
Weryfikacja: Wszystkie trzy elementy wymagane w tym punkcie zadania są wpisane w zadanie09.md


https://github.com/drakoanastasiya-ops/breach-checker/actions/runs/49917941581





Dlaczego tylko etykieta found, a nie hash_prefix: Etykieta hash_prefix mogłaby ułatwiać korelację zapytań i zawężanie przestrzeni prefiksów skrótów (kwestia prywatności/bezpieczeństwa), a ponadto w Prometheusie każda unikalna kombinacja etykiet tworzy osobny szereg czasowy — prefiks skrótu miałby bardzo dużą kardynalność i szybko napompowałby bazę metryk.

Co się dzieje z licznikiem po docker compose up -d --build log: Licznik zeruje się (wraca do 0), ponieważ prometheus-client trzyma wartości licznika w pamięci procesu Pythona wewnątrz kontenera, a przebudowanie/odtworzenie kontenera tworzy nowy proces bez poprzedniego stanu w pamięci.

Dlaczego test dymny sprawdza log usługi log: Pozwala upewnić się, że backend faktycznie wysłał żądanie do usługi log i że usługa log odebrała oraz poprawnie zapisała metadane próby, nawet jeśli sam endpoint /check odpowiedziałby poprawnie mimo błędu wysyłki do logów.

Cache w Redisie: Backend odpowiadał false, ponieważ wcześniejsze sprawdzenie zapisało w Redisie wynik negatywny ("0") z czasem życia CACHE_TTL (300 s), a aplikacja nie unieważniała wpisu przy dodaniu rekordu do bazy. Można to naprawić m.in. przez usunięcie/zaktualizowanie klucza w Redisie przy zapisie do bazy (inwalidacja cache) lub skrócenie TTL / cache'owanie tylko trafień bądź stosowanie krótkiego TTL dla wyników negatywnych. Gdyby w find_cached zabrakło except redis.RedisError:, zatrzymanie Redisa spowodowałoby zgłoszenie wyjątku przez cache.get(h) / cache.set(...) i błąd 500 na żądaniu /check zamiast fallbacku do bazy danych.











PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/check" `
>>   -ContentType "application/json" `
>>   -Body '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'

found
-----
False


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/check" `
>>   -ContentType "application/json" `
>>   -Body '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'

found
-----
False


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 241
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 1
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/check" `
>>   -ContentType "application/json" `
>>   -Body '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'

found
-----
 True


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose stop redis
[+] stop 1/1
 ✔ Container metody_wirt_lab-redis-1 Stopped                                    0.3s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/check" `
>>   -ContentType "application/json" `
>>   -Body '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'

found
-----
 True


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs --tail=20 backend
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:19:35] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.19.0.6 - - [16/Dec/2026 22:19:38] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:19:40] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:19:45] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:19:50] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:19:56] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:06] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:11] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.19.0.6 - - [16/Dec/2026 22:20:11] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:16] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:21] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:26] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:31] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:36] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.19.0.6 - - [16/Dec/2026 22:20:38] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:20:41] "GET /health HTTP/1.1" 200 -
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose start redis
[+] start 1/1
 ✔ Container metody_wirt_lab-redis-1 Started                                    0.2s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 






[+] up 3/3
 ✔ Image metody_wirt_lab-backend       Built                                    1.2s
 ✔ Container metody_wirt_lab-backend-1 Running                                  0.0s
 ✔ Container metody_wirt_lab-db-1      Healthy                                  0.5s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/check" `
>>   -ContentType "application/json" `
>>   -Body '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'

found
-----
 True


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec redis redis-cli KEYS '*'
1) "9e63848c7a10a9534f46271466e26b363c35e6904a3dede1986198a72e5cdde7"
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/check" `
>>   -ContentType "application/json" `
>>   -Body '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'

found
-----
 True


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs --tail=5 backend
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:32:40] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:32:45] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.19.0.6 - - [16/Dec/2026 22:32:46] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [16/Dec/2026 22:32:50] "GET /health HTTP/1.1" 200 -
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 