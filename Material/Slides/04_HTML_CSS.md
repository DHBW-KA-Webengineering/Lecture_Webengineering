---
title: "Webengineering I - HTML & CSS"
subtitle: "How to Center a \\<div/\\> online (fast)"
topic: "Webengineering_1_1_4"
author: "Silas Schnurr"
theme: "metropolis"
fonttheme: "structurebold"
fontsize: 12pt
urlcolor: BrickRed
linkcolor: BrickRed
aspectratio: 169
lang: de-DE
numbersections: true
plantuml-format: svg
toc: true
section-titles: true
...

# HTML Grundlagen

## Grundlagen

**H**yper**t**ext **M**arkup **L**anguage

- Auszeichnungssprache: Beschreibt **Struktur** und **Inhalt**
- Erste Version: Tim Berners-Lee - CERN 1990er
  - Tim Berners-Lee = "Erfinder" des Web: HTTP, HTML, URL, Webbrowser
  - Weiterentwicklung durch World Wide Web Consortium (W3C)

## Grundstruktur

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Titel</title>
    <meta charset="utf-8" />
  </head>
  <body>
    <!-- Kommentar -->
    <p>Inhalt (Absatz)</p>
  </body>
</html>
```

## Grundstruktur

- Dateiendung: `.html`, `.htm`
- `<!DOCTYPE html>`: Angabe des Dokumententyps, Browser verstehen das Dokument auch ohne
- 2 Komponenten
  - **Head**: Metadaten, z.B. Titel, Encoding, Scripte
  - **Body**: eigentlicher Inhalt

## Syntax

- HTML-Elemente ("Tags") bestehen i.d.R. aus Start- und End-Tag
  - Öffnender Tag `<ELEMENT>`
  - Inhalt
  - Schließender Tag `</ELEMENT>`
  - Ausnahmen für z.B. Zeilenumbruch `<br>`, müssen nicht geschlossen werden
- HTML-Dokument ist eine Sammlung solcher Tags (mit einigen Regeln für die Verschachtelung)
- Inhalt der Seite innerhalb des `<body>`-Tags

## Syntax - Attribute

- Tags können mit **Attributen** angereichert werden
- Key-Value Paare
- Angabe im öffnenden Tag
- `<ELEMENT ATTRIBUT="VALUE"> ... </ELEMENT>`
- Nutzbarkeit abhängig vom Tag

## Head

- Umschlossen mit `<head>`-Tag
- Möglicher Inhalt
  - `<title>` Titel der Seite, darf nur einmal vorkommen
  - `<meta>` beliebige Metadaten (als Attribute)
  - `<link>` Links zu verwandten Ressourcen, z.B. Stylesheets
  - `<style>` direkte Angabe von **CSS**-Styles
  - `<script>` **JavaScript**-Code oder Link auf einzubindendes Script
- In der Regel wird zumindest ein Titel und der Zeichensatz (Charset = Codierung) angegeben
  ```html
  <meta charset="utf-8" /> <title>Titel</title>
  ```

## Body

- Umschlossen mit `<body>`-Tag
- Alle Elemente im Body können vom Browser dargestellt werden
- Schachtelung:
  - `<tag1><tag2>Inhalt</tag2></tag1>`
  - \rightarrow{} Tags müssen in der richtigen Reihenfolge geschlossen werden
  - `<tag1><tag2>Inhalt</tag1></tag2>` \rightarrow{} geht nicht!
  - Inline Elemente können keine Block Elemente enthalten

# HTML Elemente

## Inline + Block Elemente

- Inline Element: (`<a>, <em>, <span> ...`)
  - Anzeige in einer Zeile, kein Zeilenumbruch für folgende Elemente
  - Beispiel:
    - `<em>Text 1</em><span>Text 2</span>`
    - \rightarrow{} _Text 1Text 2_
- Block Element: (`<p>, <div>, <section>, ...`)
  - Anzeige als "Block", jedes Element eine neue Zeile
  - Beispiel:
    - `<p>Absatz 1</p><p>Absatz 2</p>`
    - \rightarrow{} Absatz 1
      Absatz 2

## Elemente: Überschriften

- `<h1>...</h1>` bis `<h6></h6>` (h = headline)
- Block-Elemente
- Absteigende Wichtigkeit, Standardmäßig entsprechende Darstellung im Browser

![](./media/HTML_headings_default.png){height=55%}

## Elemente: Absätze

- `<p>...</p>` (p = paragraph)
- Block-Element + Abstand davor und danach

![](./media/HTML_paragraph_default.png){height=68%}

## Elemente: Hyperlinks

- `<a href="https://lukaspanni.de">...</a>` (a = anchor)
- Inline-Element, Standarddarstellung: blau und unterstrichen
- `href`-Attribut zur Angabe der Ziel-URL
  - relative URLs möglich:
    - `./` gleiches Pfadsegment (auf Seite abc.de/xyz/1.html führt der Link `./2.html` zu **abc.de/xyz/2.html**)
    - `../` Eltern-Segment (gleiches Beispiel, Link `../2.html` führt zu **abc.de/2.html**)
- Inhalt des Tags als angezeigter Link

## Elemente: Zeilenumbruch + Trennlinie

- `<br>` (br = break)
  - Zeilenumbruch, nachfolgende Elemente in nächster Zeile

- `<hr>` (hr = horizontal ruler)
  - Horizontale Trennlinie

![](./media/HTML_break_hr.png){height=70%}

## Elemente: Hervorhebungen

- `<em>` (em = emphasis)
  - Einfache Hervorhebung
  - Darstellung standardmäßig: _kursiv_
- `<strong>`
  - Stärkere Hervorhebung
  - Darstellung standardmäßig: **fett**

![](./media/HTML_emphasis.png){height=70%}

## Elemente: Fett / Kursiv

- Fett lässt sich auch über `<b>` (b = bold) erreichen
- Kursiv über `<i>` (i = italics)
- `<strong>` und `<em>` sind i.d.R. vorzuziehen!
  - Semantische Bedeutung: strong = "strong importance", em = "stressed emphasis"
  - \rightarrow{} Trennung von Inhalt + Struktur und Darstellung

## Elemente: Hoch- / Tiefstellung

- `<sup>` (superscript)
  - Hochstellung
- `<sub>` (subscript)
  - Tiefstellung

![](./media/HTML_sup_sub.png){height=70%}

## Elemente: Auswahl semantischer Elemente

- Bereits behandelt: `<em>` / `<strong>`
- Weitere Elemente mit vorwiegend **semantischer Bedeutung**
  - `<article>`: in sich geschlossener Artikel (unabhängig von anderem Inhalt der Seite)
  - `<section>`: Abschnitt einer Seite, wenn kein besser geeignetes semantisches Element existiert
  - `<header>`: Abschnitt mit einleitendem Inhalt
  - `<footer>`: Fußzeile, z.B. mit Angabe von Autor, Copyright etc.

## Elemente: Listen

- `<ul>`: Unsortierte Liste (ul = unordered list)
  - Standarddarstellung: Aufzählungspunkte
- `<ol>`: Sortierte Liste (ol = ordered list)
  - Standarddarstellung: Nummeriert mit arabischen Ziffern
- `<li>`: Listenelement (li = list item)

## HTML Globale Attribute

- Recap: Tags können mit Attributen (Key-Value Paare) angereichert werden
- Attribute abhängig vom Tag
  - Einige global verfügbar: [Universalattribute](https://wiki.selfhtml.org/wiki/HTML/Attribute#Universalattribute)
- Wichtige Universalattribute
  - `id` - eindeutiger Identifier für Element (z.B. Zugriff über `#ID` in URL)
  - `class` - Klasse von gleichartigen Elementen, Liste von Klassen (Leerzeichengetrennt)
  - `hidden` - Elemente verstecken
  - `style` - Inline CSS-Style

## Elemente: Tabellen

- Tabelle (`<table>`) besteht aus "Unter-Elementen"
  - `<tr>`: Zeile (tr = table row)
  - `<td>`: Zelle (td = table data)
  - `<th>`: Kopfzeile (th = table header)

## Elemente: Tabellen

```html
<table>
  <tr>
    <th></th>
    <th>Spalte 1 Überschrift</th>
    <th>Spalte 2 Überschrift</th>
  </tr>
  <tr>
    <th>Zeile 1 Überschrift</th>
    <td>Zeile 1 Inhalt 1</td>
    <td>Zeile 1 Inhalt 2</td>
  </tr>
  ...
</table>
```

## Elemente: Tabellen

![](./media/HTML_simple_table.png)

## Elemente: Tabellen - Border

- Attribut `border` steuert die Umrandung
  - Standardwert: 0 \rightarrow{} kein Rand
  - Wert x > 0: Rand mit x Pixeln

![](./media/HTML_table_border.png){width=70%}

## Elemente: Tabellen - Col/Rowspan

- Attribut `colspan` für Zusammenfassung mehrerer _Spalten_
- Attribut `rowspan` für Zusammenfassung mehrerer _Zeilen_

## Elemente: Tabellen - Colspan/Rowspan

```html
<table border="1">
  <tr>
    <td>1-1</td>
    <td>1-2</td>
    <td>1-3</td>
    <td>1-4</td>
  </tr>
  <tr>
    <td>2-1</td>
    <td>2-2</td>
    <td>2-3</td>
    <td>2-4</td>
  </tr>
  <tr>
    <td>3-1</td>
    <td>3-2</td>
    <td>3-3</td>
    <td>3-4</td>
  </tr>
  <tr>
    <td>4-1</td>
    <td>4-2</td>
    <td>4-3</td>
    <td>4-4</td>
  </tr>
</table>
```

## Elemente: Tabellen - Colspan/Rowspan

![](./media/HTML_table_span_nospan.png){height=90%}

## Elemente: Tabellen - Colspan/Rowspan

```html
<table border="1">
  <tr>
    <td>1-1</td>
    <td>1-2</td>
    <td>1-3</td>
    <td>1-4</td>
  </tr>
  <tr>
    <td colspan="4">2-1 - 2-4</td>
  </tr>
  <tr>
    <td>3-1</td>
    <td>3-2</td>
    <td>3-3</td>
    <td>3-4</td>
  </tr>
  <tr>
    <td colspan="2">4-1 - 4-2</td>
    <td>4-3</td>
    <td>4-4</td>
  </tr>
</table>
```

## Elemente: Tabellen - Colspan/Rowspan

![](./media/HTML_table_span_colspan.png){height=90%}

## Elemente: Tabellen - Colspan/Rowspan

```html
<table border="1">
  <tr>
    <td>1-1</td>
    <td rowspan="2">1-2 - 2-2</td>
    <td>1-3</td>
    <td>1-4</td>
  </tr>
  <tr>
    <td>2-1</td>
    <td>2-3</td>
    <td rowspan="3">2-4</td>
  </tr>
  <tr>
    <td>3-1</td>
    <td>3-2</td>
    <td>3-3</td>
  </tr>
  <tr>
    <td>4-1</td>
    <td>4-2</td>
    <td>4-3</td>
  </tr>
</table>
```

## Elemente: Tabellen - Colspan/Rowspan

![](./media/HTML_table_span_rowspan.png){height=90%}

## Elemente: Bilder

- `<img src="..." />`: Bild (img = image)
- `src`-Attribut (src = source) ist eine URL zu einer Bilddatei
  - Browser muss URL abrufen können, URL darf auf andere Webseite verweisen
  - `crossorigin`-Attribut zur Steuerung, inwiefern eventuell benötigte Anmeldedaten mit dem Request gesendet werden
  - \rightarrow{} mehr dazu in einer weiteren Vorlesung, Stichwort: CORS
- Attribute `width` und `height` zur Angabe von Breite / Höhe

## Sonderzeichen

- Insbesondere in HTML genutzte Zeichen (`<`, `>`, ...) müssen codiert werden
- HTML-Entitäten: `&#CODE;` oder `&NAME;`
  - `&lt;` / `&#60;` = `<`
  - `&gt;` / `&#62;` = `>`
  - ... \rightarrow{} [MDN](https://developer.mozilla.org/en-US/docs/Glossary/Entity)

## URL Sonderzeichen

- URLs dürfen nur bestimmte Zeichen enthalten
  - z.B. haben `/`, `#`, `?` eine definierte Funktion
  - Auch andere Sonderzeichen sind nicht erlaubt
- Codierung von Sonderzeichen Byteweise in Hexadezimaler Schreibweise:
  - `%20`= Leerzeichen, ASCII 0x20 = 32
  - `%2F` = `/`, ASCII 0x2F = 47
  - Nicht-ASCII Sonderzeichen (z.B. UTF-8): `%E2%82%AC` = `€`
  - Alternativ mit vorgestelltem u und UTF-16-Zahl: `%u20AC` = `€`

## Ressourcen

- [MDN](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [W3Schools](https://www.w3schools.com/html/default.asp)
- [SelfHTML](https://wiki.selfhtml.org/wiki/HTML/Tutorials/Einstieg)

# HTML Formulare

## Formulare Beispiele

![](./media/HTML_Form_1.png){height=80%}

## Formulare Beispiele

![](./media/HTML_Form_2.png)

Wie kommen die Daten zum Server?

## Wiederholung HTTP Kommunikation

### Abruf HTML-Seite

```{.plantuml height=60%}
Browser->Server : → GET URL
Server->Browser : → HTML-Response
Browser->Browser : Anzeige Webseite
```

## Versenden eines Formulars (POST)

```{.plantuml height=80%}
...
Browser->Browser : Formular Ausfüllen
Browser->Server : POST URL; Body: Formulardaten
```

## Versenden eines Formulars (GET)

```{.plantuml height=80%}
...
Browser->Browser : Formular Ausfüllen
Browser->Server : GET ...?param=value&param2=value2
```

## Versenden eines Formulars

- Durch Submit-Action (meist Button) wird neuer HTTP-Request ausgelöst
  - HTTP-Request enthält Formulardaten
  - Formular wird an URL gesendet, die im `action`-Attribut des `form`-Elements angegeben ist
- Meist wird `POST` verwendet
  - Übertragung der Daten im **Body**
  - Bei `GET`: Übertragung der Daten in den Query-Parametern der **URL**
  - Verwendung von `GET` verletzt die HTTP-Semantik (Abruf von Daten) in vielen Fällen! Ausnahme z.B. Suchformulare

## Syntax - Formulare

- `<form>`
  - Umschließt einzelne Eingabefelder
  - `action`-Attribut: Ziel-URL
  - `method`-Attribut: HTTP-Methode: `GET`/`POST`
  - `enctype`-Attribut: Kodierung: `application/x-www-form-urlencoded` (Standard), `multipart/form-data` (z.B. für Datei-Upload)

## Syntax - Eingabefelder

- `<input>`-Element
  - Eingabefeld, Art und Funktion von Attributen abhängig
  - `type`-Attribut: Art des Eingabefelds
  - `name`-Attribut: Name des Eingabefelds, ohne wird das Feld nicht übertragen!
  - `value`-Attribut: Vorausgefüllter Wert
  - `placeholder`-Attribut: Platzhalter, ähnlich wie `value`, aber nicht als Wert übertragen
  - `required`-Attribut: Pflichtfeld
  - `disabled`-Attribut: Deaktiviertes Feld
  - `autofocus`-Attribut: Fokus beim Laden der Seite
  - `autocomplete`-Attribut: Autocomplete aktivieren/deaktivieren

## Syntax - Eingabefelder

```html
<form method="get" action="https://google.de">
  <input name="q" />
</form>
```

Absenden über `Enter` notwendig

![](./media/HTML_simple_form.png){height=20%}
![](./media/HTML_simple_form_result.png){height=20%}

## Eingabefelder - Typen

```html
<form method="post" action="">
  <input type="text" />
  <input type="password" />
  <input type="number" />
  <input type="date" />
  <input type="time" />
  <input type="color" />
</form>
```

Noch weitere, siehe [MDN/input#input_types](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#input_types)

## Eingabefelder - Typen

![](./media/HTML_inputs.png)

## Eingabefelder - wichtige Attribute

```html
<form method="post" action="">
  <input placeholder="Hier ist Text einzutragen" />
  <input value="Hier ist Text vorausgefüllt" />
  <input required />
  <!-- Ohne dieses Feld kann das Formular nicht abgeschickt werden -->
  <input maxlength="3" />
  <input disabled />
</form>
```

## Eingabefelder - wichtige Attribute

![](./media/HTML_input_attributes.png){height=50%}

## Eingabefelder - Auswahlliste

```html
<form method="post" action="">
  <select name="test">
    <option value="1">Option 1</option>
    <option value="2">Option 2</option>
    <option value="3">Option 3</option>
  </select>
</form>
```

## Eingabefelder - Auswahlliste

![](./media/HTML_input_select.png)

`value`-Attribut der gewählten Option wird als Wert für das Feld mit dem `name`-Attribut des `select`-Elements übertragen

## Eingabefelder - Datei-Upload

```html
<form method="post" action="" enctype="multipart/form-data">
  <input type="file" name="file" />
</form>
```

![](./media/HTML_file_upload.png)

## Eingabefelder - Datei-Upload

- `enctype`-Attribut des `form`-Elements muss auf `multipart/form-data` gesetzt werden!
  - Ansonsten wird nur der Dateiname übertragen
- `accept`-Attribut des `input`-Elements kann verwendet werden, um bestimmte Dateitypen zu erlauben
  - `accept="image/*"`: Alle Bildtypen
  - `accept="image/png"`: Nur PNG-Bilder
  - `accept=".png,.jpg"`: Nur PNG- oder JPG-Bilder
  - `accept="*"`: Alle Dateitypen, oder Attribut weglassen
- `multiple`-Attribut des `input`-Elements erlaubt das Hochladen mehrerer Dateien

## Formulare - Buttons

- `<button>`-Element
  - `type`-Attribut: `submit`, `reset`, `button`
  - Inhalt des Elements als Beschriftung
- `<input>`-Element
  - `type`-Attribut: `submit`, `reset`
  - `value`-Attribut als Beschriftung
  - Automatische Lokalisierung der Beschriftung

- `submit`: Formular absenden
- `reset`: Formular zurücksetzen, alle Felder auf Standardwerte
- `button`: Keine vordefinierte Funktion, über JavaScript nutzbar

## Formulare - Submit

```html
<form method="post" action="">
  <input type="submit" /><br />
  <button type="submit">Submit-Button</button>
</form>
```

![](./media/HTML_submit.png){height=20%}

Kein wirklicher Unterschied, Buttons sind meist vorzuziehen und können besser gestaltet werden.

Verwendung des Button-Attributs ist außerdem semantisch korrekter.

## Formulare - Labels

- `<label>`-Element
  - `for`-Attribut: Verweis auf `id`-Attribut eines anderen Elements
  - Inhalt des Elements als Beschriftung

```html
<form method="post" action="">
  <label for="test">Test</label>
  <input id="test" name="test" />
  <input type="submit" />
</form>
```

![](./media/HTML_form_label.png){height=10%}

## Formulare - Gruppierung

- `<fieldset>`
  - Umschließt mehrere Eingabefelder
- `<legend>`
  - Beschriftung für `<fieldset>`

```html
<form method="post" action="">
  <fieldset>
    <legend>Kontaktdaten</legend>
    <input name="vorname" placeholder="Vorname" />
    <input name="nachname" placeholder="Nachname" />
  </fieldset>
</form>
```

## Formulare - Gruppierung

![](./media/HTML_fieldset.png)

# CSS Grundlagen

## Grundlagen

**C**ascading **S**tyle **S**heets

- Stylesheet-Sprache: Beschreibung von Darstellung und Layout
- Trennung von Inhalt (HTML) und Darstellung (CSS)
- "Cascading": Kaskadierung von Stylesheets
  - Kombination von Stylesheets
  - Überschreibung von Regeln
- Stylesheets werden vom Browser interpretiert und ergeben mit HTML das Layout der Webseite

## Syntax

- **Deklaration**: Paar aus Eigenschaft (Property) und Wert (Value)
  - `color: red;`
  - `font-size: 12px;`
- **Deklarationsblock**: Sammlung von zusammengehörigen Deklarationen
  ```css
   {
    color: red;
    font-size: 12px;
  }
  ```
- **Selektor**: Element, auf das sich eine Deklaration / ein Deklarationsblock bezieht
- Kombination aus Selektor und Deklarationsblock: **_Ruleset_**

## Selektoren

- Universal-Selektor `*` \rightarrow{} alle Elemente
- Elementname `p` \rightarrow{} alle `<p>`-Elemente
- Klassenname `.class` \rightarrow{} alle Elemente, bei denen das `class`-Attribut den Wert `class` **enthält**
  - Mehrere Klassen in HTML: `class="class1 class2 class3"`
  - Würde von `.class` und `.class2` und `.class3` selektiert werden
- ID `#id` \rightarrow{} alle Elemente, bei denen das `id`-Attribut den Wert `id` hat
  - IDs sollten eindeutig pro HTML-Dokument sein

## Selektoren

- Attribute `[attr]` \rightarrow{} alle Elemente, bei denen das Attribut `attr` existiert
- Attribut mit Wert `[attr="value"]` \rightarrow{} alle Elemente, bei denen das Attribut `attr` exakt den Wert `value` hat
  - Wert beginnt mit: `[attr^="value"]` \rightarrow{} alle Elemente, bei denen das Attribut `attr` mit `value` _beginnt_
  - Wert endet mit: `[attr$="value"]` \rightarrow{} alle Elemente, bei denen das Attribut `attr` mit `value` _endet_
  - Wert enthält: `[attr*="value"]` \rightarrow{} alle Elemente, bei denen das Attribut `attr` den Wert `value` _enthält_

siehe auch [selfhtml.org](https://wiki.selfhtml.org/wiki/CSS/Tutorials/Selektoren/einfacher_Selektor#Attributselektor)

## Eigenschaften

- Komplette Liste: [CSS Properties](https://www.w3schools.com/cssref/index.php)
- Wichtige Eigenschaften
  - `color`: Textfarbe
  - `background-color`: Hintergrundfarbe
  - `font-size`: Schriftgröße
  - `font-weight`: Schriftstärke
  - `margin`: Abstand zum Nachbarelement (`top right bottom left`, Als Ersatz für `margin-...`)
  - `padding`: Abstand vom Rand des Elements zum Inhalt (`top right bottom left`)
  - `border`: Rahmen um das Element (`width style color`, Als Ersatz für `border-...`)

## Vererbung

- Rulesets werden vom Selektor auf Kind-Elemente vererbt:
  ```css
  body {
    color: red;
  }
  ```
  \rightarrow{} Alle Kind-Elemente des `body` (=gesamtes HTML Dokumente) bekommen standardmäßig roten Text

## Einbindung in HTML

- Inline-Style: Angabe im `style`-Attribut
  ```html
  <p style="color: red;">Hallo Welt</p>
  ```
- Header-Style: Angabe im `<style>`-Element im `<head>`
  ```html
  <style>
    p {
      color: red;
    }
  </style>
  ```
- Externes Stylesheet: Verweis über `<link>`-Element im `<head>`
  ```html
  <link rel="stylesheet" href="style.css" />
  ```

# CSS Fortgeschritten

## Kombination von Selektoren

- Verschiedene Möglichkeiten der Kombination
  - `A, B` \rightarrow{} Alle Elemente, die entweder mit `A` **oder** mit `B` selektiert werden
  - `AB` \rightarrow{} Alle Elemente, die mit `A` **und** mit `B` selektiert werden
  - `A B` \rightarrow{} Alle Elemente, die mit `B` selektiert werden und ein **transitives** Kind (auch Nachfahre genannt) von `A` sind
  - `A > B` \rightarrow{} Alle Elemente, die mit `B` selektiert werden und ein **direktes** Kind von `A` sind
  - `A + B` \rightarrow{} Alle Elemente, die mit `B` selektiert werden und **direkt** nach `A` stehen (direkte Nachbarelemente)
  - `A ~ B` \rightarrow{} Alle Elemente, die mit `B` selektiert werden und nach `A` stehen

siehe auch [selfhtml.org](https://wiki.selfhtml.org/wiki/CSS/Tutorials/Selektoren/Kombinator)

## Pseudoklassen

- Klassen, die nicht im HTML-Code angegeben werden, sondern vom Browser gesetzt werden
  - Werden direkt an Selektor angehängt (z.B. `p:hover`)
- Wichtige Pseudoklassen
  - `:hover` \rightarrow{} Mauszeiger ist aktuell über Element
  - `:active` \rightarrow{} Element wird aktuell angeklickt
  - `:focus` \rightarrow{} Element hat aktuell den Fokus (z.B. durch Tabulator-Taste oder Mausklick)

## Struktur-Pseudoklassen

- Beziehen sich auf die Struktur des HTML-Dokuments
  - `:first-child` \rightarrow{} Element ist das erste Kind seines Elternelements
  - `:last-child` \rightarrow{} Element ist das letzte Kind seines Elternelements
  - `:nth-child(n)` \rightarrow{} Element ist das `n`-te Kind seines Elternelements
    - `n` kann auch als Formel angegeben werden: `2n+1` \rightarrow{} Alle ungeraden Kindelemente
  - Analog für den Typ des Elements: `:first-of-type`, `:last-of-type`, `:nth-of-type(n)`

## Maßeinheiten

- Absolute Maßeinheiten
  - `px` \rightarrow{} Pixel
  - `cm` \rightarrow{} Zentimeter
  - `mm` \rightarrow{} Millimeter
- Relative Maßeinheiten
  - `em` \rightarrow{} ungefähre Breite des Buchstaben `M`, abhängig von Schriftart und Größenfestlegung des Elternelements
  - `rem` \rightarrow{} wie `em`, aber nicht vom Elternelement abhängig, sondern vom Root-Element
  - `vw` \rightarrow{} prozentualer Anteil der Breite des Viewports
  - `vh` \rightarrow{} prozentualer Anteil der Höhe des Viewports

## CSS Maßeinheiten

- Relative Maßeinheiten sind zu bevorzugen
  - Skalieren mit der Schriftgröße
  - Skalieren mit der Bildschirmgröße \rightarrow{} responsives Design, mobile Webseiten

## CSS Box-Modell

- CSS betrachtet alle HTML-Elemente als rechteckige Boxen
- Der Inhalt (Content) wird jeweils umschlossen von:
  - Padding: Abstand zum Rand
  - Border: Rahmen um das Element
  - Margin: Abstand zum Nachbarelement
- Die Gesamtgröße bei der Darstellung eines Elements ergibt sich aus der Summe von Inhalt, Padding, Border und Margin

## CSS Box-Modell

![Box-Modell](./media/Boxmodell-detail.png)

## CSS Box-Modell

- CSS-Eigenschaften
  - `width` / `height`: Breite / Höhe des **Inhalts**
  - `padding-top` / `padding-right` / `padding-bottom` / `padding-left`
    - Kurzschreibweise: `padding: 10px 20px 30px 40px;` \rightarrow{} `top right bottom left`
  - Analog für `margin`
  - `border`: Rahmen um das Element
    - Kurzschreibweise: `border: 1px solid black;` \rightarrow{} `width style color`

## CSS Box-Modell Größe

- `width` und `height` beziehen sich nicht auf die Gesamtgröße
  - Bei `width: 100px;` \rightarrow{} Gesamtgröße = 100px + Padding + Border + Margin
  - Kann zu unerwarteten Ergebnissen führen
- `overflow` Eigenschaft steuert das Verhalten, wenn der Inhalt "zu groß" ist
  - `auto`: Browser entscheidet
  - `hidden`: Inhalt wird abgeschnitten
  - `scroll`: Scrollbalken wird angezeigt
  - `visible`: Inhalt wird über den Rand hinaus angezeigt

## CSS Box-Modell Rahmen

- Kurzschreibweise `width style color` wie oben beschrieben
  - `style`: Darstellung des Rahmens (`solid`, `dotted`, `dashed`, `double`, ...)
- `border-radius`: Ecken abrunden
  - `border-radius: 10px;` \rightarrow{} Alle Ecken werden mit einem Radius von 10px abgerundet
  - `border-radius: 10px 20px 30px 40px;` \rightarrow{} `top-left top-right bottom-right bottom-left`
- `border-collapse`: benachbarte Rahmen zusammenfassen, Werte `collapse` und `separate`

## Positionierung - `position`

- Verschiedene Möglichkeiten Elemente zu positionieren
- Einfache Positionierung mit `position` Eigenschaft
  - `absolute`: Position bezogen auf Rand des nächsten Elternelements bei dem `position` nicht `static` ist
  - `relative`: Position relativ zur Anfangsposition (relative Verschiebung)
  - `fixed`: Position bezogen auf den Viewport

## Positionierung - `z-index`

- "Dreidimensionale" Positionierung
- `z-index` gibt die relative "Tiefe" eines Elements an
  - Elemente mit höherem `z-index` werden über Elementen mit niedrigerem `z-index` dargestellt
  - `z-index` kann auch negativ sein

## Positionierung - Flexbox

- Layout-Modell, das Elemente in Zeilen/Spalten anordnet
- Elemente können sich dynamisch anpassen
  - Wachsen (flex) bei verfügbarem Platz
  - Schrumpfen (shrink) bei zu wenig Platz
- Macht responsive Layouts deutlich einfacher

## Positionierung - Flexbox Grundbegriffe

![Flexbox Grundlagen](https://css-tricks.com/wp-content/uploads/2018/11/00-basic-terminology.svg)

## Positionierung - Flexbox Container

- Wird die CSS-Eigenschaft `display` auf `flex` gesetzt, wird das Element zum **Flex-Container** und alle Kind-Elemente zu **Flex-Items**
- Flex-Container selbst verhält sich gegenüber anderen Elementen wie ein Block-Element
  - `inline-flex`, damit der Container sich wie ein Inline-Element verhält

## Positionierung - Flexbox Container

- Eigenschaften für den Container
  - `flex-direction`: Anordnung der Elemente (Festlegung der Hauptachse) \rightarrow{} `row` / `column`, oder jeweils `-reverse`
  - `flex-wrap`: Verhalten bei zu wenig Platz \rightarrow{} `nowrap`, `wrap`
  - `justify-content`: Ausrichtung der Elemente auf der Hauptachse \rightarrow{} `flex-start`, `flex-end`, `center`, `space-between`, `space-around`

## Positionierung - Flexbox Container `justify-content`

![CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/wp-content/uploads/2018/10/justify-content.svg){height=90%}

## Positionierung - Flexbox Container

- Eigenschaften für den Container
  - `align-items`: Ausrichtung der Elemente auf der Querachse \rightarrow{} `flex-start`, `flex-end`, `center`, `baseline`, `stretch`

## Positionierung - Flexbox Container `align-items`

![CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/wp-content/uploads/2018/10/align-items.svg){height=85%}

## Positionierung - Flexbox Items

- Eigenschaften für die Items:
  - `order`: Reihenfolge der Elemente überschreiben
  - `flex-grow`: Erlaubt Element zu wachsen, wenn Platz vorhanden ist
    - Alle Elemente mit gleicher `flex-grow`-Eigenschaft wachsen gleichmäßig
    - Alle Elemente `flex-grow: 1` \rightarrow{} Verfügbarer Platz wird gleichmäßig aufgeteilt
  - `flex-shrink`: Wie `flex-grow`, aber fürs Schrumpfen

![](https://css-tricks.com/wp-content/uploads/2018/10/flex-grow.svg){height=50%}

## Positionierung - Flexbox Items

- Eigenschaften für die Items:
  - `flex-basis`: Breite des Elements, bevor zusätzlicher Platz verteilt wird
  - `flex`: Kurzschreibweise für `flex-grow`, `flex-shrink` und `flex-basis`, (setzt nur `flex-basis` wenn nur ein Wert mit Maßeinheit angegeben wird!)
    - **Kurzschreibweise wird empfohlen!**
  - `align-self`: Überschreibt Standard-Alignment (von `align-items`) für einzelnes Element

## Positionierung - Flexbox weitere Infos

- [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox)
