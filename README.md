# HeliBoard Azerbaijani Pack

Azerbaijani keyboard layout and dictionary files for [HeliBoard](https://github.com/HeliBorg/HeliBoard), the open source privacy keyboard for Android.

HeliBoard already lists Azerbaijani as a language, but it gives you a plain English QWERTY keyboard with no Azerbaijani letters on it. Every one of `ə ğ ı ö ş ü ç` costs a long press. It also ships no Azerbaijani dictionary, so you get no word suggestions and no autocorrect.

This pack fixes both. Nothing here needs a modified app. You install the stock HeliBoard from F-Droid or Google Play and load these files into it.

## What is in the pack

| File | What it does |
| --- | --- |
| `azerbaijani.txt` | Keyboard layout, QÜERTY. All 32 Azerbaijani letters on the main keys. |
| `dictionary/main_az.dict` | 50,000 Azerbaijani words. Gives suggestions, autocorrect and spell check. |
| `dictionary/emoji_az.dict` | Emoji names in Azerbaijani, so emoji search works. |

## The layout

`azerbaijani.txt` follows the standard Azerbaijani Latin layout used on Windows and on physical Azerbaijani keyboards. `Ü` sits where `W` sits on an English keyboard, because Azerbaijani has no letter `w`.

```
q  ü  e  r  t  y  u  i  o  p  ö  ğ
 a  s  d  f  g  h  j  k  l  ı  ə
   z  x  c  v  b  n  m  ç  ş
```

You still get `w` when you need it for web addresses and English words. Long press the `ü` key.

## Install

Download this repository first. Use the green **Code** button above, then **Download ZIP**, and unzip it on your phone. Or download the individual files from the file list.

### Step 1, the layout

1. Open HeliBoard settings, then **Languages & Layouts**.
2. Turn off **Use system languages**.
3. Tap **Azerbaijani**.
4. Tap the **+** next to **Layout**, then **Add custom layout**.
5. Choose **Load from file** and pick `azerbaijani.txt`.
6. Select the new layout.

### Step 2, the dictionary

1. Stay in **Languages & Layouts** and tap **Azerbaijani** again.
2. Find the **Dictionaries** section.
3. Tap **Add dictionary from file** and pick `dictionary/main_az.dict`.
4. Repeat for `dictionary/emoji_az.dict` if you want emoji search.

Open any app and type. The Azerbaijani letters are on the keys, and suggestions appear above them.

### Optional, a tidier keyboard

HeliBoard also offers Azerbaijani letters on a long press, which the old English layout needed. With this layout they are already on the keys, so the long press just repeats what you can see. Turn them off in HeliBoard settings, under Preferences, with the switch called **Remove redundant popups**.

## Quraşdırma (Azərbaycan dilində)

HeliBoard proqramında Azərbaycan dili var, amma klaviatura ingilis QWERTY olaraq qalır. `ə ğ ı ö ş ü ç` hərfləri düymələrin üzərində yoxdur. Lüğət də yoxdur, ona görə söz təklifi və avtomatik düzəliş işləmir.

Bu paket hər ikisini həll edir. Proqramı dəyişdirmək lazım deyil.

**Addım 1, klaviatura düzümü**

1. HeliBoard ayarları, sonra **Languages & Layouts**.
2. **Use system languages** seçimini söndürün.
3. **Azerbaijani** üzərinə toxunun.
4. **Layout** yanındakı **+** düyməsinə, sonra **Add custom layout**.
5. **Load from file** seçin və `azerbaijani.txt` faylını göstərin.
6. Yeni düzümü seçin.

**Addım 2, lüğət**

1. Yenidən **Azerbaijani** üzərinə toxunun.
2. **Dictionaries** bölməsini tapın.
3. **Add dictionary from file** düyməsinə toxunun və `dictionary/main_az.dict` faylını seçin.
4. Emoji axtarışı üçün `dictionary/emoji_az.dict` faylı ilə də eyni addımı təkrarlayın.

Hazırdır. İstənilən proqramda yazmağa başlayın.

**İstəyə bağlı, daha səliqəli klaviatura**

HeliBoard Azərbaycan hərflərini uzun basmaqla da təklif edir. Bu düzümdə həmin hərflər onsuz da düymələrin üzərindədir, ona görə uzun basmaq yalnız gördüyünüzü təkrarlayır. Onları HeliBoard ayarlarında, Preferences bölməsində, **Remove redundant popups** açarı ilə söndürün.

## App menu translation

`translation/strings-az-additions.xml` holds 357 Azerbaijani translations for HeliBoard settings screens that are still shown in English. Adding them takes the Azerbaijani app translation from 33 percent to 98 percent.

This file cannot be sent as a pull request. HeliBoard manages translations through [Weblate](https://translate.codeberg.org/projects/heliboard/) and rejects translation pull requests because they conflict with it. Upload the file there instead, under Azerbaijani, using the file upload option.

Two notes for whoever uploads it. The gesture data screens contain privacy and consent text, so a native speaker should read those entries before they go live. And `hidden_features_message` is left in English on purpose, because the project maintainer notes it is a copy of the wiki and of little value to translate.

## Sources and licenses

The layout files in this repository are original work and are released under GPL-3.0, matching HeliBoard.

The dictionary files are redistributed unchanged from the [aosp-dictionaries](https://codeberg.org/Helium314/aosp-dictionaries) repository by Helium314. Each keeps the license of its original source:

* `main_az.dict`, 50,000 words, built from Leipzig Corpora data under CC BY-SA 4.0.
* `emoji_az.dict`, 9,948 entries, built from Unicode CLDR under the Unicode License v3 and from Signal data under AGPL-3.0.

HeliBoard itself is by the HeliBorg team, licensed GPL-3.0, and is not affiliated with this repository.
