[Français](#français) · [English](#english) · [Español](#español)

## Français

**CriCri Document Builder 0.9.0** : première version publique.

CriCri Document Builder assemble des documents PDF ou TIFF à partir de numérisations (JPEG, PNG, TIFF, PDF). Il regroupe les pages en documents, lit le texte (OCR), protège et signe les PDF, et tourne comme service Windows pendant des mois sans surveillance, ou simplement sur votre poste.

### Dans cette version

- **Regroupement des pages** : par fichier, par dossier, par nombre de pages, selon le nom des fichiers, par page blanche ou par page à code-barres.
- **OCR Tesseract** en 7 langues, pour des PDF cherchables.
- **Sorties** PDF (PDF/A-1b, 2b, 3b ou ordinaire), TIFF multipage, ou une image par page (TIFF, JPEG, PNG).
- **Protection des PDF** par mot de passe (AES-256) et permissions.
- **Signature numérique** par certificat du magasin Windows. Chaque signature est vérifiée avant la livraison ; si elle ne peut pas être apposée, le travail tombe en erreur et aucun PDF non signé n'est livré.
- **Nouveau : signature seulement.** Des PDF existants sont signés tels quels (pages, texte et polices gardés), sans conversion ni OCR. Un PDF déjà signé n'est jamais signé de nouveau, ce qui briserait sa signature.
- **Tâches enregistrées et dossiers surveillés**, déclenchés par chaque fichier, chaque sous-dossier complet ou un fichier signal.
- **Nouveau : export et import des tâches**, toutes ou une seule, pour les copier sur une autre installation. Les mots de passe ne sont pas exportés : ils sont redemandés à l'import.
- **Service Windows** fait pour tourner sans surveillance : travaux et OCR dans des processus isolés.
- **Moniteur** multi-postes en lecture seule, sur le réseau local ou un VPN, avec des échanges chiffrés.
- **Interface en 8 langues** : français, anglais, espagnol, italien, kabyle, arabe, russe, ukrainien.

### Installation

1. Télécharger `CriCriDocumentBuilder-Setup-0.9.0.0.exe` (dans « Assets », plus bas).
2. Lancer l'installateur (les droits d'administrateur sont demandés) et accepter la licence.
3. Choisir **Poste de travail** pour une évaluation, ou **Serveur de traitement** pour le service Windows.
4. Le .NET 10 Desktop Runtime (x64) est inclus et installé seulement s'il manque.

Windows peut afficher « Windows a protégé votre ordinateur » (SmartScreen), car l'installateur n'est pas encore signé : cliquer sur « Informations complémentaires », puis « Exécuter quand même ».

Configuration : Windows 10 ou 11, 64 bits.

### Limites connues

- L'installateur n'est pas encore signé (avertissement SmartScreen).
- L'OCR du kabyle n'est pas disponible (aucun modèle Tesseract) ; l'interface, elle, est traduite.

---

## English

**CriCri Document Builder 0.9.0**: first public release.

CriCri Document Builder assembles PDF or TIFF documents from scans (JPEG, PNG, TIFF, PDF). It groups pages into documents, reads the text (OCR), protects and signs PDFs, and runs as a Windows service for months, unattended, or simply on your own computer.

### In this release

- **Page grouping**: per file, per folder, per page count, by file name, by blank page or by barcode page.
- **Tesseract OCR** in 7 languages, for searchable PDFs.
- **Output**: PDF (PDF/A-1b, 2b, 3b or standard), multi-page TIFF, or one image per page (TIFF, JPEG, PNG).
- **PDF protection** with a password (AES-256) and permissions.
- **Digital signature** with a certificate from the Windows store. Every signature is verified before delivery; if it cannot be applied, the job fails and no unsigned PDF is delivered.
- **New: sign only.** Existing PDFs are signed as they are (pages, text and fonts kept), without conversion or OCR. An already signed PDF is never signed again, which would break its signature.
- **Saved job types and watched folders**, started by each file, each complete subfolder or a signal file.
- **New: export and import of job types**, all of them or just one, to copy them to another installation. Passwords are not exported: they are asked again on import.
- **Windows service** built to run unattended: jobs and OCR run in isolated processes.
- **Read-only multi-host Monitor**, over the local network or a VPN, with encrypted exchanges.
- **Interface in 8 languages**: French, English, Spanish, Italian, Kabyle, Arabic, Russian, Ukrainian.

### Installation

1. Download `CriCriDocumentBuilder-Setup-0.9.0.0.exe` (under "Assets", below).
2. Run the installer (administrator rights are requested) and accept the license.
3. Choose **Workstation** for an evaluation, or **Processing server** for the Windows service.
4. The .NET 10 Desktop Runtime (x64) is included and installed only if it is missing.

Windows may show "Windows protected your PC" (SmartScreen) because the installer is not signed yet: click "More info", then "Run anyway".

Requirements: Windows 10 or 11, 64-bit.

### Known limitations

- The installer is not signed yet (SmartScreen warning).
- Kabyle OCR is not available (no Tesseract model); the interface itself is translated.

---

## Español

**CriCri Document Builder 0.9.0**: primera versión pública.

CriCri Document Builder genera documentos PDF o TIFF a partir de escaneos (JPEG, PNG, TIFF, PDF). Agrupa las páginas en documentos, lee el texto (OCR), protege y firma los PDF, y funciona como servicio de Windows durante meses sin supervisión, o simplemente en su propio equipo.

### En esta versión

- **Agrupación de páginas**: por archivo, por carpeta, por número de páginas, según el nombre de los archivos, por página en blanco o por página con código de barras.
- **OCR Tesseract** en 7 idiomas, para PDF con texto buscable.
- **Salidas**: PDF (PDF/A-1b, 2b, 3b o estándar), TIFF multipágina, o una imagen por página (TIFF, JPEG, PNG).
- **Protección de los PDF** con contraseña (AES-256) y permisos.
- **Firma digital** con un certificado del almacén de Windows. Cada firma se verifica antes de la entrega; si no puede aplicarse, el trabajo falla y no se entrega ningún PDF sin firma.
- **Nuevo: solo firma.** Los PDF existentes se firman tal cual (páginas, texto y fuentes conservados), sin conversión ni OCR. Un PDF ya firmado nunca se vuelve a firmar, lo que rompería su firma.
- **Tareas guardadas y carpetas vigiladas**, iniciadas por cada archivo, cada subcarpeta completa o un archivo señal.
- **Nuevo: exportación e importación de tareas**, todas o una sola, para copiarlas a otra instalación. Las contraseñas no se exportan: se vuelven a pedir al importar.
- **Servicio de Windows** pensado para funcionar sin supervisión: trabajos y OCR en procesos aislados.
- **Monitor** multipuesto de solo lectura, en la red local o por VPN, con intercambios cifrados.
- **Interfaz en 8 idiomas**: francés, inglés, español, italiano, cabilio, árabe, ruso, ucraniano.

### Instalación

1. Descargue `CriCriDocumentBuilder-Setup-0.9.0.0.exe` (en «Assets», más abajo).
2. Ejecute el instalador (se solicitan derechos de administrador) y acepte la licencia.
3. Elija **Puesto de trabajo** para una evaluación, o **Servidor de procesamiento** para el servicio de Windows.
4. El .NET 10 Desktop Runtime (x64) está incluido y solo se instala si falta.

Windows puede mostrar «Windows protegió su PC» (SmartScreen), porque el instalador todavía no está firmado: haga clic en «Más información» y luego en «Ejecutar de todas formas».

Requisitos: Windows 10 u 11, 64 bits.

### Limitaciones conocidas

- El instalador todavía no está firmado (aviso de SmartScreen).
- El OCR del cabilio no está disponible (no hay modelo Tesseract); la interfaz sí está traducida.

---

SHA-256 `CriCriDocumentBuilder-Setup-0.9.0.0.exe` : `A17B007D2484A078C39F7018D39DAD3B50B85B7FF9FD7E88E9EB9D3C430C4D72`
