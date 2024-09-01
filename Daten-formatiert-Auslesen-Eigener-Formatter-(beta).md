# Eigener Formatter
Ab Version 3 kann man eigene Formatter implementieren. Das kommt daher, weil man ab dann die Klasse angeibt, die verwendet werden soll.

Wichtig ist nur, dass sie von der Klasse  ```FriendsOfRedaxo\addon\MediapoolExif\Format\FormatInterface``` ableitet und somit verpflichtend die Methode ```format``` implementiert.

Beispiel: ```DateTime``` (in der Beispieldatei mit `2019:03:01 13:03:02` befüllt)

Formatter:

```php
//Datei redaxo/src/addons/project/lib/Exif/MyFormatter.php
namespace Project\Exif;

use FriendsOfRedaxo\addon\MediapoolExif\Enum\Format;
use FriendsOfRedaxo\addon\MediapoolExif\Format\FormatInterface;

class MyFormatter extends FormatInterface
{
   public function format(): string
   {
      $value = $this->data['DateTime'];//2019:03:01 13:03:02
      switch ($this->format) {
         case Format::RAW:
            //Rohdaten-Formatierung
            $result = $this->data['DateTime'];//2019:03:01 13:03:02
            break;
         case Format::READABLE:
            //Ausgabe/Aufbereitung
            $result = date('d.m.Y H:i:s', strtotime($this->data['DateTime'])); //01.03.2019 13:03:02
            break;
      }

      // Hier könnten noch weitere Aufbereitungen passieren.

      return $result;
   }
}
```

Im Template, Block oder sonstwo:

```php
use FriendsOfRedaxo\addon\MediapoolExif\Enum\Format;
use FriendsOfRedaxo\addon\MediapoolExif\Exif;
use Project\Exif\MyFormatter;

$media = rex_media::get($filename);
$exif = Exif::get($media);

?>

<pre>
Rohdaten:
<?php var_dump($exif->format(MyFormatter::class, Format::RAW));?>

Readable:
<?php var_dump($exif->format(MyFormatter::class, Format::READABLE));?>
</pre>
```

Ausgabe:

```
Rohdaten:
string(19) "2019:03:01 13:03:02"

Readable:
string(19) "01.03.2019 13:03:02"
```

