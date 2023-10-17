* Geen enkel image bevat een alt attribute, dus ook geen alt tekst.

* Het bevat wel ARIA labels in CSS, maar ik weet niet precies waar het hoort te staan in HTML. 
![image](https://github.com/KaanKalmi/all-human-wcag-audit/assets/144000125/6d6d1ef6-a5c8-4f91-9981-4275b5ec38e2)
^Ik snap hier niks van

* Sommige controls bevatten de role attribute, maar geen aria-checked attribute. (bijvoorbeeld de button functie heeft een role maar geen aria-checked)

* De DOM volgorde klopt wel, het begint links boven eindigt rechts beneden. Dus je kan concluderen dat het op een goede volgorde verloopt.

* Er zijn wel 'aria-hidden="true"' attributes voor elementen die niet gezien moeten worden door screen readers, bijvoorbeeld bij elementen die bedoeld zijn voor presentatie (role=presentation staat namelijk bij de divs)
![image](https://github.com/KaanKalmi/all-human-wcag-audit/assets/144000125/32fb3601-fd7b-4c04-9dd5-9ed58bcd30b8)

