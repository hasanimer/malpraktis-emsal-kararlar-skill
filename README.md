# Malpraktis Emsal Kararları için Agent Skill

Türkiye’de tıbbi malpraktis ve hekim sorumluluğu uyuşmazlıklarında emsal karar bulmak, kararları somut olayla karşılaştırmak ve atıfları kontrol etmek için Claude Code ve Codex’te kullanılabilen bir beceri. Aydınlatılmış onam, tıbbi kusur, komplikasyon, bilirkişi incelemesi, tazminat ve yargı yolu gibi konuları kapsar.

## Kurulum ve kullanım

```sh
git clone https://github.com/hasanimer/malpraktis-emsal-kararlar-skill.git malpraktis-emsal-arastirmasi
```

Klonlanan `malpraktis-emsal-arastirmasi` klasörünü kullandığınız aracın kişisel beceri dizinine taşıyın. Yeni bir oturumda beceriyi tablodaki adla çağırın.

| Araç | Kişisel beceri dizini | Çağırma |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `/malpraktis-emsal-arastirmasi` |
| Codex | `$CODEX_HOME/skills/` veya `~/.codex/skills/` | `$malpraktis-emsal-arastirmasi` |

Claude Code’da beceriyi bir projeyle paylaşmak için klasörü o projenin `.claude/skills/` dizinine de ekleyebilirsiniz. [Claude Code beceri belgeleri](https://code.claude.com/docs/en/skills)

Örnek araştırma isteği

```text
Özel hastanede aydınlatılmış onamın kapsamına ilişkin emsalleri bul.
İlgili gerekçeyi, PDF sayfasını ve karar künyesinin doğrulama durumunu göster.
```

Yerel derlemede arama için bir MCP bağlantısı gerekmez. LegalUga MCP bağlıysa beceri ek karar aramak ve bulunan künyeleri ve alıntıları kontrol etmek için onu da kullanır.

## Karar derlemesi

57 Markdown dosyası, kaynak PDF’nin 5.230 sayfasının metnini ve sayfa numaralarını içerir. TSV dizinindeki 6.750 başlık kaydı, kararların geçtiği sayfaları gösterir. Bir karar derlemenin farklı bölümlerinde birden fazla kez yer alabilir.

> **KVKK ve kişisel verilerin korunması:** Derleme metinleri, 6698 sayılı KVKK kapsamında kişisel verilere (özellikle özel nitelikli sağlık verilerine) karşı ek olarak taranmış ve 53 dosyadaki 226 PDF sayfasında toplam **370 geçiş** `...` ile maskelenmiştir. 29.11.2026 tarihli ikinci taramada (tüm metnin baştan sona okunması ve her maskenin ikinci bir okuyucuyla doğrulanması) **35 geçiş** daha maskelenmiştir. Derlemede kişisel verisinin açık kaldığını düşünen ilgililer kaldırma veya ek maskeleme talebi için `info@hasanimer.com` adresine başvurabilir; başvurular KVKK m. 13 uyarınca en kısa sürede ve en geç 30 gün içinde ücretsiz olarak sonuçlandırılır.

- Konuya veya PDF sayfa aralığına göre gezin. [Konu ve sayfa dizini](references/emsal-dizini.md)
- Bir kararın derlemede geçtiği sayfaları ve resmî Bedesten/AYM bağlantılarını bulun. [Karar başlıkları (TSV)](references/karar-basliklari.tsv)
- Metinde arama yapın. [Markdown dosyaları](references/metin/)
- Araştırma ve doğrulama akışını inceleyin. [Beceri yönergesi](SKILL.md)

## KVKK ve üretken yapay zekâ kullanım kuralları

Bu beceri, Kişisel Verileri Koruma Kurumu’nun *Avukatların Mesleki Faaliyetlerinde Kişisel Verilerin Korunmasına İlişkin Uygulama Rehberi* (KVKK Yayınları No: 115, Temmuz 2026) dikkate alınarak yapılandırılmıştır. Beceriyi kullanan avukatların aşağıdaki hususlara uyması gerekir:

- **Veri sorumlusu niteliği:** Avukatlar mesleki faaliyetlerinde kural olarak veri sorumlusudur. KVKK m. 28/1-d’deki yargı makamları istisnası avukatlara uygulanmaz (Kurulun 2020/26 sayılı Kararı); VERBİS kayıt muafiyeti de (Kurulun 2018/32 sayılı Kararı) diğer KVKK yükümlülüklerini ortadan kaldırmaz.
- **Yurt içine ve yurt dışına aktarım (KVKK m. 8 ve m. 9):** Claude, Codex/ChatGPT veya Gemini gibi üretken yapay zekâ araçlarına müvekkil dosyası, dava evrakı veya kişisel veri içeren belge yüklenmesi yalnızca teknik destek ya da hukuki araştırma sayılmaz; hizmet sağlayıcı veya sunucular yurt dışındaysa KVKK m. 9 kapsamında yurt dışına aktarım (yurt içinde mukim olsa dahi m. 8 kapsamında yurt içi aktarım) teşkil eder.
- **Özel nitelikli sağlık verileri ve maskeleme (KVKK m. 4, m. 6, m. 12; 2018/10 sayılı Karar):** Müvekkile, hastaya, hekime veya üçüncü kişilere ait kimlik/iletişim verileri ile epikriz, ameliyat notu, engelli raporu gibi özel nitelikli sağlık verilerini sisteme yüklemeyin. Sorguları yalnızca amaçla bağlantılı, sınırlı, ölçülü ve anonimleştirilmiş hukuki/tıbbi olgularla kurun.
- **Araç politikaları, sır saklama ve veri güvenliği:** Kullanılan yapay zekâ aracının veri saklama, model eğitimi, insan incelemesi, alt veri işleyen ve güvenlik politikalarını inceleyin; Avukatlık Kanunu m. 36 kapsamındaki sır saklama yükümlülüğü, KVKK m. 12 kapsamındaki teknik/idari tedbirler (büro içi kullanım kuralları, çalışan eğitimi, yetki sınırlandırması) ve olası veri ihlallerinde 72 saat içinde Kurula bildirim yükümlülüğünü gözetin.
- **Hukuka uygun kaynaklar:** Kişisel veri sorgulamaya yönelik hukuka aykırı yazılım ve kaynaklar kullanılmamalıdır (Kurulun 2019/308 sayılı İlke Kararı). Derlemedeki maskeli (`...`) verileri dış kaynaklardan tamamlayarak kişileri yeniden tanınır kılmayın.

## Kaynak

Av. Hakan Dimdik, *Malpraktis (Tıbbi Kötü Uygulama) Davalarına İlişkin Emsal Kararlar*, 26.11.2026. Derleme karar pasajları içerir. Dilekçe atıfları için karar künyesini, ilgili gerekçeyi ve hükmü kararın resmî kaynağından kontrol edin. [Kaynak kapağı ve içindekiler](references/metin/00-kapak-ve-icindekiler-0001-0004.md)
