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