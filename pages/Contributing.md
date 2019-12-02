# Contributing

---

* [Checkout and building](#checkout-and-building)
* [Translation](#translation)

---

## Checkout and building

To checkout master:
```
git clone https://github.com/Querz/mcaselector.git
```
To build a standalone jar file on Mac OS or Linux using the Gradle Wrapper, run
```
./gradlew build minifyCss shadowJar
```
On Windows, run
```
gradlew.bat build minifyCss shadowJar
```

---
## Translation
The UI language of the MCA Selector can be dynamically changed in the settings.
The following languages are available:

* English (UK)
* German (Germany)
* Chinese (China) (thanks to [@LovesAsuna](https://github.com/LovesAsuna) for translating)
* Chinese (Taiwan) (thanks to [@hugoalh](https://github.com/hugoalh) for translating)
* Czech (Czech Republic) (thanks to [@mkyral](https://github.com/mkyral) for translating)
* Spanish (Spain) (thanks to [@NathanielFreeman](https://github.com/NathanielFreeman) for translating)
* Portuguese (Brazil) (thanks to [@cr1st0ph3r](https://github.com/cr1st0ph3r) for translating)

If you would like to contribute a translation, you can find the language files in [resources/lang/](https://github.com/Querz/mcaselector/tree/master/src/main/resources/lang). The files are automatically detected and shown in the settings dropdown menu once they are placed in this folder.

---