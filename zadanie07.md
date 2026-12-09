PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Select-String -Path "$env:TEMP\trivy-lab07\*.txt" -Pattern "^Total:"

C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_dev_all.txt:44:Tota
l: 54 (HIGH: 54, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_dev_fixed.txt:44:To
tal: 1 (HIGH: 1, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_prod_all.txt:36:Tot
al: 54 (HIGH: 54, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_prod_fixed.txt:36:T
otal: 1 (HIGH: 1, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_prod_all.txt:16:To
tal: 13 (HIGH: 13, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_prod_fixed.txt:16:
Total: 13 (HIGH: 13, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_przed_all.txt:16:T
otal: 14 (HIGH: 14, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_przed_fixed.txt:16
:Total: 14 (HIGH: 14, CRITICAL: 0)


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker images --format "table {{.Repository}}:{{.Tag}}\t{{.Size}}" | Select-String "breach-checker-"

breach-checker-frontend:prod                       102MB
breach-checker-backend:prod                        211MB
breach-checker-frontend:przed                      93.7MB
breach-checker-backend:dev                         227MB














backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']



## Ćwiczenie 2 — Utwardzenie kontenera w działaniu

Ostatnia linia błędu z logów `backend` przed dodaniem `tmpfs`:

```text
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose -f docker-compose.yml exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose -f docker-compose.yml exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000



[+] up 5/5
 ✔ Image metody_wirt_lab-frontend       Built                                       2.1s
 ✔ Image metody_wirt_lab-backend        Built                                       2.1s
 ✔ Container metody_wirt_lab-db-1       Healthy                                     1.7s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                     7.4s
 ✔ Container metody_wirt_lab-frontend-1 Started                                     7.0s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend pytest
================================= test session starts ==================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                      

tests/test_check.py ........                                                     [100%]

================================== 8 passed in 0.15s ===================================
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose -f docker-compose.yml exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose -f docker-compose.yml exec backend touch /tmp/test
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose -f docker-compose.yml exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000


Opcja read_only: true montuje główny system plików kontenera tylko do odczytu (co chroni pliki binarne i konfigurację przed modyfikacją przy przejęciu procesu, a podmontowany bind mount / tmpfs nadal działa), cap_drop: - ALL odbiera uprawnienia jądra (capabilities) procesom w kontenerze, a security_opt: - no-new-privileges:true blokuje eskalację uprawnień m.in. przez setuid/setgid. Różnica między read_only a USER appuser polega na tym, że USER appuser ogranicza uprawnienia konkretnego użytkownika w systemie plików, natomiast read_only: true wymusza tryb tylko do odczytu na poziomie montowania całego głównego systemu plików (nawet dla procesów, które miałyby wyższe uprawnienia).






















PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> $labDir = "$env:USERPROFILE\nw-kurs\lab07-sekret"
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> New-Item -ItemType Directory -Force -Path $labDir | Out-Null
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Set-Location $labDir
PS C:\Users\ad800\nw-kurs\lab07-sekret> @'
>> FROM alpine:3.22
>> ARG API_KEY
>> RUN test -n "$API_KEY" && echo "pobrano zaleznosci"
>> '@ | Set-Content -Encoding utf8 Dockerfile
PS C:\Users\ad800\nw-kurs\lab07-sekret> 
PS C:\Users\ad800\nw-kurs\lab07-sekret> docker build -t sekret-demo:arg --build-arg API_KEY=tajny-klucz-123 .
[+] Building 3.5s (6/6) FINISHED                        docker:desktop-linux
 => [internal] load build definition from Dockerfile                    0.0s
 => => transferring dockerfile: 122B                                    0.0s
 => [internal] load metadata for docker.io/library/alpine:3.22          2.1s
 => [internal] load .dockerignore                                       0.0s
 => => transferring context: 2B                                         0.0s
 => [1/2] FROM docker.io/library/alpine:3.22@sha256:49340b346798875b55  0.2s
 => => resolve docker.io/library/alpine:3.22@sha256:49340b346798875b55  0.0s
 => => extracting sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd4713  0.2s
 => [2/2] RUN test -n "tajny-klucz-123" && echo "pobrano zaleznosci"    0.6s
 => exporting to image                                                  0.3s
 => => exporting layers                                                 0.1s
 => => exporting manifest sha256:5716664034dffb8c5f9ec876c238b47c94940  0.0s
 => => exporting config sha256:3e57c29fd2f34917df68a9fe152126c44528cc2  0.0s
 => => exporting attestation manifest sha256:cbd4b18f41c9192506c07ac78  0.0s
 => => exporting manifest list sha256:e2d1c28243cc9125fdde1eee30adeb16  0.0s
 => => naming to docker.io/library/sekret-demo:arg                      0.0s
 => => unpacking to docker.io/library/sekret-demo:arg                   0.0s

 1 warning found (use docker --debug to expand):
 - SecretsUsedInArgOrEnv: Do not use ARG or ENV instructions for sensitive data (ARG "API_KEY") (line 2)

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/y6lxgd58a4aox6q6dhsqo95ft
PS C:\Users\ad800\nw-kurs\lab07-sekret> docker history --no-trunc --format "{{.ID}} | {{.Size}} | {{.CreatedBy}}" sekret-demo:arg
sha256:e2d1c28243cc9125fdde1eee30adeb163aa856b3d33e4fe9f28faa812f895896 | 4.1kB | RUN |1 API_KEY=tajny-klucz-123 /bin/sh -c test -n "$API_KEY" && echo "pobrano zaleznosci" # buildkit
<missing> | 0B | ARG API_KEY=tajny-klucz-123
<missing> | 0B | CMD ["/bin/sh"]
<missing> | 8.97MB | ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
PS C:\Users\ad800\nw-kurs\lab07-sekret> 















PS C:\Users\ad800\nw-kurs\lab07-sekret> "tajny-klucz-123" | Set-Content -Encoding utf8 -NoNewline klucz.txt
PS C:\Users\ad800\nw-kurs\lab07-sekret> 
PS C:\Users\ad800\nw-kurs\lab07-sekret> @'
>> FROM alpine:3.22
>> RUN --mount=type=secret,id=api_key \
>>     test -s /run/secrets/api_key && echo "sekret dostepny tylko w trakcie RUN"
>> '@ | Set-Content -Encoding utf8 Dockerfile.secret
PS C:\Users\ad800\nw-kurs\lab07-sekret> 
PS C:\Users\ad800\nw-kurs\lab07-sekret> docker build -t sekret-demo:secret --secret id=api_key,src=klucz.txt -f Dockerfile.secret .
[+] Building 1.4s (6/6) FINISHED                        docker:desktop-linux
 => [internal] load build definition from Dockerfile.secret             0.0s
 => => transferring dockerfile: 183B                                    0.0s
 => [internal] load metadata for docker.io/library/alpine:3.22          0.5s
 => [internal] load .dockerignore                                       0.0s
 => => transferring context: 2B                                         0.0s
 => CACHED [stage-0 1/2] FROM docker.io/library/alpine:3.22@sha256:493  0.0s
 => => resolve docker.io/library/alpine:3.22@sha256:49340b346798875b55  0.0s
 => [stage-0 2/2] RUN --mount=type=secret,id=api_key     test -s /run/  0.3s
 => exporting to image                                                  0.3s
 => => exporting layers                                                 0.1s
 => => exporting manifest sha256:d30bbd8ae10b67bde8af1c24bd2f6e2ab7b25  0.0s
 => => exporting config sha256:50cc09b0c007d4c9e07ac1edc5beb355803ed88  0.0s
 => => exporting attestation manifest sha256:352bb689a40d08ba7199763b0  0.0s
 => => exporting manifest list sha256:3f825699b188d8f8c271b8195fa8278a  0.0s
 => => naming to docker.io/library/sekret-demo:secret                   0.0s
 => => unpacking to docker.io/library/sekret-demo:secret                0.0s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/udk0yl1moajrlye561gzc5e2h
PS C:\Users\ad800\nw-kurs\lab07-sekret> docker history --no-trunc --format "{{.ID}} | {{.Size}} | {{.CreatedBy}}" sekret-demo:secret
sha256:3f825699b188d8f8c271b8195fa8278a880acfd1b0afbf7e7d4e39f3759eda2e | 4.1kB | RUN /bin/sh -c test -s /run/secrets/api_key && echo "sekret dostepny tylko w trakcie RUN" # buildkit
<missing> | 0B | CMD ["/bin/sh"]
<missing> | 8.97MB | ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
PS C:\Users\ad800\nw-kurs\lab07-sekret> docker run --rm sekret-demo:secret ls -la /run/secrets
ls: /run/secrets: No such file or directory

What's next:
    Debug this container error with Gordon → docker ai "help me fix this container error"
PS C:\Users\ad800\nw-kurs\lab07-sekret> 




















PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker build -t sekret-demo:plik -f C:\Users\ad800\nw-kurs\lab07-sekret\Dockerfile.plik C:\Users\ad800\nw-kurs\lab07-sekret
[+] Building 1.1s (9/9) FINISHED                   docker:desktop-linux
 => [internal] load build definition from Dockerfile.plik          0.0s
 => => transferring dockerfile: 160B                               0.0s
 => [internal] load metadata for docker.io/library/alpine:3.22     0.8s
 => [internal] load .dockerignore                                  0.0s
 => => transferring context: 2B                                    0.0s
 => [internal] load build context                                  0.0s
 => => transferring context: 30B                                   0.0s
 => [1/4] FROM docker.io/library/alpine:3.22@sha256:49340b3467988  0.0s
 => => resolve docker.io/library/alpine:3.22@sha256:49340b3467988  0.0s
 => CACHED [2/4] COPY klucz.txt /tmp/klucz.txt                     0.0s
 => CACHED [3/4] RUN test -s /tmp/klucz.txt && echo "plik ok"      0.0s
 => CACHED [4/4] RUN rm /tmp/klucz.txt                             0.0s
 => exporting to image                                             0.1s
 => => exporting layers                                            0.0s
 => => exporting manifest sha256:5cdd06f34630e5deadc4e4a758fee118  0.0s
 => => exporting config sha256:2798f955851a88bfac0797c8a1b84d0e74  0.0s
 => => exporting attestation manifest sha256:a123b29ea08528f29138  0.0s
 => => exporting manifest list sha256:594e906de43c62a6e5f5ca03abd  0.0s
 => => naming to docker.io/library/sekret-demo:plik                0.0s
 => => unpacking to docker.io/library/sekret-demo:plik             0.0s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/phnwg07xgmiityaqytvp8hqzg
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 




///////////////////////////////////////////////////////
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker build -t sekret-demo:plik -f C:\Users\ad800\nw-kurs\lab07-sekret\Dockerfile.plik C:\Users\ad800\nw-kurs\lab07-sekret
[+] Building 1.1s (9/9) FINISHED                   docker:desktop-linux
 => [internal] load build definition from Dockerfile.plik          0.0s
 => => transferring dockerfile: 160B                               0.0s
 => [internal] load metadata for docker.io/library/alpine:3.22     0.8s
 => [internal] load .dockerignore                                  0.0s
 => => transferring context: 2B                                    0.0s
 => [internal] load build context                                  0.0s
 => => transferring context: 30B                                   0.0s
 => [1/4] FROM docker.io/library/alpine:3.22@sha256:49340b3467988  0.0s
 => => resolve docker.io/library/alpine:3.22@sha256:49340b3467988  0.0s
 => CACHED [2/4] COPY klucz.txt /tmp/klucz.txt                     0.0s
 => CACHED [3/4] RUN test -s /tmp/klucz.txt && echo "plik ok"      0.0s
 => CACHED [4/4] RUN rm /tmp/klucz.txt                             0.0s
 => exporting to image                                             0.1s
 => => exporting layers                                            0.0s
 => => exporting manifest sha256:5cdd06f34630e5deadc4e4a758fee118  0.0s
 => => exporting config sha256:2798f955851a88bfac0797c8a1b84d0e74  0.0s
 => => exporting attestation manifest sha256:a123b29ea08528f29138  0.0s
 => => exporting manifest list sha256:594e906de43c62a6e5f5ca03abd  0.0s
 => => naming to docker.io/library/sekret-demo:plik                0.0s
 => => unpacking to docker.io/library/sekret-demo:plik             0.0s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/phnwg07xgmiityaqytvp8hqzg
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> cd ..
PS C:\Users\ad800\OneDrive\Documents\wirtualiz> cd .\nw-kurs\
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs> cd .\lab07-sekret\
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> docker run --rm sekret-demo:plik ls /tmp
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> docker history sekret-demo:plik
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
594e906de43c   6 minutes ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      6 minutes ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      6 minutes ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago     CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago     ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> docker save -o obraz.tar sekret-demo:plik
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> mkdir obraz; tar -xf obraz.tar -C obraz


    Directory: 
    C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret


Mode                 LastWriteTime         Length Name                 
----                 -------------         ------ ----                 
d-----        02/12/2026     22:03                obraz                


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> Get-ChildItem obraz/blobs/sha256 | Where-Object { tar -tf $_.FullName 2>$null | Select-String '^tmp/klucz.txt$' } | ForEach-Object { tar -xOf $_.FullName tmp/klucz.txt }
´╗┐tajny-klucz-anastasiya
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> 



................................................
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> docker history sekret-demo:plik
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
594e906de43c   6 minutes ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      6 minutes ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      6 minutes ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago     CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago     ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0














PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> Get-ChildItem obraz/blobs/sha256 | Where-Object { tar -tf $_.FullName 2>$null | Select-String '^tmp/klucz.txt$' } | ForEach-Object { tar -xOf $_.FullName tmp/klucz.txt }
´╗┐tajny-klucz-anastasiya










































PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker images --format "table {{.Repository}}:{{.Tag}}\t{{.Size}}" | Select-String "breach-checker-backend"

breach-checker-backend:distroless                  112MB
breach-checker-backend:prod                        211MB
breach-checker-backend:dev                         227MB


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-backend:distroless
2026-12-02T22:33:06+01:00       INFO    [vuln] Vulnerability scanning is enabled
2026-12-02T22:33:06+01:00       INFO    [secret] Secret scanning is enabled
2026-12-02T22:33:06+01:00       INFO    [secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-02T22:33:06+01:00       INFO    [secret] Please see https://trivy.dev/docs/v0.77/guide/scanner/secret#recommendation for faster secret detection
2026-12-02T22:33:12+01:00       INFO    [python] Licenses acquired from one or more METADATA files may be subject to additional terms. Use `--debug` flag to see all affected packages.
2026-12-02T22:33:13+01:00       INFO    Detected OS     family="debian" version="13.8"
2026-12-02T22:33:13+01:00       INFO    [debian] Detecting vulnerabilities... os_version="13" pkg_num=38
2026-12-02T22:33:13+01:00       INFO    Number of language-specific files     num=1
2026-12-02T22:33:13+01:00       INFO    [python-pkg] Detecting vulnerabilities...
2026-12-02T22:33:13+01:00       WARN    Using severities from other vendors for some vulnerabilities. Read https://trivy.dev/docs/v0.77/guide/scanner/vulnerability#severity-selection for details.

Report Summary

┌─────────────────────────────────────────────────┬────────────┬─────────────────┬─────────┐
│                     Target                      │    Type    │ Vulnerabilities │ Secrets │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ breach-checker-backend:distroless (debian 13.8) │   debian   │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/blinker-1.9.0.dist-info/METADATA           │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/click-8.5.1.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/flask-3.1.2.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/gunicorn-26.2.0.dist-info/METADATA         │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/itsdangerous-2.2.0.dist-info/METADATA      │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/jinja2-3.1.6.dist-info/METADATA            │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/markupsafe-3.0.4.dist-info/METADATA        │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/psycopg2_binary-2.9.10.dist-info/METADATA  │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/werkzeug-3.1.9.dist-info/METADATA          │ python-pkg │        0        │    -    │
└─────────────────────────────────────────────────┴────────────┴─────────────────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL breach-checker-backend:distroless
2026-12-02T22:33:16+01:00       INFO    [vuln] Vulnerability scanning is enabled
2026-12-02T22:33:16+01:00       INFO    [secret] Secret scanning is enabled
2026-12-02T22:33:16+01:00       INFO    [secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-02T22:33:16+01:00       INFO    [secret] Please see https://trivy.dev/docs/v0.77/guide/scanner/secret#recommendation for faster secret detection
2026-12-02T22:33:17+01:00       INFO    Detected OS     family="debian" version="13.8"
2026-12-02T22:33:17+01:00       INFO    [debian] Detecting vulnerabilities... os_version="13" pkg_num=38
2026-12-02T22:33:17+01:00       INFO    Number of language-specific files     num=1
2026-12-02T22:33:17+01:00       INFO    [python-pkg] Detecting vulnerabilities...
2026-12-02T22:33:17+01:00       WARN    Using severities from other vendors for some vulnerabilities. Read https://trivy.dev/docs/v0.77/guide/scanner/vulnerability#severity-selection for details.

Report Summary

┌─────────────────────────────────────────────────┬────────────┬─────────────────┬─────────┐
│                     Target                      │    Type    │ Vulnerabilities │ Secrets │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ breach-checker-backend:distroless (debian 13.8) │   debian   │       35        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/blinker-1.9.0.dist-info/METADATA           │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/click-8.5.1.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/flask-3.1.2.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/gunicorn-26.2.0.dist-info/METADATA         │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/itsdangerous-2.2.0.dist-info/METADATA      │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/jinja2-3.1.6.dist-info/METADATA            │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/markupsafe-3.0.4.dist-info/METADATA        │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/psycopg2_binary-2.9.10.dist-info/METADATA  │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/werkzeug-3.1.9.dist-info/METADATA          │ python-pkg │        0        │    -    │
└─────────────────────────────────────────────────┴────────────┴─────────────────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


breach-checker-backend:distroless (debian 13.8)
===============================================
Total: 35 (HIGH: 35, CRITICAL: 0)

┌───────────────────────┬─────────────────┬──────────┬──────────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│        Library        │  Vulnerability  │ Severity │    Status    │ Installed Version │ Fixed Version │                            Title                             │
├───────────────────────┼─────────────────┼──────────┼──────────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libexpat1             │ CVE-2026-113351 │ HIGH     │ affected     │ 2.9.0-1~deb13u1   │               │ expat: expat: Denial of Service via improper memory tracking │
│                       │                 │          │              │                   │               │ in XML_ParserReset                                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-113351                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-115506 │          │              │                   │               │ expat: expat: Denial of Service via delayed entity           │
│                       │                 │          │              │                   │               │ amplification detection                                      │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-115506                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-117610 │          │              │                   │               │ expat: expat: Denial of Service via NULL pointer dereference │
│                       │                 │          │              │                   │               │ in external entity...                                        │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-117610                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-118370 │          │              │                   │               │ expat: expat: Denial of Service via integer overflow during  │
│                       │                 │          │              │                   │               │ XML attribute parsing...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-118370                  │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libncursesw6          │ CVE-2025-69720  │          │              │ 6.5+20250216-2    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
│                       │                 │          │              │                   │               │ arbitrary code execution.                                    │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libpython3.13-minimal │ CVE-2026-15308  │          │              │ 3.13.5-2+deb13u5  │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
├───────────────────────┼─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│ libpython3.13-stdlib  │ CVE-2026-15308  │          │              │                   │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libsqlite3-0          │ CVE-2026-119373 │          │              │ 3.46.1-7+deb13u2  │               │ sqlite: sqlite: Denial of service via heap-based buffer      │
│                       │                 │          │              │                   │               │ overflow in FTS5                                             │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-119373                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-119374 │          │              │                   │               │ sqlite: sqlite: Arbitrary code execution via corrupted FTS5  │
│                       │                 │          │              │                   │               │ index                                                        │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-119374                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-119379 │          │              │                   │               │ sqlite: sqlite: Arbitrary code execution via crafted session │
│                       │                 │          │              │                   │               │ changesets                                                   │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-119379                  │
├───────────────────────┼─────────────────┤          ├──────────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libssl3t64            │ CVE-2026-107494 │          │ fix_deferred │ 3.5.9-1~deb13u1   │               │ openssl: OpenSSL: Denial of Service via unbounded QUIC frame │
│                       │                 │          │              │                   │               │ queueing                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-107494                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-124709 │          │              │                   │               │ openssl: openssl: Denial of Service via memory leak in QUIC  │
│                       │                 │          │              │                   │               │ stream handling...                                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124709                  │
├───────────────────────┼─────────────────┤          ├──────────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libtinfo6             │ CVE-2025-69720  │          │ affected     │ 6.5+20250216-2    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
│                       │                 │          │              │                   │               │ arbitrary code execution.                                    │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libuuid1              │ CVE-2026-76642  │          │              │ 2.41.5-0+deb13u1  │               │ util-linux: util-linux: failed external mount helper still   │
│                       │                 │          │              │                   │               │ runs privileged X-mount post-hooks                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-78408  │          │              │                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
│                       │                 │          │              │                   │               │ cgroup migration authority                                   │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-78409  │          │              │                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
│                       │                 │          │              │                   │               │ resolution can escape via intermediate symlinks              │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-78410  │          │              │                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
│                       │                 │          │              │                   │               │ the source, allowing X-mount.owner/group/mode...             │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ python3.13-minimal    │ CVE-2026-15308  │          │              │ 3.13.5-2+deb13u5  │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
├───────────────────────┼─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│ python3.13-venv       │ CVE-2026-15308  │          │              │                   │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
└───────────────────────┴─────────────────┴──────────┴──────────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘


















PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker run -d --name backend-distroless-test breach-checker-backend:distroless
42b4e2ba5e07c89238cfd11f776c8a8d20857a11eaf5937ff19c3d1eac811bce
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker exec backend-distroless-test sh
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker exec backend-distroless-test id
OCI runtime exec failed: exec failed: unable to start container process: exec: "id": executable file not found in $PATH
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker exec backend-distroless-test ls
Error response from daemon: container 42b4e2ba5e07c89238cfd11f776c8a8d20857a11eaf5937ff19c3d1eac811bce is not running
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 








PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker logs backend-distroless-test
[2026-12-02 21:39:38 +0000] [1] [INFO] Starting gunicorn 26.2.0
[2026-12-02 21:39:38 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
[2026-12-02 21:39:38 +0000] [1] [INFO] Using worker: sync
[2026-12-02 21:39:38 +0000] [13] [INFO] Booting worker with pid: 13
[2026-12-02 21:39:39 +0000] [14] [INFO] Booting worker with pid: 14
[2026-12-02 21:39:39 +0000] [13] [ERROR] Exception in worker process
Traceback (most recent call last):
  File "/deps/gunicorn/arbiter.py", line 753, in spawn_worker
    worker.init_process()
    ~~~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 137, in init_process
    self.load_wsgi()
    ~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 149, in load_wsgi
    self.wsgi = self.app.wsgi()
                ~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/base.py", line 66, in wsgi
    self.callable = self.load()
                    ~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 57, in load
    return self.load_wsgiapp()
           ~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 47, in load_wsgiapp
    return util.import_app(self.app_uri)
           ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
  File "/deps/gunicorn/util.py", line 420, in import_app
    mod = importlib.import_module(module)
  File "/usr/lib/python3.13/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1026, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/app/app.py", line 25, in <module>
    conn = connect()
  File "/app/app.py", line 11, in connect
    host=os.environ["DB_HOST"],
         ~~~~~~~~~~^^^^^^^^^^^
  File "<frozen os>", line 717, in __getitem__
KeyError: 'DB_HOST'
'DB_HOST'
[2026-12-02 21:39:39 +0000] [13] [INFO] Worker exiting (pid: 13)
[2026-12-02 21:39:39 +0000] [14] [ERROR] Exception in worker process
Traceback (most recent call last):
  File "/deps/gunicorn/arbiter.py", line 753, in spawn_worker
    worker.init_process()
    ~~~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 137, in init_process
    self.load_wsgi()
    ~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 149, in load_wsgi
    self.wsgi = self.app.wsgi()
                ~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/base.py", line 66, in wsgi
    self.callable = self.load()
                    ~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 57, in load
    return self.load_wsgiapp()
           ~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 47, in load_wsgiapp
    return util.import_app(self.app_uri)
           ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
  File "/deps/gunicorn/util.py", line 420, in import_app
    mod = importlib.import_module(module)
  File "/usr/lib/python3.13/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1026, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/app/app.py", line 25, in <module>
    conn = connect()
  File "/app/app.py", line 11, in connect
    host=os.environ["DB_HOST"],
         ~~~~~~~~~~^^^^^^^^^^^
  File "<frozen os>", line 717, in __getitem__
KeyError: 'DB_HOST'
'DB_HOST'
[2026-12-02 21:39:39 +0000] [14] [INFO] Worker exiting (pid: 14)
[2026-12-02 21:39:39 +0000] [1] [ERROR] Worker (pid:13) exited with code 3.
[2026-12-02 21:39:39 +0000] [1] [INFO] Worker (pid:14) was sent SIGTERM!
[2026-12-02 21:39:39 +0000] [1] [ERROR] Shutting down: Master
[2026-12-02 21:39:39 +0000] [1] [ERROR] Reason: Worker failed to boot.
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker rm -f backend-distroless-test
backend-distroless-test
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 







## Dodatkowe — Wariant backendu `distroless` (`gcr.io/distroless/python3-debian13:nonroot`)

Porównanie z obrazem `breach-checker-backend:prod`:

- **Rozmiar:** `breach-checker-backend:distroless` ma **112MB**, natomiast `breach-checker-backend:prod` ma **211MB** (zmniejszenie rozmiaru o niemal połowę dzięki wieloetapowemu budowaniu z `python:3.13-slim`, instalacji zależności do `/deps` i skopiowaniu wyłącznie `/deps` oraz `app.py` do minimalnego obrazu distroless).
- **Wynik skanu Trivy (`--severity HIGH,CRITICAL`):**
  - z `--ignore-unfixed`: **0** podatności (`0 HIGH / 0 CRITICAL`), podczas gdy `:prod` miał `1 HIGH / 0 CRITICAL`;
  - bez `--ignore-unfixed`: **35** podatności (`35 HIGH / 0 CRITICAL`), podczas gdy `:prod` miał `54 HIGH / 0 CRITICAL`.
- **Zachowanie w kontenerze (`sh`, `id`, `ls`):** w obrazie distroless brak powłoki (`sh`) oraz standardowych narzędzi uniksowych (`id`, `ls`), co widać po błędach `exec: "sh": executable file not found in $PATH` oraz `exec: "id": executable file not found in $PATH`; obraz działa domyślnie bez uprawnień `root` (`nonroot`), a w `healthcheck` należy odwoływać się do interpretera `python3`.

```text
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH














++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Zadanie 1


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL breach-checker-backend:prod


breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-backend:prod

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 1 (HIGH: 1, CRITICAL: 0)


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL breach-checker-frontend:prod

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-frontend:prod

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker images --format "table {{.Repository}}:{{.Tag}}\t{{.Size}}" | Select-String "breach-checker-"

breach-checker-backend:distroless                  112MB
breach-checker-frontend:prod                       102MB
breach-checker-backend:dev                         230MB
breach-checker-backend:prod                        211MB
breach-checker-frontend:przed                      93.7MB


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 

/////////////////////////////////////////////////////////////////////////////////////////////////

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> Select-String -Path "$env:TEMP\trivy-lab07\*.txt" -Pattern "^Total:"

C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_dev_all.txt:44:Total: 54 (HIGH: 54, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_dev_fixed.txt:44:Total: 1 (HIGH: 1, CRITICAL: 0)

C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_prod_all.txt:36:Total: 54 (HIGH: 54, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-backend_prod_fixed.txt:36:Total: 1 (HIGH: 1, CRITICAL: 0)

C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_prod_all.txt:16:Total: 13 (HIGH: 13, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_prod_fixed.txt:16:Total: 13 (HIGH: 13, CRITICAL: 0)

C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_przed_all.txt:16:Total: 14 (HIGH: 14, CRITICAL: 0)
C:\Users\ad800\AppData\Local\Temp\trivy-lab07\breach-checker-frontend_przed_fixed.txt:16:Total: 14 (HIGH: 14, CRITICAL: 0)




++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Zadanie 2


Ostatnia linia błędu z logów `backend` przed dodaniem `tmpfs`:

backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend touch /tmp/test
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 



[+] up 5/5
 ✔ Image metody_wirt_lab-frontend       Built                                       2.1s
 ✔ Image metody_wirt_lab-backend        Built                                       2.1s
 ✔ Container metody_wirt_lab-db-1       Healthy                                     1.7s
 ✔ Container metody_wirt_lab-backend-1  Healthy                                     7.4s
 ✔ Container metody_wirt_lab-frontend-1 Started                                     7.0s
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker compose exec backend pytest
======================================================== test session starts =========================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                                                                    

tests/test_check.py ........                                                                                                   [100%]

========================================================= 8 passed in 0.20s ==========================================================
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 


Opcja read_only: true montuje główny system plików kontenera tylko do odczytu (co chroni pliki binarne i konfigurację przed modyfikacją przy przejęciu procesu, a podmontowany bind mount / tmpfs nadal działa), cap_drop: - ALL odbiera uprawnienia jądra (capabilities) procesom w kontenerze, a security_opt: - no-new-privileges:true blokuje eskalację uprawnień m.in. przez setuid/setgid. Różnica między read_only a USER appuser polega na tym, że USER appuser ogranicza uprawnienia konkretnego użytkownika w systemie plików, natomiast read_only: true wymusza tryb tylko do odczytu na poziomie montowania całego głównego systemu plików (nawet dla procesów, które miałyby wyższe uprawnienia).



\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> docker history sekret-demo:plik
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
a508b1e0f828   31 seconds ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      31 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      33 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> docker save -o obraz.tar sekret-demo:plik
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> mkdir obraz; tar -xf obraz.tar -C obraz


    Directory: C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret


Mode                 LastWriteTime         Length Name                                                      
----                 -------------         ------ ----                                                      
d-----        03/12/2026     09:04                obraz                                                     


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> Get-ChildItem obraz/blobs/sha256 | Where-Object { tar -tf $_.FullName 2>$null | Select-String '^tmp/klucz.txt$' } | ForEach-Object { tar -xOf $_.FullName tmp/klucz.txt }
tajny-klucz-anastasiya
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\nw-kurs\lab07-sekret> 









++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker images --format "table {{.Repository}}:{{.Tag}}\t{{.Size}}" | Select-String "breach-checker-backend"

breach-checker-backend:distroless                  112MB
breach-checker-backend:prod                        211MB
breach-checker-backend:dev                         227MB


PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-backend:distroless
2026-12-02T22:33:06+01:00       INFO    [vuln] Vulnerability scanning is enabled
2026-12-02T22:33:06+01:00       INFO    [secret] Secret scanning is enabled
2026-12-02T22:33:06+01:00       INFO    [secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-02T22:33:06+01:00       INFO    [secret] Please see https://trivy.dev/docs/v0.77/guide/scanner/secret#recommendation for faster secret detection
2026-12-02T22:33:12+01:00       INFO    [python] Licenses acquired from one or more METADATA files may be subject to additional terms. Use `--debug` flag to see all affected packages.
2026-12-02T22:33:13+01:00       INFO    Detected OS     family="debian" version="13.8"
2026-12-02T22:33:13+01:00       INFO    [debian] Detecting vulnerabilities... os_version="13" pkg_num=38
2026-12-02T22:33:13+01:00       INFO    Number of language-specific files     num=1
2026-12-02T22:33:13+01:00       INFO    [python-pkg] Detecting vulnerabilities...
2026-12-02T22:33:13+01:00       WARN    Using severities from other vendors for some vulnerabilities. Read https://trivy.dev/docs/v0.77/guide/scanner/vulnerability#severity-selection for details.

Report Summary

┌─────────────────────────────────────────────────┬────────────┬─────────────────┬─────────┐
│                     Target                      │    Type    │ Vulnerabilities │ Secrets │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ breach-checker-backend:distroless (debian 13.8) │   debian   │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/blinker-1.9.0.dist-info/METADATA           │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/click-8.5.1.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/flask-3.1.2.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/gunicorn-26.2.0.dist-info/METADATA         │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/itsdangerous-2.2.0.dist-info/METADATA      │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/jinja2-3.1.6.dist-info/METADATA            │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/markupsafe-3.0.4.dist-info/METADATA        │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/psycopg2_binary-2.9.10.dist-info/METADATA  │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/werkzeug-3.1.9.dist-info/METADATA          │ python-pkg │        0        │    -    │
└─────────────────────────────────────────────────┴────────────┴─────────────────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> trivy image --severity HIGH,CRITICAL breach-checker-backend:distroless
2026-12-02T22:33:16+01:00       INFO    [vuln] Vulnerability scanning is enabled
2026-12-02T22:33:16+01:00       INFO    [secret] Secret scanning is enabled
2026-12-02T22:33:16+01:00       INFO    [secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-02T22:33:16+01:00       INFO    [secret] Please see https://trivy.dev/docs/v0.77/guide/scanner/secret#recommendation for faster secret detection
2026-12-02T22:33:17+01:00       INFO    Detected OS     family="debian" version="13.8"
2026-12-02T22:33:17+01:00       INFO    [debian] Detecting vulnerabilities... os_version="13" pkg_num=38
2026-12-02T22:33:17+01:00       INFO    Number of language-specific files     num=1
2026-12-02T22:33:17+01:00       INFO    [python-pkg] Detecting vulnerabilities...
2026-12-02T22:33:17+01:00       WARN    Using severities from other vendors for some vulnerabilities. Read https://trivy.dev/docs/v0.77/guide/scanner/vulnerability#severity-selection for details.

Report Summary

┌─────────────────────────────────────────────────┬────────────┬─────────────────┬─────────┐
│                     Target                      │    Type    │ Vulnerabilities │ Secrets │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ breach-checker-backend:distroless (debian 13.8) │   debian   │       35        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/blinker-1.9.0.dist-info/METADATA           │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/click-8.5.1.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/flask-3.1.2.dist-info/METADATA             │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/gunicorn-26.2.0.dist-info/METADATA         │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/itsdangerous-2.2.0.dist-info/METADATA      │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/jinja2-3.1.6.dist-info/METADATA            │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/markupsafe-3.0.4.dist-info/METADATA        │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/psycopg2_binary-2.9.10.dist-info/METADATA  │ python-pkg │        0        │    -    │
├─────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ deps/werkzeug-3.1.9.dist-info/METADATA          │ python-pkg │        0        │    -    │
└─────────────────────────────────────────────────┴────────────┴─────────────────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


breach-checker-backend:distroless (debian 13.8)
===============================================
Total: 35 (HIGH: 35, CRITICAL: 0)

┌───────────────────────┬─────────────────┬──────────┬──────────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│        Library        │  Vulnerability  │ Severity │    Status    │ Installed Version │ Fixed Version │                            Title                             │
├───────────────────────┼─────────────────┼──────────┼──────────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libexpat1             │ CVE-2026-113351 │ HIGH     │ affected     │ 2.9.0-1~deb13u1   │               │ expat: expat: Denial of Service via improper memory tracking │
│                       │                 │          │              │                   │               │ in XML_ParserReset                                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-113351                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-115506 │          │              │                   │               │ expat: expat: Denial of Service via delayed entity           │
│                       │                 │          │              │                   │               │ amplification detection                                      │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-115506                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-117610 │          │              │                   │               │ expat: expat: Denial of Service via NULL pointer dereference │
│                       │                 │          │              │                   │               │ in external entity...                                        │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-117610                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-118370 │          │              │                   │               │ expat: expat: Denial of Service via integer overflow during  │
│                       │                 │          │              │                   │               │ XML attribute parsing...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-118370                  │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libncursesw6          │ CVE-2025-69720  │          │              │ 6.5+20250216-2    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
│                       │                 │          │              │                   │               │ arbitrary code execution.                                    │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libpython3.13-minimal │ CVE-2026-15308  │          │              │ 3.13.5-2+deb13u5  │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
├───────────────────────┼─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│ libpython3.13-stdlib  │ CVE-2026-15308  │          │              │                   │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libsqlite3-0          │ CVE-2026-119373 │          │              │ 3.46.1-7+deb13u2  │               │ sqlite: sqlite: Denial of service via heap-based buffer      │
│                       │                 │          │              │                   │               │ overflow in FTS5                                             │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-119373                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-119374 │          │              │                   │               │ sqlite: sqlite: Arbitrary code execution via corrupted FTS5  │
│                       │                 │          │              │                   │               │ index                                                        │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-119374                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-119379 │          │              │                   │               │ sqlite: sqlite: Arbitrary code execution via crafted session │
│                       │                 │          │              │                   │               │ changesets                                                   │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-119379                  │
├───────────────────────┼─────────────────┤          ├──────────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libssl3t64            │ CVE-2026-107494 │          │ fix_deferred │ 3.5.9-1~deb13u1   │               │ openssl: OpenSSL: Denial of Service via unbounded QUIC frame │
│                       │                 │          │              │                   │               │ queueing                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-107494                  │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-124709 │          │              │                   │               │ openssl: openssl: Denial of Service via memory leak in QUIC  │
│                       │                 │          │              │                   │               │ stream handling...                                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124709                  │
├───────────────────────┼─────────────────┤          ├──────────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libtinfo6             │ CVE-2025-69720  │          │ affected     │ 6.5+20250216-2    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
│                       │                 │          │              │                   │               │ arbitrary code execution.                                    │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libuuid1              │ CVE-2026-76642  │          │              │ 2.41.5-0+deb13u1  │               │ util-linux: util-linux: failed external mount helper still   │
│                       │                 │          │              │                   │               │ runs privileged X-mount post-hooks                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-78408  │          │              │                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
│                       │                 │          │              │                   │               │ cgroup migration authority                                   │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-78409  │          │              │                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
│                       │                 │          │              │                   │               │ resolution can escape via intermediate symlinks              │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-78410  │          │              │                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
│                       │                 │          │              │                   │               │ the source, allowing X-mount.owner/group/mode...             │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
├───────────────────────┼─────────────────┤          │              ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ python3.13-minimal    │ CVE-2026-15308  │          │              │ 3.13.5-2+deb13u5  │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
├───────────────────────┼─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│ python3.13-venv       │ CVE-2026-15308  │          │              │                   │               │ python: Python: CPU Denial of Service in HTML parser via     │
│                       │                 │          │              │                   │               │ repeated unterminated...                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-15308                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19445  │          │              │                   │               │ python: Use-after-free of a server-side SSLContext when      │
│                       │                 │          │              │                   │               │ sni_callback switches contexts                               │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19445                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-19553  │          │              │                   │               │ python: python: Certificate verification bypass via missing  │
│                       │                 │          │              │                   │               │ server_hostname validation in SSLContext.wrap_bio()          │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-19553                   │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-7210   │          │              │                   │               │ python: Python/Expat: Denial of Service via crafted XML      │
│                       │                 │          │              │                   │               │ document                                                     │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-7210                    │
│                       ├─────────────────┤          │              │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                       │ CVE-2026-82049  │          │              │                   │               │ python: Python tarfile module: File modification and content │
│                       │                 │          │              │                   │               │ disclosure via crafted archives...                           │
│                       │                 │          │              │                   │               │ https://avd.aquasec.com/nvd/cve-2026-82049                   │
└───────────────────────┴─────────────────┴──────────┴──────────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘


















PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker run -d --name backend-distroless-test breach-checker-backend:distroless
42b4e2ba5e07c89238cfd11f776c8a8d20857a11eaf5937ff19c3d1eac811bce
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker exec backend-distroless-test sh
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker exec backend-distroless-test id
OCI runtime exec failed: exec failed: unable to start container process: exec: "id": executable file not found in $PATH

























PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker logs backend-distroless-test
[2026-12-02 21:39:38 +0000] [1] [INFO] Starting gunicorn 26.2.0
[2026-12-02 21:39:38 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
[2026-12-02 21:39:38 +0000] [1] [INFO] Using worker: sync
[2026-12-02 21:39:38 +0000] [13] [INFO] Booting worker with pid: 13
[2026-12-02 21:39:39 +0000] [14] [INFO] Booting worker with pid: 14
[2026-12-02 21:39:39 +0000] [13] [ERROR] Exception in worker process
Traceback (most recent call last):
  File "/deps/gunicorn/arbiter.py", line 753, in spawn_worker
    worker.init_process()
    ~~~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 137, in init_process
    self.load_wsgi()
    ~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 149, in load_wsgi
    self.wsgi = self.app.wsgi()
                ~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/base.py", line 66, in wsgi
    self.callable = self.load()
                    ~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 57, in load
    return self.load_wsgiapp()
           ~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 47, in load_wsgiapp
    return util.import_app(self.app_uri)
           ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
  File "/deps/gunicorn/util.py", line 420, in import_app
    mod = importlib.import_module(module)
  File "/usr/lib/python3.13/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1026, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/app/app.py", line 25, in <module>
    conn = connect()
  File "/app/app.py", line 11, in connect
    host=os.environ["DB_HOST"],
         ~~~~~~~~~~^^^^^^^^^^^
  File "<frozen os>", line 717, in __getitem__
KeyError: 'DB_HOST'
'DB_HOST'
[2026-12-02 21:39:39 +0000] [13] [INFO] Worker exiting (pid: 13)
[2026-12-02 21:39:39 +0000] [14] [ERROR] Exception in worker process
Traceback (most recent call last):
  File "/deps/gunicorn/arbiter.py", line 753, in spawn_worker
    worker.init_process()
    ~~~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 137, in init_process
    self.load_wsgi()
    ~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/workers/base.py", line 149, in load_wsgi
    self.wsgi = self.app.wsgi()
                ~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/base.py", line 66, in wsgi
    self.callable = self.load()
                    ~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 57, in load
    return self.load_wsgiapp()
           ~~~~~~~~~~~~~~~~~^^
  File "/deps/gunicorn/app/wsgiapp.py", line 47, in load_wsgiapp
    return util.import_app(self.app_uri)
           ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
  File "/deps/gunicorn/util.py", line 420, in import_app
    mod = importlib.import_module(module)
  File "/usr/lib/python3.13/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1026, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/app/app.py", line 25, in <module>
    conn = connect()
  File "/app/app.py", line 11, in connect
    host=os.environ["DB_HOST"],
         ~~~~~~~~~~^^^^^^^^^^^
  File "<frozen os>", line 717, in __getitem__
KeyError: 'DB_HOST'
'DB_HOST'
[2026-12-02 21:39:39 +0000] [14] [INFO] Worker exiting (pid: 14)
[2026-12-02 21:39:39 +0000] [1] [ERROR] Worker (pid:13) exited with code 3.
[2026-12-02 21:39:39 +0000] [1] [INFO] Worker (pid:14) was sent SIGTERM!
[2026-12-02 21:39:39 +0000] [1] [ERROR] Shutting down: Master
[2026-12-02 21:39:39 +0000] [1] [ERROR] Reason: Worker failed to boot.
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker rm -f backend-distroless-test
backend-distroless-test
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 
