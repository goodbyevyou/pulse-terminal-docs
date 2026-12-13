# Resultados experimentales / Benchmarks

Reported local tests, December 12, 2026. MacBook Pro Retina Mid 2012, Intel Core i7-3720QM, 8 GB RAM, Pentoo x86_64, kernel 7.2.7-pentoo-bcm06, GCC 15.3.0, release O3. OpenGL reported llvmpipe; its impact on GTK rendering is not established.

| Version | Measurement | Result |
|---|---|---|
| V10.2 | Mean CPU, ten samples excluding initial sample | 7.35% |
| V10.2 | RSS | 57184 KiB (55.84 MiB) |
| V10.3 | Monitor callback elapsed time | 22.257 / 22.826 ms per cycle |
| V10.3 | Animation callback elapsed time | 0.090 / 0.114 ms per frame |

V10.3 profiler output:
```
[MULTIUSO PROFILE] monitor=22.257 ms/ciclo animacion=0.090 ms/frame frames=65 visible=1
[MULTIUSO PROFILE] monitor=22.826 ms/ciclo animacion=0.114 ms/frame frames=67 visible=1
```

Short local observations, not independently reproduced. Callback elapsed times exclude deferred rendering and are not CPU percentages. V10.3 total CPU usage was not measured. No demonstrated advantage over upstream or long-term stability claim.
