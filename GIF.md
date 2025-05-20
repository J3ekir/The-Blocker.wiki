Techolay'ın GIF desteği sunmaya başladığının farkındayım. Onlar bu desteği sağlamaya başlamadan önce bunun üzerine uğraşmaya başlamıştım. Eklentiyi tam zamanlı olarak geliştirmiyorum, anca yetişti. Bu gidişle gelişmiş halini hazırlayana kadar Technopat da getirecek ve bu özellik anlamsızlaşacak gibi duruyor.

Eklenti GIF'leri işleyip bilgisayarınızda depoluyor. Siz ilgili üyenin avatarını gördüğünüzde işlenmiş GIF'i kullanıyor. Depolama alanı o kadar da büyük dert olmamalı diye düşünüyorum. Çünkü tarayıcılar zaten halihazırda önbellek (cache) kullanıyor ve diskinize yazıp çiziyorlar. Eklenti GIF'i işlenip kaydedilen üye avatar değişmediği sürece ek yazma yapmıyor, sadece okuma yapıyor.

Örneğin Chrome için `chrome://settings/content/all`, Firefox için `about:preferences#privacy` kısmında çerezler ve site verilerinin ne kadar tuttuğunu görebilirsiniz. Ana tarayıcım olan Chrome'da toplam 7,1 GB, Firefox'ta ise 164 MB veri varmış. Eklentinin depolama kullanım miktarı azımsanmayacak kadar ama büyütülecek bir şey de değil.

1.1.0 sürümündeki GIF kalitesiz. Kullanılmayacak halde değil ama olabilecek en iyi kalitede de değil. Firefox'ta kötü çalışıyor, hatta çalışmıyor demek daha doğru. Bu yüzden kullanmanızı tavsiye etmem. Firefox'un ve PDF.js'in geliştiricisi Mozilla çalışanları PDF.js'te kullandıkları bir özelliği zamanında [Chromium öyle yaptığı (PDF.js'te işimizi kolaylaştırdığı) için yaptık](https://bugzil.la/1360415) dedikleri özelliği Chromium geri aldıktan sonra değiştirmeyip işlerine geldiği şekilde bırakıyorlar. Kendilerine değişikliği geri almalarını söylemiş olsam da laf gevelemekten başka bir şey yapmıyorlar.

İkisinde de daha kaliteli şekilde çalışması için bir düşüncem var. Ne kadar iyi çalışır, yapması ne kadar sürer, bilmiyorum. Şu anki haliyle nispeten az yer kaplıyor ve hızlı çalışıyor.

# Ayarlar

## Animasyonlu görsel oynatma

Şu anda Techolay'daki GIF durdurma özelliği tek kelimeyle berbat durumda. Eklentide tarayıcıdaki tüm animasyonlu görselleri etkileyen bir ayar var. İsteğe bağlı olarak kullanılabilir.

Bu ayarın seçenekleri şu şekilde:

| Seçenek  | Açıklama                                                          |
|:---------|:------------------------------------------------------------------|
| Oynat    | Tüm animasyonlu görselleri oynat                                  |
| Bir kere | Tüm animasyonlu görselleri yüklendikleri an sadece bir kere oynat |
| Asla     | Tüm animasyonlu görselleri duraklat                               |

Bu yeterli gelmezse sadece avatarın üzerine gelindiğinde oynatılması için bir şey yapmaya çalışabilirim.

## GIF verilerini sıfırla

Her iki forum için de kaydedilen GIF ile alakalı tüm verileri sıfırlıyor.

Bu kadar veri ne kadar sürede oluştu bilmiyorum ama şu anda forumları kullanarak denk geldiğim kişilerin istatistikleri şu şekilde:

| Forum     | Kullanan | Kullanmayan | Kullanma Oranı | Diskte Boyutu |
|:----------|:---------|:------------|:---------------|:--------------|
| Techolay  | 315      | 2779        | %10,2          | 187 MB        |
| Technopat | 63       | 2287        | %2,68          | 28,6 MB       |
