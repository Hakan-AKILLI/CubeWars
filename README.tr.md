<p align="right">
  <a href="./README.md"><img src="https://img.shields.io/badge/EN-English-555555?style=flat-square" height="20" alt="English" /></a>
  <img src="https://img.shields.io/badge/TR-aktif-0A66C2?style=flat-square" height="20" alt="Türkçe" />
</p>

# CubeWars

**Unity** ve **C#** ile geliştirilmiş 3D birinci şahıs hayatta kalma (First-Person Survival Shooter) oyunu. Düşmanlar harita üzerindeki rastgele doğma noktalarından sürekli olarak belirip oyuncuyu takip eder; etkisiz hale getirilmeden önce 3 düşman oyuncuya ulaşırsa oyun sona erer.

## Özellikler

- **Birinci Şahıs Nişan & Arayüz:** Kilitli imleç ve dikeyde sınırlandırılmış kamera açısı (`-90°` ile `90°`) ile akıcı fare kamerası kontrolü (`Mouse X` / `Mouse Y`) ve Canvas UI nişangah.
- **Raycast Ateş Mekaniği & Silah Animasyonu:** `Fire1` tetiklendiğinde çalışan `Physics.Raycast` tabanlı anlık isabet (hitscan) ateşleme (`range = 100f`) ve `Animator` (`SetTrigger("Shoot")`) ile senkronize silah geri tepme animasyonu.
- **Sürekli Düşman Doğurma:** `GameManager` her 2 saniyede bir `Transform[] spawnPoints` dizisinden rastgele seçilen noktalarda düşman prefab'ı oluşturur.
- **Düşman Takip Yapay Zekası & Yok Olma Efekti:** `EnemyAI`, `FixedUpdate` içinde oyuncuyu takip edip oyuncuya yönelir (`LookAt`); düşman yok edildiğinde `Particle System.prefab` çalıştırılır ve 2 saniye sonra otomatik temizlenir.
- **Can & Game Over Sistemi:** Çarpışma tabanlı 3 vuruşluk oyuncu canı (`OnCollisionEnter`); `health <= 0` olduğunda Game Over ekranını açar, imleci serbest bırakır ve oyunu durdurur (`Time.timeScale = 0f`).
- **Oynanabilir Windows Sürümü:** [GitHub Releases (`v1.0.0`)](https://github.com/Hakan-AKILLI/CubeWars/releases) üzerinden bağımsız Windows derlemesi olarak sunulmaktadır.

## Teknolojiler

| Katman | Teknolojiler |
| --- | --- |
| Oyun Motoru | Unity |
| Dil | C# |
| Fizik & Çatışma | `Physics.Raycast`, `OnCollisionEnter` |
| Animasyon & Efekt | `Animator`, Particle System |
| Arayüz | Unity Canvas UI |
| Dağıtım | Windows Standalone Build (`v1.0.0`) |

## Kontroller

| Giriş | Eylem |
| --- | --- |
| Fare | Etrafa bakma ve nişan alma |
| Sol Tık (`Fire1`) | Ateş etme |

## Proje Yapısı

```text
CubeWars/
├── Assets/
│   ├── Scenes/
│   │   └── SampleScene.unity          # Ana oynanabilir arena sahnesi
│   ├── Scripts/
│   │   ├── PlayerContoller.cs         # Kamera kontrolü, raycast ateşleme, can ve Game Over
│   │   ├── EnemyAI.cs                 # Hedef takip hareketi ve ölüm parçacık efekti
│   │   └── GameManager.cs             # Zamanlanmış rastgele düşman doğurma
│   ├── Enemy.prefab                   # Düşman prefab'ı
│   ├── GunContoller.controller        # Silah Animator kontrolcüsü
│   └── Particle System.prefab         # Düşman yok olma parçacık efekti
├── Packages/
├── ProjectSettings/
└── README.md
```

## Kurulum ve Çalıştırma

### 1. Doğrudan Oyna (Windows)
[GitHub Releases](https://github.com/Hakan-AKILLI/CubeWars/releases) sayfasından **CubeWars v1.0.0 (Windows Build)** sürümünü indirin, arşivi çıkarın ve çalıştırılabilir dosyayı başlatın.

### 2. Unity Editöründe Çalıştırma
1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/Hakan-AKILLI/CubeWars.git
   ```
2. Klonlanan `CubeWars` klasörünü **Unity Hub** üzerinden açın.
3. `Assets/Scenes/SampleScene.unity` sahnesini yükleyip **Play** tuşuna basın.

## Yol Haritası

- [ ] Oyuncu hareketi (WASD ile yürüme ve zıplama)
- [ ] Skor / düşman öldürme sayacı ve aşamalı dalga zorluğu
- [ ] Ses efektleri ve arka plan müziği
- [ ] Duraklatma (Pause) ve yeniden başlatma menü arayüzü

## Yazar

Hakan Akıllı: [GitHub](https://github.com/Hakan-AKILLI) · [LinkedIn](https://www.linkedin.com/in/Hakan-AKILLI)
