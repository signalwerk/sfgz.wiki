Das Attribut `reihenfolge` gibt die Reihenfolge innerhalt der Haupt-Kategorie bekannt.
Der Name wurde aufgrund der bereits bestehenden Tags `<Reihenfolge />` gewählt. 

```diff
<kategorien>
  <kategorie id="1" name="Angebotsbereiche">
    <kategorie id="70" reihenfolge="1" parent-id="1">Dominokurse</kategorie>
    <kategorie id="69" reihenfolge="2" parent-id="1">Drucktechniken, Buchbinden</kategorie>
    ...
  </kategorie>
  <kategorie id="2" name="Berufe">
    <kategorie id="58" reihenfolge="1" parent-id="2">Druck- und Weiterverarbeitung</kategorie>
    <kategorie id="57" reihenfolge="2" parent-id="2">Fotografie</kategorie>
    ...
  </kategorie>
</kategorien>
```


### Betroffene Code-Stellen
* [Import](https://github.com/signalwerk/sfgz/blob/master/Classes/signalwerk/sfgz/Controller/CourseController.php#L517-L519)
* [Ausgabe](https://github.com/signalwerk/sfgz/blob/master/Resources/Private/Fusion/NodeTypes/CourseView.fusion#L8)



