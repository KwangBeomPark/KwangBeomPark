*Read this in another language: [English](README.md), [한국어](README.ko.md)*

# Kwang Beom Park

**Senior Finance Manager (Finance Head) · Finance transformation & process automation · Warsaw, Poland**

I lead business control, customer credit, collections, accounting team operations, and tax filings. I also build the tools this work needs, for data clean-up, month-end routines, and reporting.

I define the problem, the control rules, and the acceptance criteria. I build with AI coding tools and check the results before use.

[LinkedIn](https://www.linkedin.com/in/kwangbeompark) · [Email](mailto:park.kwangbeomi@gmail.com)

---

## One example: how a decimal comma makes an amount 100 times larger

In Poland `12,34` means twelve point three four. A script that simply removes commas reads it as `1234` without an error. If only a few rows in a large file are affected, the total can still look plausible. [DataRefinery](https://github.com/KwangBeomPark/04_DataRefinery) handles it this way when you sum a file with the number format set to Polish:

| Value in the file | If commas and spaces are simply removed | DataRefinery |
| :--- | ---: | ---: |
| `1 234,56` | 123456 | **1234.56** |
| `12,34` | 1234 | **12.34** |
| `-7,50` | -750 | **-7.50** |
| `12.34` (another format mixed in) | 12.34, with no warning | **Stops, names the value, and saves nothing** |

The last row is the point. When a value does not fit the chosen format, the tool does not guess. A person decides.

---

## Selected projects

| Project | The problem | What it does | When work data leaves the PC |
| :--- | :--- | :--- | :--- |
| [**DataRefinery**](https://github.com/KwangBeomPark/04_DataRefinery) | Exports arrive with broken rows, mixed encodings, and European number formats | Cleans the files and builds report-ready datasets with DuckDB | Only when you publish files to a shared folder |
| [**SwiftDeck**](https://github.com/KwangBeomPark/02_SwiftDeck) | Every month-end needs the same folders, prompts, and standard text | Puts folders, saved prompts, and standard text behind hotkeys | Only when you click Translate: the text goes to Google |
| [**PPT Add-in**](https://github.com/KwangBeomPark/03_vba_PPT_Addin) | Slides from several people never match | Aligns shapes and tables, unifies fonts, and lets you email selected slides for review | Only when you send the slides |
| [**ClipOCR-Pro**](https://github.com/KwangBeomPark/01_ClipOCR-Pro) | Figures are locked in screenshots and scans | Captures the screen and runs on-device OCR in English, Korean, and Polish | Only when you run a translation: the image or text goes to Google |

These apps also contact GitHub to look for new versions.

More tools are in my [repositories](https://github.com/KwangBeomPark?tab=repositories).

---

## How I build and check

- **Finance first.** Each project starts from a task that costs time or causes errors.
- **AI writes much of the code. I set the controls and verify the results.** I define what must never happen, such as saving a total that includes an unreadable amount, and turn it into an automated test where possible.
- **Verifiable.** GitHub Actions shows the automated check results for DataRefinery, SwiftDeck, and ClipOCR-Pro. All three publish code-signed installers with SHA-256 checksums.
- **Built for finance users, not developers.** Every project has a README in English, Korean, and Polish.

---

## Skills and languages

- **Finance:** business control, credit and collections, accounting (IFRS), Polish tax filings (VAT, JPK_V7)
- **Tools:** SQL and DuckDB, Python, Excel and Power Query, VBA, AutoHotkey
- **Languages:** Korean (native), English (professional), Polish (basic)

---

*These are personal projects. They are not my employer's products, and the demos use synthetic sample data.*
