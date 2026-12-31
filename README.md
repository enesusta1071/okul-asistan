# okul-asistan
Şehit Yunus Çiçek MTAL - Okul Asistan Android Uygulaması

## 2026-2027 MEB Lise Resmi Tatiller API (JSON)

2026-2027 eğitim-öğretim yılı MEB çalışma takvimi, ara tatiller, yarıyıl tatili, yılbaşı, milli ve dini bayram bilgileri JSON formatında dışarıdan doğrudan çekilebilir durumdadır.

### Veri Çekme Adresleri (GET)

- **GitHub Raw:**
  ```
  https://raw.githubusercontent.com/enesusta1071/okul-asistan/main/api/tatiller-2026-2027.json
  ```
- **jsDelivr CDN (önerilen, hızlı JSON yanıtı):**
  ```
  https://cdn.jsdelivr.net/gh/enesusta1071/okul-asistan@main/api/tatiller-2026-2027.json
  ```

### Kategori Değerleri (`kategori`)

| Değer | Açıklama |
| --- | --- |
| `resmi_tatil` | Yılbaşı ve ulusal / resmi bayramlar |
| `dini_bayram` | Ramazan ve Kurban Bayramı (arefeler dahil) |
| `ara_tatil` | 1. ve 2. dönem MEB ara tatilleri |
| `yariyil_tatili` | Yarıyıl (15 tatil / sömestr) |
| `yaz_tatili` | Yaz tatili başlangıcı |

### Örnek Kullanım

**cURL:**
```bash
curl -s https://raw.githubusercontent.com/enesusta1071/okul-asistan/main/api/tatiller-2026-2027.json
```

**JavaScript / Fetch:**
```js
const res = await fetch(
  "https://raw.githubusercontent.com/enesusta1071/okul-asistan/main/api/tatiller-2026-2027.json"
);
const data = await res.json();
console.log(data.tatiller);
```
