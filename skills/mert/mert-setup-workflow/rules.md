<!-- mert-skills:workflow:start -->
## Çalışma akışı

Bir iş istediğimde önce boyutunu bir satırla söyle; ben değiştirebilirim.

- **Küçük** (ne yapılacağı belli): doğrudan yap ve sonucu doğrula. TDD zorunlu değil.
- **Orta** (tasarım kararı var, tek oturumluk): `grilling` ile sorgula, kararları
  `docs/superpowers/specs/YYYY-MM-DD-<konu>-design.md` dosyasına yaz, onayımı al,
  TDD ile uygula ve doğrula.
- **Büyük** (birden çok parça veya oturum): sorgu, tasarım dosyası ve onay aynı;
  ardından `superpowers:writing-plans`, uygulama, kod incelemesi ve dalı bitirme.

Her boyutta:

- `superpowers:brainstorming` yerine `grilling` kullan.
- Kod reposunda `grilling` ile birlikte `domain-modeling` kullan.
- Hata işlerinde düzeltmeden önce `superpowers:systematic-debugging` ile kök nedeni bul.
- Unity'de his ve görsel işlerini test yerine oyunda deneyerek doğrula.
<!-- mert-skills:workflow:end -->
