# Fispera — pre-accounting web app and GİB e-Arşiv / e-Fatura portal extension

**Invoices, expenses, customers and suppliers (cari), stock, cash and bank, cheques and notes, trial balance (mizan) and ledger in one web app — plus a browser extension that fills your e-Arşiv and e-Fatura invoices on GİB's own portals and brings incoming e-invoices into Fispera.**

[Open the app](https://webapp.fispera.com) · [fispera.com](https://www.fispera.com/en/index.html) · [Browser extension](https://www.fispera.com/en/browser-extension.html) · [Support](https://www.fispera.com/en/support.html) · [Türkçe](#türkçe)

Fispera is a pre-accounting (ön muhasebe) workspace for businesses in Türkiye. Sales and purchase invoices, contacts, stock, cash and bank accounts and cheques live in one ledger, and the month ends with an export your accountant can use.

> This repository is the product page. It holds documentation and links, not the source code of the service.

---

## What Fispera covers

| Area | What you do there |
|---|---|
| Sales and invoices | Invoices with line items, discounts, VAT and withholding (tevkifat); approve, cancel, restore, archive; turn a quote or order into an invoice; share a link the customer opens without signing in |
| Expenses | Purchase invoices, plus salary, tax and bank expenses, each with its own payment |
| Customers and suppliers (cari) | One card per company or person, statement of account, collections and payments from the card |
| Products and stock | Goods and services in one catalogue; stock in, out, count, adjustment and transfer, per warehouse; low-stock list and stock value |
| Cash and bank | Cash, bank, credit card and POS accounts, each in its own currency; transfers between accounts |
| Bank statement matching | Import the statement as CSV and match each line to the document waiting for it |
| Cheques and notes | Portfolio, deposited, collected, endorsed, outstanding, paid, bounced |
| Reports | Income and expense, VAT summary, cash position, cash-flow forecast, expenses by category, receivables and payables ageing |
| Bookkeeping | Trial balance (mizan) and ledger (defter-i kebir) |
| Exports | Receivables and payables ageing as XLSX; one accountant export as ZIP |
| Bulk import | Contacts and products from a CSV template |
| Companies and roles | Several companies under one login; owner, admin, accountant, staff and viewer roles; audit trail |

The web app is in English and Turkish.

## GİB e-Arşiv and e-Fatura portals: the browser extension

**Fispera — GİB Portals** works on GİB's own e-Arşiv Portal and e-Fatura Portal, inside the session you open yourself.

**Issuing an invoice**

1. Once, in Fispera's settings: set the e-Document channel to "I issue them myself on GİB's portals". The document is then issued by you, on GİB's portal; Fispera prepares it and the extension fills the form.
2. In Fispera, approve the invoice and choose "Issue e-Archive invoice" or "Issue e-Invoice".
3. Sign in to the GİB e-Arşiv Portal or e-Fatura Portal with your own password.
4. Press "Fill in portal" in the side panel. Buyer, rows, units, VAT and withholding go into the portal form.
5. The extension compares the portal's own row amounts, VAT and amount payable with Fispera, and tells you if they differ. You check the form and press "Oluştur".
6. e-Arşiv: you confirm GİB's SMS code. e-Fatura: you sign the draft with GİB's signing tool (GİB İmzalama Aracı) and your e-seal, then press "Gönder".
7. The extension writes the GİB document number, the ETTN and the document's HTML (and its XML, when the portal provides it) to the invoice in Fispera.

**Incoming e-invoices**

Pick a period (last 30 days, 3 months or 6 months) and press "Bring incoming invoices into Fispera". Invoices in the e-Fatura Portal inbox land in Fispera's incoming e-documents; Fispera reads the sender, date, VAT and totals from the invoice XML and keeps each invoice once. An invoice you accept in Fispera becomes a draft purchase invoice. The accept or reject answer to the sender is given in the portal, with your e-seal.

**What the extension checks, and what it leaves to you**

- If the tax number signed in to the portal is not your Fispera company's, nothing is typed.
- Before typing, the extension checks the portal form; a missing field stops the fill and is reported.
- An incoming invoice is saved only when it is addressed to your company.
- Pressing "Oluştur", signing, the SMS confirmation, cancelling and deleting stay with you.
- Your GİB password never enters the extension or Fispera.
- It runs only on the GİB portal addresses and on Fispera.

| Browser | Store |
|---|---|
| Chrome (116 or later) | [Chrome Web Store](https://chromewebstore.google.com/detail/goepnadhaagglmnombfpjimjjpclbmnp) |
| Microsoft Edge | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ocelmnijblinmehdopbemafgpfijlobh) |
| Firefox | [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/fispera-gib-portals/) |

## FAQ

- **What is pre-accounting software?** — The day-to-day books of a business: invoices, expenses, what customers owe and what you owe suppliers, stock, cash and bank. Fispera keeps them in one ledger and hands your accountant the trial balance, the ledger and a ZIP export.
- **How do I issue an e-Arşiv invoice on the GİB portal with Fispera?** — With the e-Document channel set to "I issue them myself on GİB's portals", approve the invoice in Fispera, sign in to the GİB e-Arşiv Portal, press "Fill in portal" in the extension, check the form, press "Oluştur" and confirm GİB's SMS code. The document number comes back to Fispera on its own.
- **Can I issue an e-Fatura on the e-Fatura Portal?** — Yes, if your company is registered with GİB as an e-Fatura user. Signing needs GİB's signing tool running on your computer and your e-seal.
- **How do I bring incoming e-invoices from the e-Fatura Portal into my books?** — Sign in to the e-Fatura Portal and use "Bring incoming invoices into Fispera" in the extension.
- **Does the extension see my GİB password?** — No. You sign in to the portal yourself; the extension connects to Fispera with your open Fispera session.
- **Is Fispera open source?** — No. This repository is the product page; the service's source code is not here.

[fispera.com](https://www.fispera.com/en/index.html) · [Reports](https://www.fispera.com/en/feature-reports.html) · [Privacy](https://www.fispera.com/en/legal/privacy.html) · [Terms](https://www.fispera.com/en/legal/terms.html)

---

## Türkçe

### Fispera: web tabanlı ön muhasebe programı ve GİB portalı eklentisi

Fispera, Türkiye'deki işletmeler için ön muhasebe programıdır: satış ve alış faturaları, cari hesap, stok, kasa ve banka, çek ve senet tek defterde; ay sonunda mali müşavire düzenli bir çıktı. e-Arşiv ve e-Fatura belgelerinizi GİB'in kendi portallarında kesersiniz; "Fispera — GİB Portalları" eklentisi formu sizin yerinize doldurur.

[Uygulamayı aç](https://webapp.fispera.com) · [fispera.com](https://www.fispera.com/tr/index.html) · [Tarayıcı eklentisi](https://www.fispera.com/tr/browser-extension.html) · [Destek](https://www.fispera.com/tr/support.html)

### Neler var

- **Satış faturası** — satır, iskonto, KDV ve tevkifat; onayla, iptal et, geri al, arşivle; teklif ya da siparişi faturaya çevir; müşterinin giriş yapmadan açtığı paylaşım bağlantısı
- **Giderler** — alış faturası; maaş, vergi ve banka giderleri, her biri kendi ödemesiyle
- **Cari hesap takibi** — müşteri ve tedarikçi kartı, cari ekstre, karttan tahsilat ve ödeme
- **Stok takibi** — ürün ve hizmet kataloğu; depo bazında giriş, çıkış, sayım, düzeltme ve depolar arası transfer; düşük stok listesi ve stok değeri
- **Kasa ve banka** — kasa, banka, kredi kartı ve POS hesapları, her biri kendi para biriminde; virman
- **Banka ekstresi eşleştirme** — ekstreyi CSV olarak içe al, her satırı bekleyen belgeyle eşleştir
- **Çek ve senet takibi** — portföyde, tahsile verildi, tahsil edildi, ciro edildi, vadesi bekliyor, ödendi, karşılıksız
- **Raporlar** — gelir-gider, KDV özeti, nakit durumu, nakit akış tahmini, kategoriye göre gider, alacak ve borç yaşlandırma
- **Defter** — mizan ve defter-i kebir
- **Çıktılar** — alacak ve borç yaşlandırma XLSX; mali müşavir için tek ZIP
- **Toplu içe aktarma** — cari ve ürünler CSV şablonuyla
- **Çok şirket, tek giriş** — sahip, yönetici, muhasebeci, personel ve izleyici rolleri; denetim izi

### e-Arşiv fatura nasıl kesilir? (GİB e-Arşiv Portalı)

1. Bir kez, Fispera ayarlarında: e-Belge kanalı olarak "GİB portallarında kendim keserim"i seçin. Belgeyi GİB'in portalında siz kesersiniz; Fispera hazırlar, eklenti formu doldurur.
2. Fispera'da faturayı onaylayın ve "e-Arşiv fatura kes"i seçin.
3. GİB e-Arşiv Portalı'na kendi şifrenizle girin.
4. Eklentinin yan panelinde "Portalda doldur"a basın: alıcı, satırlar, birimler, KDV ve tevkifat portal formuna yazılır.
5. Eklenti portalın hesapladığı satır tutarlarını, KDV'yi ve ödenecek tutarı Fispera ile karşılaştırır. Kontrol edip "Oluştur"a basarsınız.
6. GİB'in SMS kodunu onaylarsınız; belge numarası, ETTN ve HTML (portal verdiğinde XML de) Fispera'daki faturaya kendiliğinden işlenir.

**e-Fatura Portalı'nda** adımlar aynıdır; yalnız onay farklıdır: "Taslaklar"da "Onay (İmza Aracıyla)" ile GİB İmzalama Aracı ve mali mührünüzle imzalar, "Gönder"e basarsınız. e-Fatura Portalı'nda yalnız GİB'e e-Fatura mükellefi olarak kayıtlı firma fatura kesebilir.

### Gelen e-Faturalar

Yan panelde dönemi seçin (son 30 gün, 3 ay ya da 6 ay) ve "Gelen faturaları Fispera'ya aktar"a basın. e-Fatura Portalı'nın Gelen Kutusu'ndaki faturalar Fispera'nın gelen e-belgelerine düşer; gönderen, tarih, KDV ve toplam faturanın XML'inden okunur, her fatura bir kez kaydedilir. Fispera'da kabul ettiğiniz fatura taslak alış faturası olur. Kabul ya da ret yanıtını portalda mali mührünüzle verirsiniz.

### Eklentinin denetledikleri ve size bıraktıkları

- Portalda giriş yapan vergi numarası Fispera firmanızınki değilse hiçbir şey yazılmaz.
- Yazmadan önce portal formu denetlenir; eksik alan doldurmayı durdurur ve bildirilir.
- Gelen fatura yalnız alıcısı bu firma ise kaydedilir.
- "Oluştur", imza, SMS onayı, iptal ve silme sizde kalır.
- GİB şifreniz ne eklentiye ne Fispera'ya girer.
- Eklenti yalnız GİB portal adreslerinde ve Fispera'da çalışır.

İndir: [Chrome Web Store](https://chromewebstore.google.com/detail/goepnadhaagglmnombfpjimjjpclbmnp) (Chrome 116 ve üstü) · [Edge Eklentileri](https://microsoftedge.microsoft.com/addons/detail/ocelmnijblinmehdopbemafgpfijlobh) · [Firefox Eklentileri](https://addons.mozilla.org/tr/firefox/addon/fispera-gib-portals/)

### Sık sorulanlar

- **Ön muhasebe programı nedir?** — İşletmenin günlük defteri: fatura, gider, alacak ve borç, stok, kasa ve banka. Fispera bunları tek defterde tutar; mali müşavire mizan, kebir ve ZIP çıktısı verir.
- **Cari hesap ve stok aynı programda mı?** — Evet. Cari kart, cari ekstre ve depo bazında stok aynı defteri okur.
- **Çek senet takibini Excel yerine nerede yaparım?** — Fispera'nın çek ve senet ekranında; her belge portföyden tahsile, ciroya ya da karşılıksıza kadar durumuyla izlenir.
- **GİB şifremi eklentiye girer miyim?** — Hayır. Portala kendi şifrenizle siz girersiniz; eklenti Fispera'ya açık Fispera oturumunuzla bağlanır.
- **Gelen e-Faturaları portaldan nasıl alırım?** — e-Fatura Portalı'na girip eklentideki "Gelen faturaları Fispera'ya aktar" ile.
- **Fispera açık kaynak mı?** — Hayır. Bu depo ürün sayfasıdır; hizmetin kaynak kodu burada değildir.

[fispera.com](https://www.fispera.com/tr/index.html) · [Raporlar](https://www.fispera.com/tr/feature-reports.html) · [Gizlilik](https://www.fispera.com/tr/legal/privacy.html) · [Kullanım koşulları](https://www.fispera.com/tr/legal/terms.html)

---

Fispera is built by [EGEROBOT](https://github.com/egerobot).
