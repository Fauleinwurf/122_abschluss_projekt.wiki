## Script Überwacher

Dieses Script soll mir dabei helfen mein Arbeitsjournal zu führen. Es sollte immer pro Tag ein Logfile in einer guten Datenstruktur generieren.
Z.B. Jahr/KalenderWoche/Wochentag.txt
In dem Script soll der zu überwachende Ordner angegeben werden können sowie der Ort andem die Logs gespeichert werden sollten. Im Logfile soll der Pfad zum Geänderten file, der Änderungstyp (Renamed, Updated, Created, Deleted) und der Zeitpunkt angegeben werden. Und nach Zeit sortiert sein. 

Hiermit werde ich eine bessere Übersicht über meine Arbeit, vorallem in der Berufsschule haben.

## Umsetzung
Ich werde das Script mit Windows Powershell umsetzen und mit Github die Versionskontrolle durchführen. Das Programmieren werde ich auf VisualStudioCode machen. Projekt alleine umgesetzt.

## Activity diagram
Ist in projektstruktur von Git zu finden!

## Modul Selbstbewerung
Ist in projektstruktur von Git zu finden!

## Testing
Das Testing werde ich manuell ausführen, die dazugehörigen Testfälle werden hier definiert:

| Testcase | Description | result (ja/nein)|
| ----------- | ----------- | ----------- |
| 1 | Logfile eintrag wird gemacht wenn in Script Ordner ein File created wird.  | ja |
| 2 | Logfile eintrag wird gemacht wenn in Script Ordner ein File renamed wird.  | ja |
| 3 | Logfile eintrag wird gemacht wenn in Script Ordner ein File updated wird.  | ja |
| 4 | Logfile eintrag wird gemacht wenn in Script Ordner ein File deleted wird.  | ja |

## Arbeiten
| Arbeit| Zeitaufwand |
| ----------- | ----------- |
| Über Powershell informieren, Syntax kennenlernen w| 5h  |
| Implementiereung des Grundprinzips | 2h  |
| Ausarbeitung des Prgramms | 5h  |

## Reflexion
Es war recht anspruchsvoll nochmal alles mit PowerShell zu lernen jedoch konnte ich die Syntax recht schnell aufnehmen. Es gab aber viele Probleme mit der Abspeicherung des Logfiles sowie der Benützung der globalen variablen. Was mir mühsame 3-4h Problemlösung eingebrockt hat.
Was auch sehr Kräfte zehrend war war, dass ich ein komplett neues git-repo erstellen musste, weil das alte cracked war. Jedoch funktioniert jetzt alles und ich kann zufrieden das Projekt abgeben.