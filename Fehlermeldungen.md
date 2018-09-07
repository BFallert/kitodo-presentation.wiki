# Fehlermeldungen
## Bildbearbeitung wird nicht angezeigt
In der Html-Ansicht (in Developertools von Chrom) ist folgender Code zu sehen: 

    <li class="tx-dlf-toolsImagemanipulation_li">
        <div class="tx-dlf-toolsImagemanipulation">
            <span class="tx-dlf-tools-imagetools deactivate" 
                  id="tx-dlf-tools-imagetools" 
                  data-dic="imagemanipulation-on:Bildbearbeitung an;imagemanipulation-off:Bildbearbeitung aus;reset:Zurücksetzen;saturation:Sättigung;hue:Färbung;contrast:Kontrast;brightness:Helligkeit;invert:Farbinvertierung"
                  title="Bildbearbeitung wird nicht unterstützt">
            </span>
        </div>
    </li>

Anhand von `title="Bildbearbeitung wird nicht unterstützt"` ist zu erkennen das die Bildbearbeitung nicht unterstützt wird.
### Abhilfe
In dem Plugin "DLF: Seitenansicht" muss ein Haken bei "Internen Proxy verwenden" gesetzt sein, dann wird die Bildbearbeitung unterstützt.

### Seiteneffekt
Kann Seiteneffekte beim Einsatz eines Imageservers verursachen, dort muss dieser Eintrag ggf. ausgeschaltet werden.