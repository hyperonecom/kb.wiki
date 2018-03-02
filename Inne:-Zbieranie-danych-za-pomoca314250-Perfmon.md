
Aby włączyć zbieranie danych należy uruchomić Monitor Wydajności(PerfMon), np. w linii poleceń wpisując `perfmon.msc`

* Kliknąć prawym przyciskiem na Data `Collector Sets -> User Defined` a potem wybrać `New -> Data Collector Set`

* Wybrać nazwę np. h1_2018 i zaznaczyć `Create Manually` a potem `Next`

* Wybrać `Create Data Logs -> Performance counter` a potem `Next`

* `Sample interval` zmienić na 1s oraz kliknąć `Add przy Performance Counters` i wybrać używając klawisza CTRL:
```
Physical Disk:

% Disk Read Time
% Disk Write Time
% Idle Time
Current Disk Queue Length
Disk Read Bytes/sec
Disk Write Bytes/s
Disk Reads/sec
Disk Writes/sec
Split IO/sec
```

* W `Instances of selected object` zaznaczyć wszystkie dyski używając klawisza CTRL, a następnie kliknąć `Add>>` a potem `OK`. Następnie kliknąć `Next`

* Wybrać ścieżkę, gdzie zostaną zapisane pliki - należy zapamiętać tę lokalizację, będą się tam znajdowały dane wynikowe w postaci plików `.blg`

* Jeśli użytkownik, który uruchomił perfmon nie posiada praw Administratora, należy wybrać odpowiedniego użytkownika w `Run as`, jeśli posiada kliknąć `Finish`

* Rozwinąć Menu `Data Collector Sets -> User Defined`, kliknąć prawym przyciskiem na utworzony set i kliknąć `Start`. Po upływie 24h należy kliknąć prawym przyciskiem i wybrać `Stop`, a następnie przesłać pliki wynikowe wspomniane wcześniej.

