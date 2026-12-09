PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose up -d --scale backend=3
[+] up 5/5
 ✔ Container metody_wirt_lab-backend-1  Healthy                                                     6.7s
 ✔ Container metody_wirt_lab-db-1       Healthy                                                     0.7s
 ✔ Container metody_wirt_lab-frontend-1 Running                                                     0.0s
 ✔ Container metody_wirt_lab-backend-3  Healthy                                                     6.7s
 ✔ Container metody_wirt_lab-backend-2  Healthy                                                     6.7s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose ps
NAME                         IMAGE                      COMMAND                  SERVICE    CREATED              STATUS                        PORTS
metody_wirt_lab-backend-1    metody_wirt_lab-backend    "python app.py"          backend    About a minute ago   Up About a minute (healthy)   5000/tcp
metody_wirt_lab-backend-2    metody_wirt_lab-backend    "python app.py"          backend    10 seconds ago       Up 8 seconds (healthy)        5000/tcp
metody_wirt_lab-backend-3    metody_wirt_lab-backend    "python app.py"          backend    10 seconds ago       Up 8 seconds (healthy)        5000/tcp
metody_wirt_lab-db-1         postgres:16-alpine         "docker-entrypoint.s…"   db         About a minute ago   Up About a minute (healthy)   5432/tcp
metody_wirt_lab-frontend-1   metody_wirt_lab-frontend   "/docker-entrypoint.…"   frontend   About a minute ago   Up About a minute             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec frontend nslookup backend
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:

Non-authoritative answer:
Name:   backend
Address: 172.19.0.5
Name:   backend
Address: 172.19.0.3
Name:   backend
Address: 172.19.0.6

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 1..20 | ForEach-Object { '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-' }
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
{"found":false}
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs backend
backend-3  | W bazie jest 89 hashy
backend-3  |  * Serving Flask app 'app'
backend-3  |  * Debug mode: off
backend-3  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
backend-3  |  * Running on all addresses (0.0.0.0)
backend-3  |  * Running on http://127.0.0.1:5000
backend-3  |  * Running on http://172.19.0.5:5000
backend-3  | Press CTRL+C to quit
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:31] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:36] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:41] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:47] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:52] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:57] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:02] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:07] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:12] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:17] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:22] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:27] "GET /health HTTP/1.1" 200 -
backend-1  | W bazie jest 89 hashy
backend-1  |  * Serving Flask app 'app'
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:33] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:38] "GET /health HTTP/1.1" 200 -
backend-1  |  * Debug mode: off
backend-1  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
backend-1  |  * Running on all addresses (0.0.0.0)
backend-1  |  * Running on http://127.0.0.1:5000
backend-1  |  * Running on http://172.19.0.3:5000
backend-1  | Press CTRL+C to quit
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:06] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:43] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:48] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:53] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:58] "GET /health HTTP/1.1" 200 -
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:35:11] "POST /check HTTP/1.1" 200 -
backend-2  | W bazie jest 89 hashy
backend-2  |  * Serving Flask app 'app'
backend-2  |  * Debug mode: off
backend-2  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
backend-2  |  * Running on all addresses (0.0.0.0)
backend-2  |  * Running on http://127.0.0.1:5000
backend-2  |  * Running on http://172.19.0.6:5000
backend-2  | Press CTRL+C to quit
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:31] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:37] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:42] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:47] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:11] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:16] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:21] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:26] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:52] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:57] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:02] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:07] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:12] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:17] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:23] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:28] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:33] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:38] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:43] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:48] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:53] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:58] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:31] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:36] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:42] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:47] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:52] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:57] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:02] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:07] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:12] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:17] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:22] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:28] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:33] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:38] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:43] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:48] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:53] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:58] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:03] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:08] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:14] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:19] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:24] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:29] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:34] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:39] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:44] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:49] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:54] "GET /health HTTP/1.1" 200 -
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose restart frontend
[+] restart 0/1
 - Container metody_wirt_lab-frontend-1 Restarting                                                  0.6s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose logs backend             
backend-3  | W bazie jest 89 hashy                                                                      
backend-3  |  * Serving Flask app 'app'
backend-1  | W bazie jest 89 hashy
backend-1  |  * Serving Flask app 'app'
backend-1  |  * Debug mode: off
backend-3  |  * Debug mode: off
backend-1  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
backend-3  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
backend-3  |  * Running on all addresses (0.0.0.0)
backend-3  |  * Running on http://127.0.0.1:5000
backend-3  |  * Running on http://172.19.0.5:5000
backend-1  |  * Running on all addresses (0.0.0.0)
backend-1  |  * Running on http://127.0.0.1:5000
backend-1  |  * Running on http://172.19.0.3:5000
backend-1  | Press CTRL+C to quit
backend-3  | Press CTRL+C to quit
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:06] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:35:11] "POST /check HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:31] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:36] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:41] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:47] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:52] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:36:57] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:02] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:07] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:12] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:17] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:22] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:27] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:33] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:38] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:43] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:48] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:53] "GET /health HTTP/1.1" 200 -
backend-2  | W bazie jest 89 hashy
backend-2  |  * Serving Flask app 'app'
backend-2  |  * Debug mode: off
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:11] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:16] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:21] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:26] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:31] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:36] "GET /health HTTP/1.1" 200 -
backend-2  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
backend-2  |  * Running on all addresses (0.0.0.0)
backend-2  |  * Running on http://127.0.0.1:5000
backend-2  |  * Running on http://172.19.0.6:5000
backend-2  | Press CTRL+C to quit
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:31] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:37] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:42] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:47] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:52] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:36:57] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:02] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:07] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:12] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:17] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:23] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:28] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:33] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:38] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:43] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:48] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:53] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:37:58] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:03] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:08] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:14] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:19] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:24] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:29] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:34] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:39] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:44] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:42] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:37:58] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:03] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:08] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:13] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:19] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:49] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:47] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:52] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:38:54] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:00] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:05] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:10] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:15] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:20] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:25] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:30] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:35:57] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:02] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:07] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:12] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:17] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:22] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:28] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:33] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:38] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:43] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:48] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:53] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:24] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:29] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:34] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:39] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:44] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:49] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:54] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:38:59] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:04] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:10] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:15] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:20] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:25] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:35] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:40] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:46] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:51] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:39:56] "GET /health HTTP/1.1" 200 -
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:01] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:30] "GET /health HTTP/1.1" 200 -
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:35] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:40] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:45] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:51] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:39:56] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:01] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:06] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:11] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:16] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:21] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:26] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:32] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:37] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:42] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:47] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:52] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:40:57] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:41:02] "GET /health HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:41:07] "GET /health HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -
backend-3  | 127.0.0.1 - - [19/Nov/2026 07:41:13] "GET /health HTTP/1.1" 200 -
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:06] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:11] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:16] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:21] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:26] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:32] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:37] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:42] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:36:58] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:03] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:08] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:14] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:19] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:24] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:29] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:34] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:39] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:44] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:49] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:37:54] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:00] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:05] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:10] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:47] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:15] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:20] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:25] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:30] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:35] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:40] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:46] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:52] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:40:57] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:41:02] "GET /health HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:41:07] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:51] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:38:56] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:06] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:11] "GET /health HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:16] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:21] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:26] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:31] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:37] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:42] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:47] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:52] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:39:57] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:02] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:07] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:12] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:17] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:23] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:28] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:33] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:38] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:43] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:48] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:53] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:40:58] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:41:03] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:41:09] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 07:41:14] "GET /health HTTP/1.1" 200 -
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:10] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -
backend-2  | 127.0.0.1 - - [19/Nov/2026 07:41:13] "GET /health HTTP/1.1" 200 -







.............................................................................



backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:54] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:36:55] "POST /check HTTP/1.1" 200 -


......................................................................................


backend-2  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -



backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -



backend-3  | 172.19.0.4 - - [19/Nov/2026 07:43:00] "POST /check HTTP/1.1" 200 -
backend-3  | 172.19.0.4 - - [19/Nov/2026 07:41:11] "POST /check HTTP/1.1" 200 -



































.....................................................
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose up -d --build
[+] up 13/13
 ✔ Image postgres:16-alpine Pulled                                                  43.6s
[+] Building 8.2s (21/21) FINISHED                                                       
 => [internal] load local bake definitions                                          0.0s
 => => reading from stdin 1.16kB                                                    0.0s
 => [frontend internal] load build definition from Dockerfile                       0.1s
 => => transferring dockerfile: 229B                                                0.0s
 => [backend internal] load build definition from Dockerfile                        0.0s
 => => transferring dockerfile: 367B                                                0.0s
 => [backend internal] load metadata for docker.io/library/python:3.12-slim         4.9s
 => [frontend internal] load metadata for docker.io/library/nginx:alpine            4.9s
 => [frontend internal] load .dockerignore                                          0.0s
 => => transferring context: 68B                                                    0.0s
 => [backend internal] load .dockerignore                                           0.0s
 => => transferring context: 81B                                                    0.0s
 => [frontend 1/3] FROM docker.io/library/nginx:alpine@sha256:0563c36f94a6d3ec3584  0.1s
 => => resolve docker.io/library/nginx:alpine@sha256:0563c36f94a6d3ec3584161b77859  0.1s
 => [frontend internal] load build context                                          0.0s
 => => transferring context: 120B                                                   0.0s
 => [backend 1/5] FROM docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d542d503  0.1s
 => => resolve docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d542d5039cffb818  0.0s
 => [backend internal] load build context                                           0.0s
 => => transferring context: 63B                                                    0.0s
 => CACHED [frontend 2/3] COPY index.html style.css script.js /usr/share/nginx/htm  0.0s
 => CACHED [frontend 3/3] COPY nginx.conf /etc/nginx/conf.d/default.conf            0.0s
 => [frontend] exporting to image                                                   1.0s
 => => exporting layers                                                             0.0s
 => => exporting manifest sha256:56fbbea494adade4fa2d1871ffd40fd25f47fd1be64141d48  0.0s
 => => exporting config sha256:2de625971e96d298047f17b987077f82ec985cea44a7585586b  0.0s
 => => exporting attestation manifest sha256:d54fd86d7e328d074c7c0cab03ac65a3dc3b7  0.0s
 => => exporting manifest list sha256:8b80ccb8fac9996782f31a4d5f0286f0165a4713ea84  0.0s
 => => naming to docker.io/library/metody_wirt_lab-frontend:latest                  0.0s
 => => unpacking to docker.io/library/metody_wirt_lab-frontend:latest               0.8s
 => CACHED [backend 2/5] WORKDIR /app                                               0.0s
 => CACHED [backend 3/5] COPY requirements.txt .                                    0.0s
 => CACHED [backend 4/5] RUN pip install --no-cache-dir -r requirements.txt         0.0s
 => CACHED [backend 5/5] COPY app.py .                                              0.0s
 => [backend] exporting to image                                                    2.4s
 => => exporting layers                                                             0.0s
 => => exporting manifest sha256:ab3ab8b07cd08f0fe2615653b8c4531a8994ccc05acfd51c4  0.0s
 => => exporting config sha256:ebd34281a5186113ef602131041da04658fd7dd98c08b3183b8  0.0s
 => => exporting attestation manifest sha256:c159742673b468c174b5d1cc4617d456be281  0.0s
 => => exporting manifest list sha256:64c5ba2331a9aee4b45ec45f6c9a970895fb8d15ed6c  0.0s
 => => naming to docker.io/library/metody_wirt_lab-backend:latest                   0.0s
 => => unpacking to docker.io/library/metody_wirt_lab-backend:latest                2.2s
 => [frontend] resolving provenance for metadata file                               0.0s
 => [backend] resolving provenance for metadata file                                0.0s
[+] up 19/19
 ✔ Image postgres:16-alpine             Pulled                                      43.6s
 ✔ Image metody_wirt_lab-backend        Built                                        8.5s
 ✔ Image metody_wirt_lab-frontend       Built                                        8.5s
 ✔ Network metody_wirt_lab_default      Created                                      0.1s
 ✔ Container metody_wirt_lab-db-1       Healthy                                      6.8s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                     11.9s
 ✔ Container metody_wirt_lab-frontend-1 Started                                     12.2s



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose ps
NAME                         IMAGE                      COMMAND                  SERVICE    CREATED          STATUS                    PORTS
metody_wirt_lab-backend-1    metody_wirt_lab-backend    "python app.py"          backend    16 seconds ago   Up 10 seconds (healthy)   5000/tcp
metody_wirt_lab-db-1         postgres:16-alpine         "docker-entrypoint.s…"   db         17 seconds ago   Up 15 seconds (healthy)   5432/tcp
metody_wirt_lab-frontend-1   metody_wirt_lab-frontend   "/docker-entrypoint.…"   frontend   16 seconds ago   Up 4 seconds              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp




















PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
>> 
INSERT 0 1
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}




PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose down
[+] down 4/4
 ✔ Container metody_wirt_lab-frontend-1 Removed                                                     0.5s
 ✔ Container metody_wirt_lab-backend-1  Removed                                                     3.3s
 ✔ Container metody_wirt_lab-db-1       Removed                                                     0.3s
 ✔ Network metody_wirt_lab_default      Removed                                                     0.3s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose up -d
[+] up 4/4
 ✔ Network metody_wirt_lab_default      Created                                                     0.1s
 ✔ Container metody_wirt_lab-db-1       Healthy                                                     6.2s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                                    11.8s
 ✔ Container metody_wirt_lab-frontend-1 Started                                                    11.9s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'



{"found":true}


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose down -v
[+] down 5/5
 ✔ Container metody_wirt_lab-frontend-1 Removed                                                     0.4s
 ✔ Container metody_wirt_lab-backend-1  Removed                                                     3.3s
 ✔ Container metody_wirt_lab-db-1       Removed                                                     0.3s
 ✔ Volume metody_wirt_lab_pgdata        Removed                                                     0.0s
 ✔ Network metody_wirt_lab_default      Removed                                                     0.3s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose up -d
[+] up 5/5
 ✔ Network metody_wirt_lab_default      Created                                                     0.0s
 ✔ Volume metody_wirt_lab_pgdata        Created                                                     0.0s
 ✔ Container metody_wirt_lab-db-1       Healthy                                                     6.1s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                                    11.8s
 ✔ Container metody_wirt_lab-frontend-1 Started                                                    11.9s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'




{"found":false}
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 