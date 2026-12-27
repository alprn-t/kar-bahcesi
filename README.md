# Kar bahçesi

Tarayıcıda oynanan sakin, online kar oyunu: dev dağ, 4 kişilik teleferik, kayak, snowboard, kar motoru, kızak, buz pateni, kartopu, kardan adam ve kendi kardan evin.

Adını yazan herkes aynı bahçede buluşur, hesap gerekmez. Canlı sohbet vardır (klavyede T).

| Düğme | Klavye | Ne yapar |
|---|---|---|
| ‹ › ve Zıpla | A, D, W | Yürür ve zıplar |
| Kartopu at | F | En yakın rakibi hedefler, basılı tutunca art arda atar |
| Top yuvarla | E | Topu yuvarlar, iter, kaldırır, üst üste koyar ya da bırakır |
| Topu fırlat | F | Elindeki büyük topu atar |
| Kayak tak / Kızağa bin | S | Kayağı takar, kızağa, teleferiğe ya da arkadaşının yanına biner, ateşe oturur, suya ve eve girer |
| Kızak / Kayak / Snowboard / Motor | | Kullanacağın aracı değiştirir |
| Husky | | Peşinden gelir, kızağını çeker |
| Fener | | Gökyüzüne dilek feneri bırakır |
| Foto | | Geri sayıp fotoğraf çeker |
| Sohbet | T | Yazı kutusunu açar, Esc kapatır |
| Evim | | Ev mahallesindeki arsana götürür |

Kardan ev büyük kar topları getirilerek yapılır; içinde XOX, Dörtlü ve Hafıza oynanır. Ev, sahibinin tarayıcısında saklanır.
Kayarken gittiğin yöne basmak hızlandırır, ters yön frenler; havada Zıpla takla attırır. Pist süresi tarayıcında saklanır.
Zirvede sucuk ekmek, semaverde çay ve sahlep, bank ve ZİRVE yazısı vardır. Ateş başında ve zirvedeki bankta gitar, bağlama, kemençe, ney ve davul çalınır; hepsi Jingle Bells çalar. Birlikte çalanlar koro olur, biri ayrılınca diğerleri sürdürür.
Oyunda altın vardır: ayıyı yenmek (10 dakikada bir 500, arada 50), kardan adam 50, pist 20, yeni rekor 30, pistte takla 5, arkadaşını vurmak 1 altın kazandırır. Altınla yemek yenir, arkadaşa yemek ısmarlanır, ev süslenir, Mağaza’dan bere, mont ve motor alınır. Giriş yoktur: altınlar tarayıcıda durur, başka bilgisayara Mağaza’daki kodla taşınır.

Zirvenin solunda altı yöresel lokanta vardır (Erzurum, Trabzon, Gaziantep, Kayseri, İzmir, Bursa): masaya oturulur, menüden yemek seçilir. Horon meydanında birlikte horon tepilir, beş dakikada bir şov olur.
Buzda yakındaki oyuncu ittirilebilir. En sağdaki ormanın derininde herkesin ortak gördüğü bir ayı uyanır. Tek başına da yenilebilir ama güçlüdür: karşısındaki kişi sayısı arttıkça canı da artar, zamanla iyileşir; şaha kalkıp saldırır (üstünden zıplanır), yakınındakileri ittirir, yoruldukça daha uzağa iter. Hep birlikte kartopu atılınca gider, 10 saniye dinlenip döner. Büyük top daha çok yorar.
Ev sahibi evini ışık, halı ve sobayla süsler.
Gündüz ve gece Türkiye saatine göre değişir.

Oyuncular HiveMQ ve EMQX'in herkese açık MQTT aktarma sunucuları üzerinden buluşur. Oyundaki adlar, mesajlar ve konumlar gizli değildir.
Yerelde denemek için klasörü bir web sunucusuyla aç: `python -m http.server`
