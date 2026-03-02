Python Version:3.12.3 

## Integrants del grup
* Gerard Guarro Pérez
* Nel Banqué Torné


## Descripció breu de l’aplicació

Aquesta aplicació és una aplicació web desenvolupada amb el framework **Flask** en Python que permet introduir i emmagatzemar els noms dels integrants d’un grup mitjançant un formulari web.

Les dades introduïdes per l’usuari es guarden en una base de dades SQLite (`grup.db`) i posteriorment es mostren a la mateixa pàgina principal.

L’objectiu principal de la pràctica és entendre el funcionament bàsic d’una aplicació web amb Flask, la gestió de rutes, la diferència entre peticions HTTP (GET i POST), la persistència de dades amb SQLite i el desplegament d’una aplicació al núvol mitjançant AWS EC2.


## Instruccions per executar l’aplicació en local
### 1. Requisits previs

* Python 3.8 o superior instal·lat.
* `pip` instal·lat.
* (Opcional però recomanat) Entorn virtual (`venv`).

### 2. Clonar el repositori

```bash
git clone https://github.com/Yarart3/practica1.flask.git
```

### 3. Crear i activar un entorn virtual (opcional però recomanat)

```bash
python -m venv venv
source venv/bin/activate      # Linux / Mac
```

### 4. Instal·lar les dependències

```bash
pip install -r requirements.txt
```

### 5. Executar l’aplicació

```bash
python3 app.py
```


### 6. Accedir des del navegador

Obrir el navegador i accedir a:

```
http://IP_PUBLICA
```

<br><br>

# Qüestions Teòriques
## 1. Quina funció té el decorador `@app.route("/")` en una aplicació Flask?
El decorador `@app.route("/")` s’utilitza per associar una ruta URL concreta amb una funció de l’aplicació Flask. 

Quan un usuari accedeix a l’adreça, Flask executa la funció definida just després del decorador (en aquest cas, `index()`).

Per tant, aquest mecanisme permet definir el comportament del servidor davant d’una petició HTTP a una URL específica. A més, en indicar `methods=["GET", "POST"]`, s’estableix que aquesta ruta accepta ambdós tipus de peticions HTTP.

<br>

## 2. Quina diferència hi ha entre una petició GET i una petició POST en el context de la pràctica?
* Una petició **GET** s’utilitza per sol·licitar informació al servidor sense modificar-ne l’estat. En el nostre cas, serveix per carregar la pàgina principal i mostrar el contingut actual del grup emmagatzemat a la base de dades.

* Una petició **POST** s’utilitza per enviar dades al servidor amb l’objectiu de processar-les o emmagatzemar-les. En aquesta aplicació, el mètode POST s’utilitza quan l’usuari envia el formulari amb els noms del grup, que posteriorment es guarden a la base de dades.

Per tant, la diferència principal és que GET serveix per constultar informació, en canvi, POST per modificar dades al servidor.

<br>

## 3. Per què en aquesta pràctica no s’ha pujat el fitxer `grup.db` al repositori GitHub?
El fitxer `grup.db` correspon a la base de dades SQLite generada durant l’execució de l’aplicació. Aquest tipus de fitxer no forma part del codi font, sinó que és un fitxer de dades generat dinàmicament.

No és una bona pràctica incloure fitxers de dades o fitxers generats automàticament dins del repositori, ja que:

* Poden variar entre entorns.
* Poden contenir dades temporals o específiques d’una màquina.
* Augmenten innecessàriament la mida del repositori.

Per aquest motiu, habitualment s’afegeixen aquests fitxers al `.gitignore` per evitar que es pugin a GitHub, feta realitzada a la pràctica.

<br>

## 4. Per què és necessari configurar l’aplicació Flask perquè escolti a `0.0.0.0` quan es desplega a AWS?
Quan una aplicació Flask s’executa amb `host="127.0.0.1"`, només accepta connexions locals des de la mateixa màquina. Això és suficient en un entorn de desenvolupament local, però no en un entorn al núvol.

En desplegar l’aplicació en una instància EC2 d’Amazon Web Services, és necessari que el servidor escolti connexions externes provinents d’altres màquines (com el navegador del nostre ordinador).

Configurar `host="0.0.0.0"` permet que el servidor escolti en totes les interfícies de xarxa disponibles, fent possible l’accés remot a l’aplicació.

<br>

## 5. Quin paper tenen els Security Groups en el desplegament de l’aplicació a AWS?
Els Security Groups a AWS actuen com un tallafocs virtual associat a les instàncies EC2. Defineixen quines connexions entrants (inbound) i sortints (outbound) estan permeses.

En aquesta pràctica han estat necessaris per:

* Permetre connexions SSH (port 22) per administrar la instància.
* Permetre connexions HTTP al port 8000 per accedir a l’aplicació Flask des del navegador.

Sense la configuració adequada dels Security Groups, l’aplicació podria estar funcionant correctament però no podriem accedir desde l'exterior.

<br>

## 6. Per què es recomana desenvolupar primer l’aplicació en local i després desplegar-la al núvol?
Desenvolupar primer en local permet validar el funcionament de l’aplicació en un entorn controlat, facilitant la detecció i correcció d’errors.

A més, redueix la dependència de factors externs com configuracions de xarxa, permisos o possibles problemes d’infraestructura al núvol. També permet optimitzar recursos, ja que es minimitza el temps d’ús de serveis al núvol, reduint possibles costos.

Un cop l’aplicació funciona correctament en local, el desplegament a AWS es converteix principalment en una tasca de configuració d’infraestructura i xarxa, i no de depuració del codi.
