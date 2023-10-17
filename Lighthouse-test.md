### Screenshots:
![Screenshot 2023-10-16 113923](https://github.com/KaanKalmi/all-human-wcag-audit/assets/144000125/d9a988e0-0640-4a08-a6b1-9b4b704d303f)
![Screenshot 2023-10-16 113932](https://github.com/KaanKalmi/all-human-wcag-audit/assets/144000125/63560cba-7e8b-4402-94b1-4849c9807632)

### Analyse:
**Image elements dont have the alt attribute:**
Er mist een alt attribute bij de Manga covers, dit zorgt ervoor dat blinde mensen die een screenreader gebruiken niet weten welke foto`s erop staan. Ook zorgt dit ervoor dat het niet accessible is. Om dit te fixen moet je dus bij elke foto een alt attribute zetten.

**Links dont have an discernible name:**
Mangasee123 mist een waarneembaar link qua tekst. dit zijn namelijk plaatjes op de site en hierdoor kunnen screenreaders de links niet lezen.
Hiervoor moet je een 'href' gebruiken in de <a> 

**Best practices:**
Je kan niet inzoomen in de site, omdat de scalability op no staat. Dit zorgt ervoor dat mensen die slecht zien niet kunnen lezen op je site zonder screen reader.

**Contrast:**
Er is een slechte combinatie gemaakt tussen de background en foreground kleuren, dit zorgt ervoor dat mensen die kleurenblind zijn minder goed kunnen lezen.
Dit kan je fixen door gewoon een betere kleuren combinatie te gebruiken.