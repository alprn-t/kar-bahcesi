# Kar bahçesi

Tarayıcıda oynanan sakin, online kar oyunu: dev dağ, teleferik, kayak, kızak, kartopu, kardan adam ve kendi kardan evin.

Adını yazan herkes aynı bahçede buluşur, hesap gerekmez. Canlı sohbet vardır (klavyede T).

| Düğme | Klavye | Ne yapar |
|---|---|---|
| ‹ › ve Zıpla | A, D, W | Yürür ve zıplar |
| Kartopu at | F | En yakın rakibi hedefler, basılı tutunca art arda atar |
| Top yuvarla | E | Topu yuvarlar, iter, kaldırır, üst üste koyar ya da bırakır |
| Topu fırlat | F | Elindeki büyük topu atar |
| Kayak tak / Kızağa bin | S | Kayağı takar, kızağa, teleferiğe ya da arkadaşının yanına biner, ateşe oturur, suya ve eve girer |
| Kayak / Kızak | | Kullanacağın aracı seçer |
| Sohbet | T | Yazı kutusunu açar, Esc kapatır |
| Evim | | Ev mahallesindeki arsana götürür |

Kardan ev büyük kar topları getirilerek yapılır; içinde XOX, Dörtlü ve Hafıza oynanır. Ev, sahibinin tarayıcısında saklanır.
Kayarken gittiğin yöne basmak hızlandırır, ters yön frenler; havada Zıpla takla attırır. Pist süresi tarayıcında saklanır.
Gündüz ve gece Türkiye saatine göre değişir.

Oyuncular HiveMQ ve EMQX'in herkese açık MQTT aktarma sunucuları üzerinden buluşur. Oyundaki adlar, mesajlar ve konumlar gizli değildir.
Yerelde denemek için klasörü bir web sunucusuyla aç: `python -m http.server`
