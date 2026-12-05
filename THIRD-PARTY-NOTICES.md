# Notices des bibliothèques tierces

CriCri Document Builder utilise les bibliothèques suivantes. Chacune reste la propriété de ses auteurs et est distribuée selon la licence indiquée. Ce fichier reproduit les informations de droit d'auteur et de licence exigées par ces licences. Le texte complet de chaque licence est aussi disponible dans le dépôt officiel de chaque projet.

Merci à leurs auteurs.

## Vue d'ensemble

| Bibliothèque | Version | Licence | Projet |
|---|---|---|---|
| PDFsharp | 6.2.4 | MIT | https://github.com/empira/PDFsharp |
| PDFium (bblanchon.PDFium) | 156.0.8076 | MIT | https://github.com/bblanchon/pdfium-binaries |
| BitMiracle.LibTiff.NET | 2.4.660 | BSD 3-Clause | https://github.com/BitMiracle/libtiff.net |
| ZXing.Net | 0.16.11 | Apache-2.0 | https://github.com/micjahn/ZXing.Net |
| Tesseract OCR (moteur et modèles tessdata) | 5.5 | Apache-2.0 | https://github.com/tesseract-ocr/tesseract |
| Leptonica | 1.85.0 | BSD 2-Clause | http://www.leptonica.org |
| TesseractOCR (enveloppe .NET) | — | Apache-2.0 | https://github.com/Sicos1977/TesseractOCR |
| Microsoft.Extensions.* (hébergement du service, journalisation, services Windows), System.Security.Cryptography.ProtectedData (mots de passe protégés) | — | MIT | https://github.com/dotnet/runtime |

---

## PDFsharp 6.2.4

- Projet : https://github.com/empira/PDFsharp
- Documentation : https://docs.pdfsharp.net
- Droit d'auteur : Copyright (c) 2001-2026 empira Software GmbH, Troisdorf (Cologne Area), Germany
- Licence : MIT, selon la licence déclarée par le paquet NuGet 6.2.4

> La version 6.2.4 est la dernière version de PDFsharp publiée sous licence MIT ; les versions 6.5 et 7 sont sous AGPL ou licence commerciale. Cette application reste sur la 6.2.4.

## PDFium (binaires bblanchon.PDFium 156.0.8076)

- Projet des binaires : https://github.com/bblanchon/pdfium-binaries
- Droit d'auteur des binaires : Copyright 2014-2025 Benoit Blanchon
- Licence des binaires : MIT (indiquée par le dépôt)
- PDFium est le moteur de rendu PDF du projet Chromium (Google). Le code source de PDFium est disponible sur https://pdfium.googlesource.com/pdfium/.

## ZXing.Net 0.16.11

- Projet : https://github.com/micjahn/ZXing.Net
- Droit d'auteur : Copyright ZXing.Net authors
- Licence : Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0)
- ZXing.Net est un portage .NET de la bibliothèque ZXing (Google), dont le code d'origine est sous licence Apache 2.0.

## BitMiracle.LibTiff.NET 2.4.660

- Projet : https://github.com/BitMiracle/libtiff.net
- Site : http://bitmiracle.com/libtiff/
- Droit d'auteur : Copyright (C) 2008-2024, Bit Miracle
- Licence : BSD 3-Clause
- LibTiff.NET est un portage de LibTIFF (Sam Leffler, Silicon Graphics) ; il intègre aussi du code issu de libjpeg (Independent JPEG Group, Thomas G. Lane) et de ComponentAce.

## Tesseract OCR 5.5 et modèles de langue (tessdata)

- Projet : https://github.com/tesseract-ocr/tesseract ; modèles : https://github.com/tesseract-ocr/tessdata
- Droit d'auteur : Copyright Google et les contributeurs de Tesseract
- Licence : Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0)

## Leptonica 1.85.0

- Projet : http://www.leptonica.org · https://github.com/DanBloomberg/leptonica
- Droit d'auteur : Copyright (c) Dan Bloomberg et les contributeurs de Leptonica
- Licence : BSD 2-Clause (licence de Leptonica)

## TesseractOCR (enveloppe .NET de Tesseract)

- Projet : https://github.com/Sicos1977/TesseractOCR
- Licence : Apache License 2.0

## Microsoft.Extensions (Hosting, Hosting.WindowsServices, Logging, DependencyInjection), System.ServiceProcess.ServiceController et System.Security.Cryptography.ProtectedData

- Projet : https://github.com/dotnet/runtime
- Droit d'auteur : Copyright (c) .NET Foundation and Contributors
- Licence : MIT

---

## Texte de la licence MIT

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Chaque bibliothèque MIT doit reprendre sa propre ligne de droit d'auteur, indiquée dans sa section ci-dessus. Pour PDFsharp, la ligne est celle du fichier LICENSE du projet, à reprendre telle quelle.

---

## Texte de la licence BSD 3-Clause (BitMiracle.LibTiff.NET)

Copyright (C) 2008-2024, Bit Miracle

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
