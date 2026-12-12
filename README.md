# Donusturucu-FileConverter v1.0-beta

# EN English

**Donusturucu-FileConverter** is a lightweight desktop tool built to make everyday file conversions straightforward and hassle-free.

It is currently in **Beta**, and I am actively refining it based on real-world use and feedback.

---

## Features

* **CSV to Excel (XLSX)** conversion
* **PDF to Word (DOCX)** conversion
* Optional numeric formatting for Excel output
* Clean, straightforward interface
* Drag-and-drop file support
* Windows desktop application built with WinForms

---

## Supported Conversions

| Source File | Target File |
| --- | --- |
| CSV | Excel (.xlsx) |
| PDF | Word (.docx) |

---

## Technology Stack

* **Language:** C# (.NET)
* **UI Framework:** WinForms
* **CSV Processing:** CsvHelper
* **Excel Generation:** ClosedXML
* **PDF to Word Conversion:** Microsoft Word Interop

> **Note:** Microsoft Word must be installed on your system for PDF to Word conversion to work.

---

## Why Can PDF to Word Conversion Take Longer?

Turning a PDF into an editable Word document is inherently more involved than many standard file conversions.

This tool relies on **Microsoft Word's built-in PDF import engine** so that:

* Tables hold their structure
* Images stay intact
* Page layout is preserved
* Special and non-English characters come through cleanly

Because Word handles the heavy lifting in the background, processing time depends on the size and complexity of the file. This isn't a bug or bottleneck—it's a deliberate choice to keep formatting and document quality intact.

---

## About the Beta Version

This release is in **Beta**.

In practical terms:

* The app runs and is ready for everyday use
* Core features are in place and stable
* Performance tweaks may still land
* Feedback and bug reports are always welcome

Upcoming work focuses on:

* Better performance
* Support for additional formats
* Smoother day-to-day usability

---

## TR Türkçe

**Donusturucu-FileConverter**, günlük dosya dönüştürme işlerini pratik, sade ve yorucu olmayan bir şekilde halletmek için geliştirdiğim bir **masaüstü uygulamasıdır**.

Proje şu anda **Beta** aşamasında; gelen geri bildirimler ve ihtiyaçlar doğrultusunda gelişmeye devam ediyor.

---

## Özellikler

* **CSV - Excel (XLSX)** dönüştürme
* **PDF - Word (DOCX)** dönüştürme
* Excel çıktılarında isteğe bağlı sayısal biçimlendirme
* Sade, anlaşılır arayüz
* Sürükle-bırak dosya desteği
* WinForms tabanlı Windows masaüstü uygulaması

---

## Desteklenen Dönüşümler

| Kaynak Dosya | Hedef Dosya |
| --- | --- |
| CSV | Excel (.xlsx) |
| PDF | Word (.docx) |

---

## Teknik Altyapı

* **Dil:** C# (.NET)
* **Arayüz:** WinForms
* **CSV İşleme:** CsvHelper
* **Excel Oluşturma:** ClosedXML
* **PDF - Word:** Microsoft Word Interop

> **Not:** PDF - Word dönüşümünün çalışması için bilgisayarda **Microsoft Word** yüklü olmalıdır.

---

## PDF - Word Dönüşümü Neden Biraz Daha Uzun Sürebilir?

PDF dosyalarını düzenlenebilir Word belgelerine çevirmek, pek çok dosya dönüşümüne kıyasla daha zahmetli bir süreçtir.

Uygulama, bu işlemde **Microsoft Word'ün kendi PDF içe aktarma motorunu** kullanır. Böylece:

* Tablolar
* Görseller
* Sayfa düzeni
* Türkçe ve özel karakterler

mümkün olduğunca bozulmadan korunur.

İşlem arka planda Word üzerinden yürüdüğü için süre, dosyanın boyutuna ve içeriğine göre uzayabilir. Bu durum bir hata değil; hız uğruna belge kalitesinden ödün vermemek için yapılmış bilinçli bir tercih.

---

## Beta Sürüm Hakkında

Uygulama şu an **Beta** sürümünde.

Kısacası:

* Uygulama çalışır durumda ve günlük işlerde kullanılabilir
* Temel özellikler hazır ve kararlı
* Zamanla performans iyileştirmeleri gelebilir
* Görüş ve önerileriniz işime yarar

Önümüzdeki sürümlerde şunlara odaklanmayı planlıyorum:

* Performans iyileştirmeleri
* Yeni dosya formatı destekleri
* Kullanım deneyimini daha da akıcı hale getirmek
