# Wörterbücher der Rechtschreibprüfung

AI Privacy Gate lädt diese Dateien beim ersten Start für die Rechtschreibprüfung,
statt sie bei Google zu holen. Sie sind unverändert.

Herkunft: die hunspell_dictionaries von Chromium (https://chromium.googlesource.com/chromium/deps/hunspell_dictionaries),
entnommen aus `hunspell_dictionaries.zip` von Electron 45.8.2
(https://github.com/electron/electron/releases/tag/v45.8.2).

| Datei | Sprache | Ausgangsdateien in Chromium | SHA-256 |
| --- | --- | --- | --- |
| `de-de-3-0.bdic` | Deutsch | `de_DE_neu.dic`, `de_DE_neu.aff`, `de_DE_neu.dic_delta` | `076a470700dbd0aa62bb8b3d24c34e1340bdfe83cbbcfc035ce972f23c140400` |
| `en-us-10-2.bdic` | Englisch (USA) | `en_US.dic`, `en_US.aff`, `en_US.dic_delta` | `b0d80e6b6c5491879365e176ecbd98074602a663429bcfcfb0a5a8375c051f13` |

## Lizenz

Laut `README.chromium` der hunspell_dictionaries stehen diese Wörterbücher unter der
Dreifachlizenz GPL 2.0 / LGPL 2.1 / MPL 1.1 (siehe `COPYING`). Die Texte der LGPL 2.1
(`COPYING.LGPL`) und der MPL 1.1 (`COPYING.MPL`) liegen bei.

Die `.bdic`-Dateien erzeugt Chromium mit `convert_dict` aus den genannten
Ausgangsdateien (`.dic`, `.aff`, `.dic_delta`). Diese Quelldateien stehen öffentlich im
Repository https://chromium.googlesource.com/chromium/deps/hunspell_dictionaries.
