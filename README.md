# Fispera — multi-country pre-accounting web app

**Invoices, expenses, customers and suppliers, stock, cash and bank, cheques and notes, trial balance and ledger in one web app — for a company in any of 57 countries, in its own currency. Full country packs for the United States and Türkiye.**

[Open the app](https://webapp.fispera.com) · [fispera.com](https://www.fispera.com/en/index.html) · [Support](https://www.fispera.com/en/support.html) · [Türkçe](#türkçe)

Fispera is a pre-accounting (bookkeeping) workspace for small businesses. Sales and purchase invoices, contacts, stock, cash and bank accounts and cheques live in one ledger, and the month ends with an export your accountant can use. Each company is opened in its own country: the country decides the functional currency, number and date formats, the chart of accounts and the tax ID check (national checks in the full packs, a general format check elsewhere).

> This repository is the product page. It holds documentation and links, not the source code of the service.

---

## What every company gets, in every country

| Area | What you do there |
|---|---|
| Sales and invoices | Invoices with line items, discounts and tax; approve, cancel, restore, archive; turn a quote or order into an invoice; share a link the customer opens without signing in; on a foreign-currency invoice the rate is filled from the official source for the issue date, and the exchange difference is worked out on collection or payment (countries under [Exchange rates](#exchange-rates)) |
| Expenses | Purchase invoices and other expenses, each with its own payment |
| Customers and suppliers | One card per company or person, statement of account, collections and payments from the card |
| Products and stock | Goods and services in one catalogue; stock in, out, count, adjustment and transfer, per warehouse; low-stock list and stock value |
| Cash and bank | Cash, bank, credit card and POS accounts, each in its own currency; transfers between accounts |
| Bank statement matching | Import the statement as CSV and match each line to the document waiting for it |
| Cheques and notes | Portfolio, deposited, collected, endorsed, outstanding, paid, bounced |
| Reports | Income and expense, tax summary, cash position, cash-flow forecast, expenses by category, receivables and payables ageing |
| Bookkeeping | Trial balance and ledger |
| Exports | Receivables and payables ageing as XLSX; one accountant export as ZIP |
| Bulk import | Contacts and products from a CSV template |
| Companies and roles | Belong to several companies under one login and switch between them, each company in its own country; owner, admin, accountant, staff and viewer roles; audit trail |

Tax rates are defined by the company itself. Only Türkiye has a built-in standard rate (20%); elsewhere Fispera assumes no rate.

The web app is in English and Turkish.

## Supported countries

A company can be opened in 57 countries. Two of them have a **full country pack** — the country's own chart of accounts, tax ID types and statutory features. The other 55 run on the **international baseline**: the country's own currency and formatting, a neutral chart of accounts and a tax ID format check, with no statutory feature and no assumed tax rate.

### Full packs

| Country | Currency | What the pack adds |
|---|---|---|
| **United States** | USD | Chart of accounts mapped to Schedule C lines; EIN, SSN and ITIN checks; the federal return form for the business entity (Schedule C, Form 1065, Form 1120-S, Form 1120) with a form report; vendor W-9 status and Form 1099 tracking; estimated tax |
| **Türkiye** | TRY | Uniform chart of accounts (Tek Düzen Hesap Planı); VKN and TCKN checks; 20% standard VAT; VAT withholding (tevkifat) and income withholding (stopaj) on invoices; tax office; the GİB portal browser extension (below) |

### International baseline — 55 countries

Each runs in its own currency, with a neutral chart of accounts and a general tax ID format check.

| Region | Countries (currency) |
|---|---|
| European Union — euro area | Austria, Belgium, Bulgaria, Croatia, Cyprus, Estonia, Finland, France, Germany, Greece, Ireland, Italy, Latvia, Lithuania, Luxembourg, Malta, Netherlands, Portugal, Slovakia, Slovenia, Spain (EUR) |
| European Union — own currency | Czechia (CZK), Denmark (DKK), Hungary (HUF), Poland (PLN), Romania (RON), Sweden (SEK) |
| Rest of Europe | United Kingdom (GBP), Switzerland (CHF), Norway (NOK), Iceland (ISK), Ukraine (UAH) |
| Eurasia | Russia (RUB), Kazakhstan (KZT), Azerbaijan (AZN), Georgia (GEL) |
| Americas | Canada (CAD), Mexico (MXN) |
| East and South-East Asia | China (CNY), Japan (JPY), South Korea (KRW), Taiwan (TWD), Hong Kong (HKD), Singapore (SGD), Malaysia (MYR), Thailand (THB), Vietnam (VND), Indonesia (IDR), Philippines (PHP) |
| South Asia, Oceania, Gulf | India (INR), Australia (AUD), New Zealand (NZD), United Arab Emirates (AED), Saudi Arabia (SAR), Qatar (QAR) |

The live list comes from the API: `GET https://client-api.fispera.com/api/v1/countries`.

### Exchange rates

Fispera fetches exchange rates from six official publishers, three times a day, and uses them for the countries below. Countries not listed here have no official rate source set yet.

| Publisher | Countries |
|---|---|
| Central Bank of the Republic of Türkiye (TCMB) | Türkiye |
| Federal Reserve H.10 release | United States |
| European Central Bank reference rates | Austria, Belgium, Bulgaria, Croatia, Cyprus, Estonia, Finland, France, Greece, Ireland, Italy, Latvia, Lithuania, Luxembourg, Malta, Netherlands, Portugal, Slovakia, Slovenia, Spain |
| HM Revenue & Customs monthly rates | United Kingdom |
| Central Bank of Russia | Russia |
| CFETS central parity | China |

## Türkiye: GİB e-Arşiv and e-Fatura portal extension

For companies in Türkiye, the **Fispera — GİB Portals** browser extension works on GİB's own e-Arşiv Portal and e-Fatura Portal, inside the session you open yourself. You issue the document on GİB's portal; Fispera prepares it and the extension fills the form.

1. Once, in Fispera's settings: set the e-Document channel to "I issue them myself on GİB's portals".
2. In Fispera, approve the invoice and choose "Issue e-Archive invoice" or "Issue e-Invoice".
3. Sign in to the GİB portal with your own password and press "Fill in portal" in the side panel.
4. The extension compares the portal's own row amounts, VAT and amount payable with Fispera and tells you if they differ. You check the form and press "Oluştur".
5. e-Arşiv: you confirm GİB's SMS code. e-Fatura: you sign the draft with GİB's signing tool and your e-seal, then press "Gönder".
6. The GİB document number, the ETTN and the document's HTML (and its XML, when the portal provides it) are written to the invoice in Fispera.

It also brings incoming e-invoices from the e-Fatura Portal inbox into Fispera (last 30 days, 3 months or 6 months); an invoice you accept becomes a draft purchase invoice. Pressing "Oluştur", signing, the SMS confirmation, cancelling and deleting stay with you; your GİB password never enters the extension or Fispera.

[Chrome Web Store](https://chromewebstore.google.com/detail/goepnadhaagglmnombfpjimjjpclbmnp) (Chrome 116 or later) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ocelmnijblinmehdopbemafgpfijlobh) · [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/fispera-gib-portals/) · [Extension page](https://www.fispera.com/en/browser-extension.html)

## FAQ

- **Which countries does Fispera support?** — 57. The United States and Türkiye have full country packs; the other 55 run on the international baseline in their own currency. See [Supported countries](#supported-countries).
- **Does Fispera calculate VAT or sales tax for my country?** — In Türkiye the standard VAT rate and withholding rules are built in. In the United States and in the baseline countries a document line carries the tax rate you define; Fispera assumes no rate.
- **Can one login work in companies in different countries?** — Yes, if you are a member of each company. Each company is opened in its own country and keeps its own currency and chart of accounts.
- **What does my accountant get?** — The trial balance, the ledger and a ZIP export.
- **Does Fispera issue e-invoices for me?** — No. In Türkiye you issue e-Arşiv and e-Fatura documents yourself on GİB's portals; the extension fills the form.
- **Is Fispera open source?** — No. This repository is the product page; the service's source code is not here.

[fispera.com](https://www.fispera.com/en/index.html) · [Reports](https://www.fispera.com/en/feature-reports.html) · [Privacy](https://www.fispera.com/en/legal/privacy.html) · [Terms](https://www.fispera.com/en/legal/terms.html)

---

## Türkçe

### Fispera: çok ülkeli, web tabanlı ön muhasebe programı

Fispera küçük işletmeler için ön muhasebe programıdır: satış ve alış faturaları, cari hesap, stok, kasa ve banka, çek ve senet tek defterde; ay sonunda mali müşavire düzenli bir çıktı. Her firma kendi ülkesinde açılır; ülke, firmanın para birimini, sayı ve tarih biçimini, hesap planını ve vergi numarası denetimini belirler (tam paketlerde ülkenin kendi denetimi, diğerlerinde genel biçim denetimi). Firma 57 ülkeden birinde açılabilir; ABD ve Türkiye için tam ülke paketi vardır.

[Uygulamayı aç](https://webapp.fispera.com) · [fispera.com](https://www.fispera.com/tr/index.html) · [Destek](https://www.fispera.com/tr/support.html)

### Her ülkede her firmaya

- **Satış faturası** — satır, iskonto ve vergi; onayla, iptal et, geri al, arşivle; teklif ya da siparişi faturaya çevir; müşterinin giriş yapmadan açtığı paylaşım bağlantısı; dövizli faturada kur, düzenleme tarihindeki resmî kaynaktan gelir, kur farkı tahsilat ya da ödemede hesaplanır (ülkeler "Döviz kurları" bölümünde)
- **Giderler** — alış faturası ve diğer giderler, her biri kendi ödemesiyle
- **Cari hesap takibi** — müşteri ve tedarikçi kartı, cari ekstre, karttan tahsilat ve ödeme
- **Stok takibi** — ürün ve hizmet kataloğu; depo bazında giriş, çıkış, sayım, düzeltme ve depolar arası transfer; düşük stok listesi ve stok değeri
- **Kasa ve banka** — kasa, banka, kredi kartı ve POS hesapları, her biri kendi para biriminde; virman
- **Banka ekstresi eşleştirme** — ekstreyi CSV olarak içe al, her satırı bekleyen belgeyle eşleştir
- **Çek ve senet takibi** — portföyde, tahsile verildi, tahsil edildi, ciro edildi, vadesi bekliyor, ödendi, karşılıksız
- **Raporlar** — gelir-gider, vergi özeti, nakit durumu, nakit akış tahmini, kategoriye göre gider, alacak ve borç yaşlandırma
- **Defter** — mizan ve büyük defter
- **Çıktılar** — alacak ve borç yaşlandırma XLSX; mali müşavir için tek ZIP
- **Toplu içe aktarma** — cari ve ürünler CSV şablonuyla
- **Çok şirket, tek giriş** — üyesi olduğunuz firmalar arasında geçiş, her firma kendi ülkesinde; sahip, yönetici, muhasebeci, personel ve izleyici rolleri; denetim izi

Vergi oranlarını firma kendisi tanımlar. Yalnız Türkiye'de yerleşik genel oran vardır (%20); diğer ülkelerde Fispera oran varsaymaz. Web uygulaması İngilizce ve Türkçedir.

### Desteklenen ülkeler

- **Tam paket — ABD:** Schedule C satırlarına bağlı hesap planı; EIN, SSN ve ITIN denetimi; şirket türüne göre federal beyanname formu (Schedule C, Form 1065, Form 1120-S, Form 1120) ve form raporu; tedarikçi W-9 durumu ve Form 1099 takibi; tahmini vergi.
- **Tam paket — Türkiye:** Tek Düzen Hesap Planı; VKN ve TCKN denetimi; %20 genel KDV oranı; faturada KDV tevkifatı ve stopaj; vergi dairesi; GİB portal eklentisi.
- **Uluslararası taban — 55 ülke:** ülkenin kendi para birimi ve biçimi, nötr hesap planı, genel vergi numarası biçim denetimi; yasal özellik ve varsayılan vergi oranı yoktur.
  - Avro bölgesi: Almanya, Avusturya, Belçika, Bulgaristan, Estonya, Finlandiya, Fransa, Hırvatistan, Hollanda, İrlanda, İspanya, İtalya, Kıbrıs, Letonya, Litvanya, Lüksemburg, Malta, Portekiz, Slovakya, Slovenya, Yunanistan
  - AB, kendi para birimiyle: Çekya, Danimarka, Macaristan, Polonya, Romanya, İsveç
  - Avrupa'nın geri kalanı: Birleşik Krallık, İsviçre, Norveç, İzlanda, Ukrayna
  - Avrasya: Rusya, Kazakistan, Azerbaycan, Gürcistan
  - Amerika: Kanada, Meksika
  - Doğu ve Güneydoğu Asya: Çin, Japonya, Güney Kore, Tayvan, Hong Kong, Singapur, Malezya, Tayland, Vietnam, Endonezya, Filipinler
  - Güney Asya, Okyanusya, Körfez: Hindistan, Avustralya, Yeni Zelanda, Birleşik Arap Emirlikleri, Suudi Arabistan, Katar

### Döviz kurları

Fispera döviz kurlarını altı resmî kaynaktan günde üç kez çeker ve aşağıdaki ülkelerde kullanır. Burada olmayan ülkeler için henüz resmî kur kaynağı tanımlı değildir.

- **TCMB:** Türkiye
- **Federal Reserve H.10:** ABD
- **Avrupa Merkez Bankası referans kurları:** Avusturya, Belçika, Bulgaristan, Estonya, Finlandiya, Fransa, Hırvatistan, Hollanda, İrlanda, İspanya, İtalya, Kıbrıs, Letonya, Litvanya, Lüksemburg, Malta, Portekiz, Slovakya, Slovenya, Yunanistan
- **HMRC aylık kurları:** Birleşik Krallık
- **Rusya Merkez Bankası:** Rusya
- **CFETS merkezî parite:** Çin

### Türkiye: GİB e-Arşiv ve e-Fatura portal eklentisi

Türkiye'deki firmalar için "Fispera — GİB Portalları" eklentisi GİB'in kendi e-Arşiv Portalı ve e-Fatura Portalı'nda, sizin açtığınız oturumda çalışır. Belgeyi GİB'in portalında siz kesersiniz; Fispera hazırlar, eklenti formu doldurur.

1. Bir kez, Fispera ayarlarında: e-Belge kanalı olarak "GİB portallarında kendim keserim"i seçin.
2. Fispera'da faturayı onaylayın ve "e-Arşiv fatura kes" ya da "e-Fatura kes"i seçin.
3. GİB portalına kendi şifrenizle girin, eklentinin yan panelinde "Portalda doldur"a basın.
4. Eklenti portalın hesapladığı satır tutarlarını, KDV'yi ve ödenecek tutarı Fispera ile karşılaştırır, fark varsa söyler. Kontrol edip "Oluştur"a basarsınız.
5. e-Arşiv'de GİB'in SMS kodunu onaylarsınız; e-Fatura'da taslağı GİB İmzalama Aracı ve mali mührünüzle imzalayıp "Gönder"e basarsınız.
6. Belge numarası, ETTN ve HTML (portal verdiğinde XML de) Fispera'daki faturaya kendiliğinden işlenir.

Eklenti e-Fatura Portalı'nın Gelen Kutusu'ndaki faturaları da Fispera'ya aktarır (son 30 gün, 3 ay ya da 6 ay); kabul ettiğiniz fatura taslak alış faturası olur. "Oluştur", imza, SMS onayı, iptal ve silme sizde kalır; GİB şifreniz ne eklentiye ne Fispera'ya girer.

İndir: [Chrome Web Store](https://chromewebstore.google.com/detail/goepnadhaagglmnombfpjimjjpclbmnp) (Chrome 116 ve üstü) · [Edge Eklentileri](https://microsoftedge.microsoft.com/addons/detail/ocelmnijblinmehdopbemafgpfijlobh) · [Firefox Eklentileri](https://addons.mozilla.org/tr/firefox/addon/fispera-gib-portals/) · [Eklenti sayfası](https://www.fispera.com/tr/browser-extension.html)

### Sık sorulanlar

- **Fispera hangi ülkelerde kullanılır?** — 57 ülkede. ABD ve Türkiye tam ülke paketiyle, diğer 55 ülke uluslararası tabanla, kendi para birimleriyle.
- **Tek girişle farklı ülkelerdeki firmalarda çalışabilir miyim?** — Evet, her firmaya üye olduğunuz sürece. Her firma kendi ülkesinde açılır, kendi para birimini ve hesap planını tutar.
- **Fispera benim adıma e-fatura keser mi?** — Hayır. Türkiye'de e-Arşiv ve e-Fatura belgelerini GİB'in portalında siz kesersiniz; eklenti formu doldurur.
- **GİB şifremi eklentiye girer miyim?** — Hayır. Portala kendi şifrenizle siz girersiniz; eklenti Fispera'ya açık Fispera oturumunuzla bağlanır.
- **Fispera açık kaynak mı?** — Hayır. Bu depo ürün sayfasıdır; hizmetin kaynak kodu burada değildir.

[fispera.com](https://www.fispera.com/tr/index.html) · [Raporlar](https://www.fispera.com/tr/feature-reports.html) · [Gizlilik](https://www.fispera.com/tr/legal/privacy.html) · [Kullanım koşulları](https://www.fispera.com/tr/legal/terms.html)

---

Fispera is built by [EGEROBOT](https://github.com/egerobot).
