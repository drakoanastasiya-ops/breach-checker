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

______________________________________________________________________

#0 building with "default" instance using docker driver

#1 [internal] load build definition from Dockerfile
#1 transferring dockerfile: 591B done
#1 DONE 0.0s

#2 [internal] load metadata for docker.io/library/node:24-alpine
#2 ...

#3 [auth] library/nginx:pull token for registry-1.docker.io
#3 DONE 0.0s

#4 [auth] library/node:pull token for registry-1.docker.io
#4 DONE 0.0s

#5 [internal] load metadata for docker.io/library/nginx:alpine
#5 DONE 0.8s

#2 [internal] load metadata for docker.io/library/node:24-alpine
#2 DONE 0.9s

#6 [internal] load .dockerignore
#6 transferring context: 66B done
#6 DONE 0.0s

#7 [internal] load build context
#7 transferring context: 2.93kB done
#7 DONE 0.0s

#8 [lint 1/5] FROM docker.io/library/node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4
#8 resolve docker.io/library/node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4 done
#8 sha256:3657a7aaa0e0d001cdb443efe10f07ebbba8eb7256415a36b07541b1c13b1051 0B / 57.67MB 0.1s
#8 sha256:487164e95a662de394cc9bd2a8b1a331e06801976f93a82797634478c9800b58 0B / 1.26MB 0.1s
#8 sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4 3.87kB / 3.87kB done
#8 sha256:f20c179292581ef2924be1cd1ccbde34a37d485fe5fa4abeca0cb703c3b20b53 1.72kB / 1.72kB done
#8 sha256:6d148c640b1e614c0f92fe98d9177a790d0caeaa0536de03b86873249fe1eb55 6.68kB / 6.68kB done
#8 sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b 0B / 3.87MB 0.1s
#8 sha256:3657a7aaa0e0d001cdb443efe10f07ebbba8eb7256415a36b07541b1c13b1051 57.67MB / 57.67MB 0.3s
#8 sha256:487164e95a662de394cc9bd2a8b1a331e06801976f93a82797634478c9800b58 1.26MB / 1.26MB 0.3s done
#8 sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b 3.87MB / 3.87MB 0.1s done
#8 extracting sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b 0.1s done
#8 sha256:7b62b8e38beab85244cc1306cc9aeacc9909777a56116a30f2ca2618e58d1c90 443B / 443B 0.2s done
#8 sha256:3657a7aaa0e0d001cdb443efe10f07ebbba8eb7256415a36b07541b1c13b1051 57.67MB / 57.67MB 0.3s done
#8 extracting sha256:3657a7aaa0e0d001cdb443efe10f07ebbba8eb7256415a36b07541b1c13b1051
#8 ...

#9 [stage-1 1/3] FROM docker.io/library/nginx:alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae
#9 resolve docker.io/library/nginx:alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae done
#9 sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae 10.35kB / 10.35kB done
#9 sha256:54845972134f849c623fe5cfbedee7e1d35a5708c84a4f36bf9471a9b7aa673d 2.50kB / 2.50kB done
#9 sha256:ad0c3809e9f90cc9fd46313d8580b6d41c776ffb54861dab70bc4737c839daa2 12.32kB / 12.32kB done
#9 sha256:272cbe758287982b2c7b62a27569df2d74716fdea812b4b3573dab2658c8ddbe 4.42MB / 4.42MB 0.4s done
#9 sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17 3.85MB / 3.85MB 0.4s done
#9 extracting sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17 0.1s done
#9 sha256:fbbe454312b97bc348f30147303ed234da7a58f6ccda9c7d390e2bbdc8ff85ea 629B / 629B 0.5s done
#9 sha256:96001c9779a126dfde151a983697b92e22f24f24d05f8afbadcda643a98c55da 964B / 964B 0.5s done
#9 extracting sha256:272cbe758287982b2c7b62a27569df2d74716fdea812b4b3573dab2658c8ddbe 0.1s done
#9 sha256:3623869d224d7166e17864edf35efe7a597df1f3a04e68d17c745b903c00bcda 1.40kB / 1.40kB 0.6s done
#9 sha256:85b05bfd25bc068837a4ecb73f940ce6252369eea7cd8c3660d4d5354db76a86 404B / 404B 0.5s done
#9 sha256:e9820988621b9d4f3f959b73badb1d607f93da221e42eb4a5d30c5301f70bc60 1.21kB / 1.21kB 0.6s done
#9 extracting sha256:fbbe454312b97bc348f30147303ed234da7a58f6ccda9c7d390e2bbdc8ff85ea done
#9 extracting sha256:96001c9779a126dfde151a983697b92e22f24f24d05f8afbadcda643a98c55da done
#9 extracting sha256:85b05bfd25bc068837a4ecb73f940ce6252369eea7cd8c3660d4d5354db76a86 done
#9 extracting sha256:e9820988621b9d4f3f959b73badb1d607f93da221e42eb4a5d30c5301f70bc60 done
#9 extracting sha256:3623869d224d7166e17864edf35efe7a597df1f3a04e68d17c745b903c00bcda done
#9 sha256:e5f8fe67c1e12b44e2c94d2a3d28ab9dc50d18231a774cb5809f9a00f1f13c7e 20.54MB / 20.54MB 0.7s done
#9 extracting sha256:e5f8fe67c1e12b44e2c94d2a3d28ab9dc50d18231a774cb5809f9a00f1f13c7e 0.3s done
#9 DONE 1.1s

#8 [lint 1/5] FROM docker.io/library/node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4
#8 extracting sha256:3657a7aaa0e0d001cdb443efe10f07ebbba8eb7256415a36b07541b1c13b1051 0.9s done
#8 extracting sha256:487164e95a662de394cc9bd2a8b1a331e06801976f93a82797634478c9800b58 0.0s done
#8 extracting sha256:7b62b8e38beab85244cc1306cc9aeacc9909777a56116a30f2ca2618e58d1c90 done
#8 DONE 1.3s

#10 [lint 2/5] RUN npm install -g htmlhint@1.9.2
#10 1.250 npm warn deprecated glob@13.0.7: Old versions of glob are not supported, and contain widely publicized security vulnerabilities, which have been fixed in the current version. Please update. Support for old versions may be purchased (at exorbitant rates) by contacting i@izs.me
#10 1.301 
#10 1.301 added 26 packages in 1s
#10 1.302 npm notice
#10 1.302 npm notice New major version of npm available! 11.21.3 -> 12.2.3
#10 1.302 npm notice Changelog: https://github.com/npm/cli/releases/tag/v12.2.3
#10 1.302 npm notice To update run: npm install -g npm@12.2.3
#10 1.302 npm notice
#10 DONE 1.7s

#11 [lint 3/5] WORKDIR /site
#11 DONE 0.0s

#12 [lint 4/5] COPY index.html style.css script.js ./
#12 DONE 0.0s

#13 [lint 5/5] RUN htmlhint index.html
#13 0.151 
#13 0.160 Scanned 1 files, no errors found (10 ms).
#13 DONE 0.2s

#14 [stage-1 2/3] COPY --from=lint /site/ /usr/share/nginx/html/
#14 DONE 0.0s

#15 [stage-1 3/3] COPY nginx.conf /etc/nginx/conf.d/default.conf
#15 DONE 0.0s

#16 exporting to image
#16 exporting layers done
#16 writing image sha256:7856d32cec837a497cc6c2abd79d5f5efde517e77ecaf85bf892c294f626cb03 done
#16 naming to ghcr.io/drakoanastasiya-ops/breach-checker-frontend:ac2b3e006069801284e99bdb021d864884f007a9 done
#16 DONE 0.0s



https://github.com/drakoanastasiya-ops/breach-checker/actions/runs/48495436740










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