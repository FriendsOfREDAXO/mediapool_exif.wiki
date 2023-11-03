# Daten auslesen


## Daten aus der Exif-Spalte auslesen

Daten, die in der Spalte ```rex_media.exif``` gespeichert sind, können über folgden Code ausgelesen werden:

```php
$media = rex_media::get($filename);
$data = json_decode($media->getValue('exif'), true);
var_dump($data['Make']);
var_dump($data['COMPUTED']['ApertureFNumber']);
```

Damit man sich im Template oder in der Modulausgabe nicht mit ```json_decode``` herumärgern muss, kann man das ganze auch via Exif-Klasse abfragen.

Die Funktion ```get``` operiert dabei nur auf der 1. Ebene des EXIF-Arrays. Man bekommt also einfach den Wert des Array am genannten Index.

```php
use FriendsOfRedaxo\addon\MediapoolExif\Exif;
use FriendsOfRedaxo\addon\MediapoolExif\Exception\NotFoundException;

try {
	$media = rex_media::get($filename);
	$exif = Exif::get($media);
	var_dump($exif->get('Make')); //string
	var_dump($exif->get('COMPUTED')); //array
	var_dump($exif->get(); //komplettes EXIF-Array
} catch (NotFoundException $e) {
	echo $e->getIndex().' nicht da :-(';
}
```

Lässt man den Paramter bei ```$exif->get()``` weg, so bekommt man das ganze Array geliefert. Das kann zu Debug-Zwecken auch mal ganz Hilfreich sein.

Im "Medium bearbeiten" Fenster ist unterhalb des Vorschau-Bildes eine aufklappbare Box angebracht, wo alle EXIF-Daten zum Nachlesen stehen. (Natürlich nur, sofern es für das Bild Daten gibt, sonst wird die Box ausgeblendet.) Dort kann man in der *linken Spalte* die möglichen Parameterwerte für ```$exif->get()``` nachschlagen.


### ohne Exceptions
Der Vollstädigkeit halber sei gesagt, dass man die Funktion ```$exif->get()``` auch so einstellen kann, dass sie keine *Exceptions* wirft. Das ist für den Fall gedacht, dass jemand im Template oder Modul-Ausgabe nicht so gerne mit try/catch-Blöcken arbeitet.

```php
use FriendsOfRedaxo\addon\MediapoolExif\Exif;

$media = rex_media::get($filename);
$exif = Exif::get($media, FriendsOfRedaxo\addon\MediapoolExi\Enum\Mode::RETURN_FALSE);
$index = 'Make';

$vendor = $exif->get($index);
if(!$vendor) {
    echo $index.' nicht da :-(';
} else {
    var_dump($vendor);
}
```

Das hier ist nicht das Standard-Vorgehen, da es u.U. schwierig werden kann, wenn man die Unterscheidung zwischen ```false``` und ```false``` machen muss. In speziellen Fällen kann man es mit ```null``` (```\FriendsOfRedaxo\addon\MediapoolExi\Enum\Mode::RETURN_NULL```) statt ```false```(```\FriendsOfRedaxo\addon\MediapoolExi\Enum\Mode::RETURN_FALSE```) versuchen.
Am Besten aber, man bleibt einfach bei Exceptions. Es ist und bleibt das Eindeutigste.


### Formatierung

Da die Daten nicht immer in einem nutzbaren Format eingetragen sind, gibt es neben ```EXIF::get``` für die Rohdaten auch ```EXIF::format()```, wo man noch eine Aufbereitung dazwischen schalten kann.

#### Exkurs: Was passiert da genau?

Eigentlich ist es nur ein Interface, wo die Methode ```format()``` implementiert werden muss. Das "Interface" (eigentlich eine abstrakte Klasse) kann in ```FriendsOfRedaxo\addon\MediapoolExif\Format\FormatInterface``` eingesehen werden.

Da für das Einlesen der Geo-Daten direkt der Ausgabe-Formatter benutzt wird, kann man die konkrete Nutzung in der Methode ```\FriendsOfRedaxo\addon\MediapoolExif\MediapoolExif::getExifData()``` nachvollziehen.

```php
use FriendsOfRedaxo\addon\MediapoolExif\Format\FormatInterface;

try {
	$coordinates = FormatInterface::get($exif, 'Geo')->format();
	$exif['GPSCoordinatesLat'] = $coordinates['lat'];
	$exif['GPSCoordinatesLong'] = $coordinates['long'];
} catch (Exception $e) {
	//no GPS Data, nothing to to
}
```

#### In Modulen und Templates

Der Aufruf von ```FormatInterface::get()``` ist zur einfacheren Nutzung in die Funktion ```Exif::format()``` gekapselt. Somit kann man das oben genutzte Beispiel zum Formatieren der Geo-Daten in Templates und Modulausgaben einfacher bzw. kürzer Formulieren: ```$exif->format('Geo');```

```php
use FriendsOfRedaxo\addon\MediapoolExif\Exif;

$media = rex_media::get($filename);
$exif = Exif::get($media);
try {
	var_dump($exif->format('Geo'))
} catch (InvalidFormatExcption $e) {
	echo $e->getFormat().' unbekannt.';
} catch (Exception $e) {
	var_dump($e->getMessage());
}

```
Ausgabe:

```
rex:///template/1:39:
array (size=2)
  'lat' => string '51.060089' (length=9)
  'long' => string '7.122339' (length=8)
```

#### Format-Parameter

Als Beispiel, wie der ```format```-Parameter genutzt werden kann, habe ich mal beispielhaft einen Formatter für die Kamera-Daten geschrieben. Intern macht der Formatter gebrauch von weiteren Formattern, so dass man diese Teilerhebung der Daten auch direkt im Template oder ineiner Modulausgabe verwenden kann.

```php
use FriendsOfRedaxo\addon\MediapoolExif\Format\Camera;

$media = rex_media::get($filename);
$exif = Exif::get($media);

try {
	print 'Camera numeric<br />';
	var_dump($exif->format('Camera', \FriendsOfRedaxo\addon\MediapoolExif\Enum\Format::RAW));

	print 'Camera readable<br />';
	var_dump($exif->format('Camera', \FriendsOfRedaxo\addon\MediapoolExif\Enum\Format::READABLE));

	print 'interner Length Formatter';
	var_dump($exif->format('Camera\\Length', \FriendsOfRedaxo\addon\MediapoolExif\Enum\Format::READABLE));
} catch (InvalidFormatExcption $e) {
	echo $e->getFormat().' unbekannt.';
} catch (Exception $e) {
	var_dump($e->getMessage());
}

```

Ausgabe:

```
Camera numeric
rex:///template/1:34:
array (size=6)
  'make' => string 'Canon' (length=5)
  'model' => string 'Canon EOS 80D' (length=13)
  'iso' => int 100
  'aperture' => string '5.6' (length=3)
  'exposure' => float 0.016666666666667
  'length' => float 49

Camera readable
rex:///template/1:36:
array (size=6)
  'make' => string 'Canon' (length=5)
  'model' => string 'Canon EOS 80D' (length=13)
  'iso' => int 100
  'aperture' => string 'f/5.6' (length=5)
  'exposure' => string '1/60 s' (length=6)
  'length' => string '49 mm' (length=5)

interner Length Formatter
rex:///template/1:39:string '49 mm' (length=5)
```


