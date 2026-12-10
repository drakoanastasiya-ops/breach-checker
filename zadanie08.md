#13 0.152       L14 |        <h1>Breach Checker_v2
#13 0.152                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
#13 0.152 
#13 0.153 Scanned 1 files, found 1 errors in 1 files (11 ms)
#13 ERROR: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
------
 > [lint 5/5] RUN htmlhint index.html:
0.143 
0.152    /site/index.html
0.152       L14 |        <h1>Breach Checker_v2
0.152                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)



https://github.com/drakoanastasiya-ops/breach-checker/actions/runs/48495436740


https://github.com/drakoanastasiya-ops/breach-checker/actions/runs/48495789009







2



    FRONTEND_IMAGE: ghcr.io/drakoanastasiya-ops/breach-checker-frontend:0d0089f20ad076b9404882b11767662afab7c512
curl: (22) The requested URL returned error: 502
Error: Process completed with exit code 22.

This job was skipped

https://github.com/drakoanastasiya-ops/breach-checker/actions/runs/48402001564

https://github.com/drakoanastasiya-ops/breach-checker/actions/runs/48413678263


_____________________________________________________________________________

3

PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker pull ghcr.io/drakoanastasiya-ops/breach-checker-backend:latest
latest: Pulling from drakoanastasiya-ops/breach-checker-backend
35023c8e1f67: Pull complete 
13a504cea9b8: Pull complete 
0c56604579ca: Pull complete 
5cd8761c3c15: Pull complete 
26e48befa3a3: Pull complete 
Digest: sha256:ae6f1738d9f509da25db869209121990c13eb6fd035843a19eb58aba60a5c88c
Status: Downloaded newer image for ghcr.io/drakoanastasiya-ops/breach-checker-backend:latest
ghcr.io/drakoanastasiya-ops/breach-checker-backend:latest
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 




PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker pull ghcr.io/drakoanastasiya-ops/breach-checker-backend:d912277376b26661eecde4f7287b4e71f349c099
d912277376b26661eecde4f7287b4e71f349c099: Pulling from drakoanastasiya-ops/breach-checker-backend
Digest: sha256:ae6f1738d9f509da25db869209121990c13eb6fd035843a19eb58aba60a5c88c
Status: Downloaded newer image for ghcr.io/drakoanastasiya-ops/breach-checker-backend:d912277376b26661eecde4f7287b4e71f349c099
ghcr.io/drakoanastasiya-ops/breach-checker-backend:d912277376b26661eecde4f7287b4e71f349c099
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 



PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker images --digests ghcr.io/drakoanastasiya-ops/breach-checker-backend
REPOSITORY                                           TAG                                        DIGEST                                                                    IMAGE ID       CREATED         SIZE
ghcr.io/drakoanastasiya-ops/breach-checker-backend   d912277376b26661eecde4f7287b4e71f349c099   sha256:ae6f1738d9f509da25db869209121990c13eb6fd035843a19eb58aba60a5c88c   ae6f1738d9f5   8 minutes ago   211MB
ghcr.io/drakoanastasiya-ops/breach-checker-backend   latest                                     sha256:ae6f1738d9f509da25db869209121990c13eb6fd035843a19eb58aba60a5c88c   ae6f1738d9f5   8 minutes ago   211MB
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 




PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> docker push ghcr.io/drakoanastasiya-ops/breach-checker-backend:latest
The push refers to repository [ghcr.io/drakoanastasiya-ops/breach-checker-backend]
e3e428093f5e: Layer already exists 
40748add9f4f: Layer already exists 
286d8c291daa: Layer already exists 
30cf67d7101c: Layer already exists 
5cd8761c3c15: Layer already exists 
0c56604579ca: Layer already exists 
26e48befa3a3: Layer already exists 
13a504cea9b8: Layer already exists 
35023c8e1f67: Layer already exists 
latest: digest: sha256:ae6f1738d9f509da25db869209121990c13eb6fd035843a19eb58aba60a5c88c size: 2199
PS C:\Users\ad800\OneDrive\Documents\wirtualiz\Metody_wirt_lab> 