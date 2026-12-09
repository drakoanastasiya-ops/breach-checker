1.

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend pytest -v
================================= test session starts ==================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                                      

tests/test_check.py::test_leaked_hash_is_found PASSED                            [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                       [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                              [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                  [ 50%]
tests/test_check.py::test_uppercase_hash_is_found PASSED                         [ 62%]
tests/test_check.py::test_short_hash_is_rejected PASSED                          [ 75%]
tests/test_check.py::test_non_hex_40_char_hash_is_rejected PASSED                [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                       [100%]

================================== 8 passed in 0.21s ===================================
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 



.................................................................

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend pytest -v
================================= test session starts ==================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                                      

tests/test_check.py::test_leaked_hash_is_found PASSED                            [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                       [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                              [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                  [ 50%]
tests/test_check.py::test_uppercase_hash_is_found FAILED                         [ 62%]
tests/test_check.py::test_short_hash_is_rejected PASSED                          [ 75%]
tests/test_check.py::test_non_hex_40_char_hash_is_rejected PASSED                [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                       [100%]

======================================= FAILURES =======================================
_____________________________ test_uppercase_hash_is_found _____________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:28: AssertionError
=============================== short test summary info ================================
FAILED tests/test_check.py::test_uppercase_hash_is_found - assert 400 == 200
============================= 1 failed, 7 passed in 0.30s ==============================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 




2.

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
HTTP 500



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs --tail 20 backend
backend-1  | psycopg2.OperationalError: could not translate host name "db" to address: No address associated with hostname
backend-1  | 
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:24:32] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:24:40] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:24:48] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:24:56] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:04] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:12] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:21] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:29] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:37] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:45] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:25:53] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:01] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:09] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:17] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:25] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:33] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:41] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:49] "GET /health HTTP/1.1" 503 -






PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose ps -a
NAME                         IMAGE                      COMMAND                  SERVICE    CREATED         STATUS                     PORTS
metody_wirt_lab-backend-1    metody_wirt_lab-backend    "flask --app app run…"   backend    9 minutes ago   Exited (1) 3 seconds ago   
metody_wirt_lab-db-1         postgres:16-alpine         "docker-entrypoint.s…"   db         9 minutes ago   Exited (0) 3 minutes ago   
metody_wirt_lab-frontend-1   metody_wirt_lab-frontend   "/docker-entrypoint.…"   frontend   9 minutes ago   Up 9 minutes               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 




PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' metody_wirt_lab-backend-1
exited 1
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 


Krok 4:
Status: 
06dee8fa0c4c   0b1be7523e60           "flask --app app run…"   2 minutes ago   Up About a minute (healthy)   5000/tcp                                  metody_wirt_lab-backend-1

CPU: 
CONTAINER ID   NAME                         CPU %     MEM USAGE / LIMIT    MEM %     NET I/O           BLOCK I/O       PIDS
f63830255045   metody_wirt_lab-frontend-1   0.00%     13.05MiB / 7.61GiB   0.17%     6.29kB / 7.48kB   0B / 8.19kB     17
06dee8fa0c4c   metody_wirt_lab-backend-1    0.40%     47.87MiB / 7.61GiB   0.61%     10.2kB / 5.79kB   0B / 365kB      6
c7a60cc72411   metody_wirt_lab-db-1         0.00%     25.25MiB / 7.61GiB   0.32%     6.47kB / 6.09kB   0B / 225kB      11
880ebb85d7d9   kind-control-plane           35.57%    921.5MiB / 7.61GiB   11.83%    8.32kB / 5.69kB   736MB / 171MB   444

logi: 
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:55:20] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:55:25] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:55:30] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=7c4a8...
backend-1  | check: hash=7c4a8...
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:55:36] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=7c4a8...
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:55:41] "GET /health HTTP/1.1" 200 -

co dostał klient: Nic






Zadanie 2:
Status: Exited (1)
CPU:

 CONTAINER ID   NAME                         CPU %     MEM USAGE / LIMIT    MEM %     NET I/O           BLOCK I/O       PIDS
00501ec216b0   metody_wirt_lab-frontend-1   0.00%     12.94MiB / 7.61GiB   0.17%     40.2kB / 38.8kB   0B / 8.19kB     17
880ebb85d7d9   kind-control-plane           18.97%    930.9MiB / 7.61GiB   11.95%    8.11kB / 5.69kB   735MB / 120MB   444




logi: backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:25] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:33] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:41] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [26/Nov/2026 07:26:49] "GET /health HTTP/1.1" 503 -
co dostał klient: blad.html













3.

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> curl.exe http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}


......................................................................

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> curl.exe -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.9
Date: Thu, 26 Nov 2026 08:15:46 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive


























server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}



FROM nginx:alpine
LABEL autor="Anastasiya Drako" data="2026-11-05"
COPY index.html style.css script.js /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> curl.exe -s http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 














PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose up -d
[+] up 3/3
 ✔ Container metody_wirt_lab-db-1       Healthy                                     1.1s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                     1.6s
 ✔ Container metody_wirt_lab-frontend-1 Started                                     1.8s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 

server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose up -d
[+] up 3/3
 ✔ Container metody_wirt_lab-db-1       Healthy                                     1.1s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                     1.6s
 ✔ Container metody_wirt_lab-frontend-1 Started                                     1.8s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose restart frontend
[+] restart 0/1
 - Container metody_wirt_lab-frontend-1 Restarting                                  2.2s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 



server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}



FROM nginx:alpine
LABEL autor="Anastasiya Drako" data="2026-11-05"
COPY index.html style.css script.js /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> curl.exe -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.9
Date: Wed, 25 Nov 2026 20:22:56 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 



















   Debug this Compose error with Gordon → docker ai "help me fidocker compose logs --tail 20 backendd800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 
backend-1  |     response = self.handle_exception(e)
backend-1  |                ^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 1511, in wsgi_app
backend-1  |     response = self.full_dispatch_request()
backend-1  |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 919, in full_dispatch_request
backend-1  |     rv = self.handle_user_exception(e)
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 917, in full_dispatch_request
backend-1  |     rv = self.dispatch_request()
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 902, in dispatch_request
backend-1  |     return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/app/app.py", line 46, in check
backend-1  |     cur.execute("SELECT EXISTS (SELECT 1 FROM leaked_hashes WHERE hash = %s)", (h,))
backend-1  | psycopg2.errors.QueryCanceled: canceling statement due to statement timeout
backend-1  | 
backend-1  | 127.0.0.1 - - [25/Nov/2026 20:32:10] "GET /health HTTP/1.1" 503 -
backend-1  | 127.0.0.1 - - [25/Nov/2026 20:32:18] "GET /health HTTP/1.1" 503 -
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose ps
NAME                         IMAGE                      COMMAND                  SERVICE    CREATED          STATUS                    PORTS
metody_wirt_lab-backend-1    metody_wirt_lab-backend    "flask --app app run…"   backend    2 hours ago      Up 28 minutes (healthy)   5000/tcp
metody_wirt_lab-db-1         postgres:16-alpine         "docker-entrypoint.s…"   db         2 hours ago      Up 28 minutes (healthy)   5432/tcp
metody_wirt_lab-frontend-1   metody_wirt_lab-frontend   "/docker-entrypoint.…"   frontend   13 minutes ago   Up 11 minutes             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker stats --no-stream

CONTAINER ID   NAME                         CPU %     MEM USAGE / LIMIT    MEM %     NET I/O           BLOCK I/O        PIDS
3d47239a655b   metody_wirt_lab-frontend-1   0.00%     12.96MiB / 7.61GiB   0.17%     18.6kB / 17.6kB   0B / 4.1kB       17
56a4927e110d   metody_wirt_lab-backend-1    0.19%     46.59MiB / 7.61GiB   0.60%     44.9kB / 50.2kB   0B / 0B          3
f6ed969d6efc   metody_wirt_lab-db-1         0.00%     22.56MiB / 7.61GiB   0.29%     36.1kB / 40.8kB   8.19kB / 623kB   8
880ebb85d7d9   kind-control-plane           14.98%    898.8MiB / 7.61GiB   11.53%    8.4kB / 6.38kB    723MB / 264MB    439
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose top backend
SERVICE  #   UID   PID    PPID   C   STIME  TTY  TIME      CMD
backend  1   root  51667  51643  0   20:04  ?    00:00:00  /usr/local/bin/python3.12 /usr/local/bin/flask --app app run --host=0.0.0.0 --port=5000 --debug
backend  1   root  72776  51667  0   20:30  ?    00:00:00  /usr/local/bin/python3.12 /usr/local/bin/flask --app app run --host=0.0.0.0 --port=5000 --debug
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec db psql -U breach -d breachdb -c "SELECT pid, state, wait_event_type, left(query, 50) AS query FROM pg_stat_activity WHERE datname = 'breachdb';"
 pid  |        state        | wait_event_type |                       query                        
------+---------------------+-----------------+----------------------------------------------------
 2439 | idle in transaction | Client          | LOCK TABLE leaked_hashes;
 2599 | active              |                 | SELECT pid, state, wait_event_type, left(query, 50
(2 rows)

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 





PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs --tail 20 backend
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 1514, in wsgi_app
backend-1  |     response = self.handle_exception(e)
backend-1  |                ^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 1511, in wsgi_app
backend-1  |     response = self.full_dispatch_request()
backend-1  |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 919, in full_dispatch_request
backend-1  |     rv = self.handle_user_exception(e)
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 917, in full_dispatch_request
backend-1  |     rv = self.dispatch_request()
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 902, in dispatch_request
backend-1  |     return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/app/app.py", line 48, in check
backend-1  |     cur.execute("SELECT EXISTS (SELECT 1 FROM leaked_hashes WHERE hash = %s)", (h,))
backend-1  | psycopg2.errors.QueryCanceled: canceling statement due to statement timeout
backend-1  | 
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose ps
NAME                         IMAGE                      COMMAND                  SERVICE    CREATED         STATUS                     PORTS
metody_wirt_lab-backend-1    metody_wirt_lab-backend    "flask --app app run…"   backend    6 minutes ago   Up 6 minutes (unhealthy)   5000/tcp
metody_wirt_lab-db-1         postgres:16-alpine         "docker-entrypoint.s…"   db         6 minutes ago   Up 6 minutes (healthy)     5432/tcp
metody_wirt_lab-frontend-1   metody_wirt_lab-frontend   "/docker-entrypoint.…"   frontend   3 minutes ago   Up 3 minutes               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker stats --no-stream
CONTAINER ID   NAME                         CPU %     MEM USAGE / LIMIT    MEM %     NET I/O           BLOCK I/O       PIDS
23e68d1408d5   metody_wirt_lab-frontend-1   0.00%     12.98MiB / 7.61GiB   0.17%     37.5kB / 34.3kB   0B / 8.19kB     17
2b0775b76d91   metody_wirt_lab-backend-1    0.18%     47.92MiB / 7.61GiB   0.61%     115kB / 124kB     0B / 365kB      3
b04d0b3011d8   metody_wirt_lab-db-1         1.50%     25.41MiB / 7.61GiB   0.33%     96.4kB / 111kB    0B / 229kB      14
880ebb85d7d9   kind-control-plane           10.72%    919MiB / 7.61GiB     11.79%    8.39kB / 5.76kB   736MB / 220MB   445
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose top backend
SERVICE  #   UID   PID    PPID   C   STIME  TTY  TIME      CMD
backend  1   root  49404  49380  0   08:13  ?    00:00:00  /usr/local/bin/python3.12 /usr/local/bin/flask --app app run --host=0.0.0.0 --port=5000 --debug
backend  1   root  49430  49404  0   08:13  ?    00:00:01  /usr/local/bin/python3.12 /usr/local/bin/flask --app app run --host=0.0.0.0 --port=5000 --debug
backend  1   root  54659  49380  3   08:19  ?    00:00:00  python -c import urllib.request; urllib.request.urlopen('http://localhost:5000/health')
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs --tail 20 backend
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 1514, in wsgi_app
backend-1  |     response = self.handle_exception(e)
backend-1  |                ^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 1511, in wsgi_app
backend-1  |     response = self.full_dispatch_request()
backend-1  |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 919, in full_dispatch_request
backend-1  |     rv = self.handle_user_exception(e)
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 917, in full_dispatch_request
backend-1  |     rv = self.dispatch_request()
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 902, in dispatch_request
backend-1  |     return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/app/app.py", line 48, in check
backend-1  |     cur.execute("SELECT EXISTS (SELECT 1 FROM leaked_hashes WHERE hash = %s)", (h,))
backend-1  | psycopg2.errors.QueryCanceled: canceling statement due to statement timeout
backend-1  | 
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 


