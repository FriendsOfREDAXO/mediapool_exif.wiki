# Formatierung

Da die Daten nicht immer in einem nutzbaren Format eingetragen sind, gibt es neben ```EXIF::get``` für die Rohdaten auch ```EXIF::format()```, wo man noch eine Aufbereitung dazwischen schalten kann. Diese Aufbereitung kann einen `String` oder ein `Array` liefern. z.B. bei den Geo-Koordinaten ist ein Array mit `lat` und `long` ganz hilfreich.

**Hinweis:** Bis Version 3 ist das Feature eher experimentell. Daher funktionierten auch nur die vordefinierten Formatter. Mit Version 3 gibt man keinen Typ sondern die Formatter-Klasse an, so dass man auch eigene Aufbereitungen injizieren kann.

## Exkurs: Was passiert da genau?

Der Formatter implementiert eigentlich nur eines der ```FormatterInterface```s. 

Diese liegen alle in ```FriendsOfRedaxo\MediapoolExif\Formatter\Interface``` und sind die folgenden:
- ```ArrayFormatterInterface``` für eine Array-Rückgabe (z.B. bei Geo)
- ```StandardFormatterInterface``` für eine String-Rückgabe. Am Namen erkennt man schon: Das sollte der Standard sein.
- ```FormatterInterface``` für eine generische Rückgabe (```mixed```). Das wird nur Parameter-Typisierungen verwendet. 

Es muss nur die Methode ```format()``` implementiert werden, die die Formatierung vornimmt.

> [!NOTE]
> In Version 3.0 musste man von der abstrakten Klasse ```FriendsOfRedaxo\addon\MediapoolExif\Format\FormatInterface``` ableiten. Dort hatte man in der Methode ```format``` zugriff auf ```$this->data```. Mit der neuen Variante kann man den Namen des Daten-Arrays selber bestimmen.

Beim Upload eines Bildes werden z.B. die Geo-Daten direkt ausgelesen und gespeichert. An der Stelle kommt der (vordefinierte) Geo-Formatter zum Einsatz.

```php
use FriendsOfRedaxo\MediapoolExif\Format\FormatInterface;

$media = rex_media::get($filename);
$exif = Exif::get($media);

try {
//	$coordinates = FormatInterface::get($exif, 'Geo')->format(); // v2, übergabe Typ 'Geo'
	$coordinates = FormatInterface::get($exif, Geo::class)->format();
	$exif['GPSCoordinatesLat'] = $coordinates['lat'];
	$exif['GPSCoordinatesLong'] = $coordinates['long'];
} catch (Exception $e) {
	//no GPS Data, nothing to to
}
```

## In Modulen und Templates

Der Aufruf von ```FormatInterface::get()``` ist zur einfacheren Nutzung in die Funktion ```Exif::format()``` gekapselt. Somit kann man das oben genutzte Beispiel zum Formatieren der Geo-Daten in Templates und Modulausgaben einfacher bzw. kürzer formulieren:

```php
use FriendsOfRedaxo\MediapoolExif\Exception\InvalidFormatExcption;
use FriendsOfRedaxo\MediapoolExif\Exif;
use FriendsOfRedaxo\MediapoolExif\Formatter\Geo;

$media = rex_media::get($filename);
$exif = Exif::get($media);
$geo = '';
try {
//	$geo = $exif->format('Geo'); // v2 Typ 'Geo' wird übergeben.
	$geo = $exif->format(Geo::class);// v3 Formatter-Klasse wird übergeben
	print '<pre>';
	var_dump($geo);
	print '</pre>';
} catch (InvalidFormatExcption $e) {
	echo $e->getFormat().' unbekannt.';
} catch (Exception $e) {
//	var_dump($e->getMessage());
	echo 'keine GEO-Daten';
}

```
Ausgabe:

```
rex:///template/1:39:
array (size=2)
  'lat' => string '51.060089' (length=9)
  'long' => string '7.122339' (length=8)
```

## Format-Parameter

Beispielsweise in den Kameradaten werden einige Nummern als Fließkommazahl abgebildet, die man aber eher in Bruch-Ansicht kennt. Als Bespiel lässt sich hier die Auslösezeit (Shutterspeed) nennen. Gespeichert wird der Wert ```0.016666666666667```, man kennt aber eher ```1/60s```.

Darum gibt es den Format-Parmater, mit dem man festlegen kann, ob man Rohdaten oder aufbereitete, lesbare Daten haben möchte.

Hier ein Beispiel zur Demonstration:

```php
use FriendsOfRedaxo\MediapoolExif\Enum\Format;
use FriendsOfRedaxo\MediapoolExif\Formatter\Camera;

$media = rex_media::get($filename);
$exif = Exif::get($media);

try {
//	var_dump($exif->format('Camera', Format::READABLE)); //v2: Typ-Name wird übergeben
	var_dump($exif->format(Camera::class, Format::READABLE));
} catch (InvalidFormatExcption $e) {
	echo $e->getFormat().' unbekannt.';
} catch (Exception $e) {
	var_dump($e->getMessage());
}
```

Ausgabe:

```
rex:///template/1:36:
array (size=6)
  'make' => string 'Canon' (length=5)
  'model' => string 'Canon EOS 80D' (length=13)
  'iso' => int 100
  'aperture' => string 'f/5.6' (length=5)
  'exposure' => string '1/60 s' (length=6)
  'length' => string '49 mm' (length=5)
```

