# MS Windows

Na platformie ***HyperOne*** dostępne są gotowe obrazy pozwalające na szybkie uruchomienie nowego serwera z systemem operacyjnym MS Windows. Dostępne wersje:

* MS Windows Server 2016 Standard Core 
* MS Windows Server 2016 Standard Desktop Experience 
* MS Windows Server 2016 DataCenter Core 
* MS Windows Server 2016 DataCenter Desktop Experience 

Obrazy zawierają wszystkie dostępne aktualizacje bezpieczeństwa dzięki codziennej ich regeneracji.


## Pierwsze uruchomienie

Obrazy MS Windows przygotowane są z wykorzystaniem `Sysprep` w związku z czym pierwsze uruchomienie serwera może zająć do 10min ze względu na konfigurowanie się systemu operacyjnego.

## GCEWindowsAgent

W obrazach z systemem MS Windows wykorzystujemy [GCEWindows Agent](https://github.com/GoogleCloudPlatform/compute-image-windows) w celu ***wczesnej konfiguracji***.

Pozwala on podczas pierwszego uruchomienia serwera na:
* Skonfigurowanie nazwy serwera
* Aktywację Systemu Operacyjnego

oraz na późniejsze zarządzanie użytkownikami i hasłami dostępu.

***UWAGA***
Obrazy systemów MS Windows do prawidłowej konfiguracji parametrów systemu za pomocą GCEWindowsAgent potrzebują sieci prywatnej skonfigurowanej w ramach ***Hyperone*** (tj. przez panel lub za pomocą cli). W ramach tych sieci dostępna jest usługa metadanych, która pozwala na pobranie odpowiednich danych konfiguracyjnych.

### Zarządzanie użytkownikami

Domyślnie po uruchomieniu serwera z obrazu MS Windows użytkownicy i hasła dostępu nie są konfigurowane. 
W celu zmiany hasła dla użytkownika Administrator należy użyć cli:
```
h1 vm passwordreset --user Administrator <nazwa lub id serwera>
```
lub jeśli to dotyczy pierwszego logowania użyć Konsoli dostępnej w panelu ***HyperOne***.

## Konfiguracja Sieci

Serwery uruchomione z obrazów MS Windows otrzymują konfigurację sieci za pomocą usługi DHCP. Usługa ta jest standardowo dostępna w ramach sieci prywatnych ***HyperOne***.
Oznacza to, że tylko pierwszy adres IP dodany dla serwera zostanie na nim automatycznie skonfigurowany, a dodatkowe adresy należy skonfigurować ręcznie.

***UWAGA***
Serwery uruchomione z obrazów MS Windows tylko z interfejsem w sieci publicznej wymagają ręcznego skonfigurowania sieci.


