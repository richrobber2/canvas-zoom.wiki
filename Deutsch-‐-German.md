Diese Seite wurde von ChatGPT übersetzt. Deshalb können auf der Seite grammatikalische Fehler vorhanden sein.

---

# Canvas Zoom

Eine Erweiterung von [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui), die die Möglichkeit hinzufügt, in Inpaint, Sketch und Inpaint Sketch hineinzuzoomen.

**Die Erweiterung unterstützt webui Version [1.1](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.1.0), [1.2](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.2.0), [1.3](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.3.0)**

**Die Erweiterung ist vollständig kompatibel mit webui Version [1.4](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.4.0), [1.5](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.5.0), [1.6](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.6.0) und der integrierten Canvas-Zoom-und-Pan-Erweiterung. Dennoch empfehle ich, die integrierte zu deaktivieren.**

Canvas Zoom unterstützt die Integration mit anderen beliebten Erweiterungen: **ControlNet**, **Regional Prompter**, **Latent Couple(Two Shot)** und **Inpaint Anything**. Mehr Details [hier](https://github.com/richrobber2/canvas-zoom/discussions/42#discussioncomment-6102485)

## Wichtige Hinweise

**Webui-Versionen vor dem 25. März werden nicht unterstützt**

**Wenn die Erweiterung nicht funktioniert, überprüfen Sie die Fehlerbehebungsseite https://github.com/richrobber2/canvas-zoom/wiki/Troubleshooting**

**Die Funktionen dieser Erweiterung können Sie im [canvas-zoom-showcase](https://github.com/richrobber2/canvas-zoom/wiki/Functionality) einsehen.**

# DE

Sie können die Hotkeys nach Belieben bearbeiten. Dazu müssen Sie in die Einstellungen gehen.

Canvas Zoom funktioniert auf einer modifizierten Version von gradio 3.31 oder 3.23 für Versionen unter 1.1. Alle Details können Sie im dist-Ordner nachlesen.

Die Hotkeys funktionieren nur im Bildbereich.

## Standard-Tastenkombinationen:

### Wichtige Hotkeys: Zoom (Shift+Rad), Leinwand bewegen (F), Vollbild (S) und Zoom zurücksetzen (R).

**Shift + Rad** - Leinwand zoomen

**Strg + Rad** - Pinselgröße ändern

**Strg-Z** - Letzte Aktion rückgängig machen

**F (halten)** - Leinwand bewegen

**S** - Vollbildmodus, zoomt die Leinwand so, dass sie auf den Bildschirm passt.

**R** - Zoom zurücksetzen.

**Q** - Farbtafel öffnen/schließen

**T** - Farbtafel direkt über dem Mauszeiger öffnen.

**H** - Die gesamte Leinwand mit Pinsel Farbe füllen (Funktioniert in Sketch und Inpaint Sketch)

**A** - Pipette umschalten (Funktioniert in Sketch und Inpaint Sketch)

**O** - Alle Elemente überlappen und zurück

**C** - Maskentransparenzmodus umschalten (Funktioniert nur in Inpaint)

**[** - Pinselgröße erhöhen

**]** - Pinselgröße verringern

Im Transparenzmodus können Sie malen, aber der Effekt wird nicht wie erwartet sein. Dieser Modus ist nützlich, um zu sehen, wie die Maske zum Bild passt.

### Zusätzliche Hotkeys

**Shift + Rad (halten)** - Leinwand bewegen

**Shift + "+" oder Shift + "-"** - Leinwand skalieren (Ziffernblocktasten funktionieren auch)

## Funktionen

1. Sie können die Farbleiste dort fixieren, wo Sie möchten. Dazu zeigen Sie mit der Maus auf den gewünschten Ort, drücken "T" und jedes Mal, wenn Sie "Q" drücken, öffnet sich die Farbleiste an dieser Stelle. Wenn Sie auf den Button in der rechten Ecke klicken, wird das Panel zurückgesetzt und funktioniert wie vorgesehen.

2. Wenn Sie ein Bild vergrößern, das zu breit ist, um in das Fenster zu passen, wird es durch Drücken von "S" auf die volle Bildschirmbreite ohne Scrollbalken vergrößert.

3. Sie können einen weißen Umriss zum Pinsel hinzufügen, um seine Grenzen besser zu sehen. Dies kann in den Einstellungen aktiviert werden.

4. Sie können die Farbe der Maske in Inpaint auswählen, und die Farbe aller Ihrer Linien ändert sich in die Farbe der Maske.

5. In img2img wurde neben den Schiebereglern für Breite und Höhe ein neuer Button "📏" hinzugefügt. Dieser Button ermöglicht es, die tatsächliche Breite und Höhe des Bildes mit einem Klick zu erhalten. Wurde ab webui 1.3 und höher entfernt, da nun eine native Lösung verfügbar ist.

6. Wenn Sie ControlNet verwenden, können Sie die Integration mit der Erweiterung in den Einstellungen aktivieren. Nach der Aktivierung laden Sie die Seite neu.

7. Sie können die Standardfarbe der Maske in Inpaint wählen, Sie können die Farbe der Maske in den Einstellungen ändern.

8. In den Einstellungen können Sie Tooltips und Funktionen, die Sie nicht benötigen, ausschalten.

9. Sie können die maximale Größe des Pinsels und die Möglichkeit, den Prozentsatz zu ändern, mit dem er geändert wird, anpassen.

## Bekannte Bugs:

1. Wenn beim Abbrechen mit dem Hotkey ein weißes Bild erscheint, drücken Sie den Abbrechen-Hotkey erneut, und das Bild kehrt zurück.

2. Dies ist nicht mein Fehler, das Problem hängt mit webui automatic1111 zusammen. Wenn Sie ein Bild über Buttons an Sketch oder Inpaint Sketch senden, funktioniert das Rückgängigmachen der letzten Aktion über

 den Hotkey und den Button nicht mehr. Um dieses Problem zu vermeiden: Sie können das Bild direkt über Drag & Drop oder über Kopieren & Einfügen laden. **Das Problem wurde im letzten Update behoben, funktioniert aber nur über Hotkeys (Strg+Z).**

3. Dies ist nicht mein Fehler, das Problem liegt bei webui automatic1111. Wenn Sie etwas in Sketch, Inpaint, Inpaint Sketch zeichnen und dann zu einem anderen Tab wechseln, wird beim Zurückkehren und Weiterzeichnen das Rückgängigmachen die letzten beiden Aktionen rückgängig machen, die letzte vor dem Wechsel und die letzte danach.

4. Dies ist nicht mein Fehler, das Problem liegt bei webui automatic1111. Wenn der Browserzoom mehr oder weniger als 100% beträgt, funktionieren Sketch und Inpaint Sketch nicht richtig, wenn Sie ein Bild über Buttons senden. Ändern Sie den Browser- und Windows-Zoom auf 100%, und alles wird funktionieren.

5. Dies ist nicht mein Fehler, das Problem liegt bei webui automatic1111. Wenn Sie das Bild in Inpaint nicht schließen und es auf irgendeine Weise erneut an Inpaint übertragen, bleibt die Maske bestehen. **Das Problem wurde im letzten Update behoben.**

## Credits

Danke an alle, die diese Erweiterung unterstützt haben, alle, die Ideen für dieses Projekt gegeben haben.

Ein besonderer Dank geht an [richrobber2](https://github.com/richrobber2) für seine Idee, die ich ([daswer123](https://github.com/daswer123)) stark weiterentwickeln konnte.

Ich möchte auch dem Autor der beliebten Modelle: Deliberate und Reliberate, der Person unter dem Spitznamen [XpucT](https://www.youtube.com/@XpucT) für die Unterstützung des Projekts in einem frühen Entwicklungsstadium danken.

Danke auch an die [AI Diffusion](https://discord.gg/xpuct) Community auf Discord für die Unterstützung.
