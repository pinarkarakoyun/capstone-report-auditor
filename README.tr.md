# capstone-report-auditor

[English](README.md) | **Türkçe**

Bilgisayar bilimleri, bilgisayar mühendisliği, yazılım mühendisliği ve bilişim alanlarındaki bitirme projesi, tez ve teknik raporları inceleyen bir [Claude Code](https://claude.com/claude-code) skill'i.

Genel yorumlar yapmak yerine sabit bir inceleme sürecini izler ve kanıta önem verir: Her bulgu sorunun yerini gösterir, neden önemli olduğunu açıklar ve ne yapılması gerektiğini söyler.

## Neleri kontrol eder?

- **Kılavuz:** Raporda üniversitenin istediği her şey var mı?
- **Tutarlılık:** Gereksinimler, kullanım senaryoları, diyagramlar, veritabanı tabloları, API uç noktaları, testler ve izlenebilirlik matrisi birbiriyle uyuşuyor mu?
- **Teknik içerik:** Gereksinimler, UML, ER diyagramları, veritabanı tasarımı, API, test, güvenlik ve gizlilik, sürdürülebilirlik iddiaları
- **Akademik yazım ve kaynaklar:** Yapı, anlatım, atıflar ve IEEE biçimi

## Sonuçta ne verir?

1. Numaralı bulguların önem sırasına göre listelendiği bir inceleme raporu (CRITICAL, MAJOR, MINOR, SUGGESTION)
2. Yalnızca siz isterseniz: düzeltilmiş bir kopya ve bütün değişikliklerin kaydı. Özgün dosya hiçbir zaman değiştirilmez.

## Kurulum

```bash
git clone https://github.com/pinarkarakoyun/capstone-report-auditor.git ~/.claude/skills/capstone-report-auditor
```

Ardından yeni bir Claude Code oturumu açın.

## Kullanım

Claude'a iki dosya verin:

1. **Raporunuz**, Word veya PDF olarak. Google Docs kullanıyorsanız en kolayı önce Word ya da PDF olarak indirmektir.
2. **Üniversitenizin kılavuzu**, şablonu veya puanlama tablosu. Bu isteğe bağlıdır. Verilmezse rapor genel akademik kurallara göre incelenir ve bu, inceleme raporunda belirtilir.

Kaynak kodu, test sonuçlarını veya API tanımını da ekleyebilirsiniz. Skill o zaman raporu bunlarla karşılaştırabilir.

```text
Bitirme raporumu incele. Üniversitenin kılavuzu kilavuz.pdf dosyasında.
```

Skill önce inceler, hiçbir şeyi değiştirmez. Sonrasında düzeltme isterseniz bir kopya üzerinde çalışır. Yalnızca bir konuya baktırmak için:

```text
Tezimin sadece kaynakçasını kontrol et.
```

## Sınırları

- Belgeyi inceler, yazılımın çalıştığını kanıtlamaz.
- İntihal kontrolü, sızma testi, yasal uygunluk değerlendirmesi veya not tahmini değildir.
- Skill, Claude'a özellik, test sonucu veya kaynak uydurmamasını söyler; yine de Claude hata yapabilir. Raporunuzu değiştirmeden önce bulguları kendiniz kontrol edin.
- Üniversitenizin yapay zekâ araçlarıyla ilgili kurallarına uyun.

## Dosyalar

| Yol | İçerik |
|---|---|
| `SKILL.md` | İnceleme süreci, önem dereceleri ve bulgu biçimi |
| `references/` | Konulara göre kontrol listeleri; yalnızca raporda gerektiğinde okunur |
| `templates/` | İnceleme raporu ve düzeltme kaydı şablonları |

Skill dosyaları İngilizcedir, ama inceleme sizin yazdığınız dilde hazırlanır.

## Lisans

[MIT](LICENSE)
