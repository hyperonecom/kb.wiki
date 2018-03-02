
# Linux

Na platformie ***HyperOne*** dostępne są gotowe obrazy najpopularniejszych systemów operacyjnych z rodziny Linux pozwalające na szybkie uruchomienie nowego serwera. Obrazy tworzone są w oparciu o konfiguracje rekomendowane dla chmury przez każdą z dystrybucji i zawierają wszystkie dostępne aktualizacje bezpieczeństwa dzięki codziennej ich regenereacji.

## cloud-init

[Cloud-init](https://cloud-init.io/) jest oprogramowaniem rozwijanym przez [Cannonical](https://www.canonical.com/) stosowanym do "wczesnej" konfiguracji serwerów chmurowych, dostępnym dla wielu popularnych dystrybucji i używanym przez wielu dostawców chmurowych (np. Amazon Aws, Google Cloud Engine).

Pozwala on na skonfigurowania podczas pierwszego uruchomienia serwera:
* Nazwy serwera
* Użytkowników
* Kluczy SSH/ haseł dostępu
* Konfiguracji sieciowej
* Zawartosci pliku /etc/hosts

oraz na wykonanie dodatkowej konfiguracji poprzez uruchomienie skryptu podanego przez uzytkownika.

### DataSource RBX

Cloud-init integruje się z różnymi dostawcami chmurowymi poprzez wykorzystanie *Data Source* specyficznego dla danego dostawcy. Zadaniem *Data Source* jest uzyskanie danych konfiguracyjnych dla serwera oraz przedstawienie ich cloud-init w formacie, który jest dla niego standardowy, tak aby mógł on wykonać konfigurację parametrów systemu w sposób niezależny od dostawcy. 

W naszych obrazach wykorzystujemy własny *Data Source* ***RBX***, który uzyskuje dane konfiguracyjne w sposób specyficzny dla platformy ***HyperOne***.

### Metadane, czyli dane konfiguracyjne

Istnieją dwa rodzaje danych konfiguracyjnych:
* podstawowe
* użytkownika

Podstawowe są wymagane i definiowane w momencie tworzenia serwera, są to:
* Nazwa serwera
* Nazwa użytkownika (domyślnie: guru)
* Hasło/ klucze dla użytkownika
* Konfiguracja sieciowa

Istnieje również możliwość przekazania danych użytkownika w formie skryptu, który zostanie wykonany po pomyślnym skonfigurowaniu serwera.

W ***HyperOne*** oba typy metadanych umieszczane są na specjalnej partycji FAT32 opisanej jako CLOUDMD podczas każdego uruchomienia serwera poprzez przycisk "Start" w panelu ***HyperOne*** i stamtąd są czytane przez *Data Source* ***RBX***. Partycja ta zazwyczaj jest drugą partycją na dysku. Metadane nie są uaktualniane podczas restartu wykonanego z poziomu systemu operacyjnego.

### Konfiguracja uaktualniana podczas każdego restartu

Cloud-init wykonuje większość konfiguracji ***jednorazowo*** podczas pierwszego uruchomienia. Oznacza to, że przy kolejnym uruchomieniu parametry takie jak nazwa serwera, czy hasło dla użytkownika nie będą zmieniane. Wyjątkiem jest tutaj konfiguracja sieciowa, która przy każdym starcie systemu automatycznie zostanie uaktualniona zgodnie z parametrami w metadanych. 

***UWAGA***
Wszystkie zmiany wprowadzone ręcznie w konfiguracji sieciowej zostaną nadpisane przez cloud-init podczas restartu serwera.


### Wyłączenie autokonfiguracji

Cloud-init funkcjonuje jako zbiór usług systemowych:
* cloud-config
* cloud-final
* cloud-init-local
* cloud-init

Dla przykładu na systemie Debian:

```
h1:~# systemctl list-unit-files | grep cloud
cloud-config.service                   enabled  
cloud-final.service                    enabled  
cloud-init-local.service               enabled  
cloud-init.service                     enabled  
```

Aby wyłączyć automatyczną konfigurację sieci przy każdym starcie należy zablokować powyższe usługi lub odinstalować pakiet `cloud-init`:

Debian/Ubuntu
```
apt-get purge cloud-init
```

Centos/Fedora/RedHat
```
yum remove cloud-init
```

