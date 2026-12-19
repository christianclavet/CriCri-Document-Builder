<p align="center">
  <img src="logo.png" alt="CriCri Document Builder" width="160">
</p>

<h1 align="center">CriCri Document Builder</h1>

<p align="center">
  <b>Des numérisations aux documents, sans surveillance.</b> · <i>From scans to documents, unattended.</i> · <i>De escaneos a documentos, sin supervisión.</i>
</p>

<p align="center">
  <a href="https://github.com/christianclavet/CriCri-Document-Builder/releases/latest"><b>⬇ Télécharger / Download / Descargar</b></a>
  &nbsp;·&nbsp;
  <a href="https://clavet.org/cricri-document-builder/">Vitrine / Showcase / Escaparate</a>
</p>

[Français](#français) · [English](#english) · [Español](#español)

---

## Français

**CriCri Document Builder** assemble des documents PDF ou TIFF à partir de numérisations : images JPEG, PNG, TIFF et PDF déposées dans des dossiers. Il regroupe les pages en documents, lit le texte (OCR), protège et signe les PDF, puis les livre dans le dossier de sortie. Il tourne comme service Windows pendant des mois sans surveillance, ou simplement sur votre poste.

Ce dépôt contient seulement les versions publiées (installateurs). Le code source n'est pas public.

### Fonctions

- **Regroupement des pages en documents** : un document par fichier, par dossier, par nombre de pages, selon le nom des fichiers, séparés par une page blanche ou par une page à code-barres (le document prend alors le texte du code-barres comme nom).
- **OCR Tesseract** en 7 langues (français, anglais, espagnol, italien, arabe, russe, ukrainien) : des PDF cherchables.
- **Sorties** : PDF (PDF/A-1b, 2b, 3b ou PDF ordinaire), TIFF multipage, ou une image par page (TIFF, JPEG, PNG).
- **Réduction des grandes images** (plans, affiches) par la grandeur physique, en pourcentage ou par les ppp, pour des documents plus légers.
- **Protection des PDF** par mot de passe, chiffrement AES-256 et permissions.
- **Signature numérique** avec un certificat du magasin Windows. Si la signature ne peut pas être apposée, le travail tombe en erreur : un PDF qui doit être signé n'est jamais livré sans signature.
- **Signature seulement** : des PDF existants sont signés tels quels, sans conversion ni OCR.
- **Tâches enregistrées et dossiers surveillés** : chaque fichier, chaque sous-dossier complet ou l'arrivée d'un fichier signal déclenche un travail.
- **Export et import des tâches** d'une installation à l'autre (les mots de passe ne sont jamais exportés).
- **Service Windows** fait pour tourner des mois sans surveillance : chaque travail et l'OCR s'exécutent dans des processus isolés, et un plantage ne fait jamais tomber le service.
- **Moniteur** multi-postes en lecture seule : mémoire, processeur, travaux en cours et lots en erreur de plusieurs serveurs, sur le réseau local ou un VPN, avec des échanges chiffrés.
- **Aide illustrée** dans le programme (bouton « Aide » ou F1), avec un guide pas à pas pour créer ses tâches.
- **Interface en 8 langues** : français, English, español, italiano, taqbaylit, العربية, русский, українська.

### Installation

1. Téléchargez `CriCriDocumentBuilder-Setup-1.1.3.0.exe` depuis la [dernière version](https://github.com/christianclavet/CriCri-Document-Builder/releases/latest), dans la section « Assets ».
2. Lancez-le (les droits d'administrateur sont demandés) et acceptez la licence.
3. Choisissez le type d'installation :
   - **Poste de travail** : pour essayer le programme ou l'utiliser sur votre ordinateur. Le moteur tourne seulement quand la console est ouverte. C'est le bon choix pour une évaluation.
   - **Serveur de traitement** : le moteur tourne comme service Windows, démarre avec Windows et travaille même quand personne n'est connecté.
4. Le .NET 10 Desktop Runtime (x64) est inclus et installé seulement s'il manque : rien n'est téléchargé pendant l'installation.

Windows peut afficher « Windows a protégé votre ordinateur » (SmartScreen), car l'installateur n'est pas encore signé : cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

**Configuration requise :** Windows 10 ou 11, 64 bits. Une mise à jour s'installe par-dessus la version précédente ; pour changer de type d'installation, relancez l'installateur : les données sont gardées.

### Licence

Gratuit : vous pouvez utiliser, copier et redistribuer le logiciel sans frais, y compris en entreprise et pour des services facturés à vos clients. Il est interdit de le vendre ou de le commercialiser. Voir [LICENCE.md](LICENCE.md) et [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Contact

Christian Clavet · [christian@clavet.org](mailto:christian@clavet.org) · LaSalle, Montréal (Québec), Canada

---

## English

**CriCri Document Builder** assembles PDF or TIFF documents from scans: JPEG, PNG, TIFF and PDF files dropped into folders. It groups pages into documents, reads the text (OCR), protects and signs the PDFs, then delivers them to the output folder. It runs as a Windows service for months, unattended, or simply on your own computer.

This repository only contains published releases (installers). The source code is not public.

### Features

- **Grouping pages into documents**: one document per file, per folder, per page count, by file name, split by a blank page or by a barcode page (the document is then named after the barcode text).
- **Tesseract OCR** in 7 languages (French, English, Spanish, Italian, Arabic, Russian, Ukrainian): searchable PDFs.
- **Output**: PDF (PDF/A-1b, 2b, 3b or standard PDF), multi-page TIFF, or one image per page (TIFF, JPEG, PNG).
- **Reduction of large images** (plans, posters) by physical size, by percentage or by dpi, for lighter documents.
- **PDF protection** with a password, AES-256 encryption and permissions.
- **Digital signature** with a certificate from the Windows store. If the signature cannot be applied, the job fails: a PDF that must be signed is never delivered unsigned.
- **Sign only**: existing PDFs are signed as they are, without conversion or OCR.
- **Saved job types and watched folders**: each file, each complete subfolder, or the arrival of a signal file starts a job.
- **Export and import of job types** from one installation to another (passwords are never exported).
- **Windows service** built to run for months unattended: each job and the OCR run in isolated processes, and a crash never brings the service down.
- **Read-only multi-host Monitor**: memory, CPU, running jobs and failed batches of several servers, over the local network or a VPN, with encrypted exchanges.
- **Illustrated help** inside the program ("Help" button or F1), with a step-by-step guide to creating tasks.
- **Interface in 8 languages**: français, English, español, italiano, taqbaylit, العربية, русский, українська.

### Installation

1. Download `CriCriDocumentBuilder-Setup-1.1.3.0.exe` from the [latest release](https://github.com/christianclavet/CriCri-Document-Builder/releases/latest), under "Assets".
2. Run it (administrator rights are requested) and accept the license.
3. Choose the installation type:
   - **Workstation**: to try the program or use it on your own computer. The engine only runs while the console is open. This is the right choice for an evaluation.
   - **Processing server**: the engine runs as a Windows service, starts with Windows and works even when nobody is signed in.
4. The .NET 10 Desktop Runtime (x64) is included and installed only if it is missing: nothing is downloaded during installation.

Windows may show "Windows protected your PC" (SmartScreen) because the installer is not signed yet: click "More info", then "Run anyway".

**Requirements:** Windows 10 or 11, 64-bit. An update installs over the previous version; to change the installation type, run the installer again: your data is kept.

### License

Free: you may use, copy and redistribute the software at no cost, including in a business and for services billed to your clients. Selling or commercializing it is prohibited. See [LICENSE.en.md](LICENSE.en.md) (English translation; the original French [LICENCE.md](LICENCE.md) prevails) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Contact

Christian Clavet · [christian@clavet.org](mailto:christian@clavet.org) · LaSalle, Montréal (Québec), Canada

---

## Español

**CriCri Document Builder** genera documentos PDF o TIFF a partir de escaneos: archivos JPEG, PNG, TIFF y PDF depositados en carpetas. Agrupa las páginas en documentos, lee el texto (OCR), protege y firma los PDF y los entrega en la carpeta de salida. Funciona como servicio de Windows durante meses sin supervisión, o simplemente en su propio equipo.

Este repositorio solo contiene las versiones publicadas (instaladores). El código fuente no es público.

### Funciones

- **Agrupación de páginas en documentos**: un documento por archivo, por carpeta, por número de páginas, según el nombre de los archivos, separados por una página en blanco o por una página con código de barras (el documento toma entonces el texto del código como nombre).
- **OCR Tesseract** en 7 idiomas (francés, inglés, español, italiano, árabe, ruso, ucraniano): PDF con texto buscable.
- **Salidas**: PDF (PDF/A-1b, 2b, 3b o PDF estándar), TIFF multipágina, o una imagen por página (TIFF, JPEG, PNG).
- **Reducción de las imágenes grandes** (planos, carteles) por el tamaño físico, en porcentaje o por los ppp, para documentos más ligeros.
- **Protección de los PDF** con contraseña, cifrado AES-256 y permisos.
- **Firma digital** con un certificado del almacén de Windows. Si la firma no puede aplicarse, el trabajo falla: un PDF que debe firmarse nunca se entrega sin firma.
- **Solo firma**: los PDF existentes se firman tal cual, sin conversión ni OCR.
- **Tareas guardadas y carpetas vigiladas**: cada archivo, cada subcarpeta completa o la llegada de un archivo señal inicia un trabajo.
- **Exportación e importación de tareas** de una instalación a otra (las contraseñas nunca se exportan).
- **Servicio de Windows** pensado para funcionar meses sin supervisión: cada trabajo y el OCR se ejecutan en procesos aislados, y un fallo nunca detiene el servicio.
- **Monitor** multipuesto de solo lectura: memoria, procesador, trabajos en curso y lotes con error de varios servidores, en la red local o por VPN, con intercambios cifrados.
- **Ayuda ilustrada** en el programa (botón «Ayuda» o F1), con una guía paso a paso para crear tareas.
- **Interfaz en 8 idiomas**: français, English, español, italiano, taqbaylit, العربية, русский, українська.

### Instalación

1. Descargue `CriCriDocumentBuilder-Setup-1.1.3.0.exe` desde la [última versión](https://github.com/christianclavet/CriCri-Document-Builder/releases/latest), en la sección «Assets».
2. Ejecútelo (se solicitan derechos de administrador) y acepte la licencia.
3. Elija el tipo de instalación:
   - **Puesto de trabajo**: para probar el programa o usarlo en su equipo. El motor solo funciona mientras la consola está abierta. Es la opción adecuada para una evaluación.
   - **Servidor de procesamiento**: el motor funciona como servicio de Windows, arranca con Windows y trabaja aunque nadie haya iniciado sesión.
4. El .NET 10 Desktop Runtime (x64) está incluido y solo se instala si falta: no se descarga nada durante la instalación.

Windows puede mostrar «Windows protegió su PC» (SmartScreen), porque el instalador todavía no está firmado: haga clic en «Más información» y luego en «Ejecutar de todas formas».

**Requisitos:** Windows 10 u 11, 64 bits. Una actualización se instala sobre la versión anterior; para cambiar el tipo de instalación, vuelva a ejecutar el instalador: los datos se conservan.

### Licencia

Gratuito: puede usar, copiar y redistribuir el software sin costo, incluso en una empresa y para servicios facturados a sus clientes. Está prohibido venderlo o comercializarlo. Vea [LICENCE.md](LICENCE.md) (prevalece la versión francesa; traducción al inglés: [LICENSE.en.md](LICENSE.en.md)) y [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Contacto

Christian Clavet · [christian@clavet.org](mailto:christian@clavet.org) · LaSalle, Montreal (Quebec), Canadá

---

© 2026 Christian Clavet. Tous droits réservés · All rights reserved · Todos los derechos reservados.
