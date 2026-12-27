# Kar bahçesi

Tarayıcıda oynanan sakin, online kar oyunu: kızak, kartopu, kardan adam ve kendi kardan evin.

Adını yazan herkes aynı bahçede buluşur, hesap gerekmez. Canlı sohbet vardır (klavyede T).

| Düğme | Klavye | Ne yapar |
|---|---|---|
| ‹ › ve Zıpla | A, D, W | Yürür ve zıplar |
| Kartopu at | F | En yakın rakibi hedefler, basılı tutunca art arda atar |
| Top yuvarla | E | Topu yuvarlar, iter, kaldırır, üst üste koyar ya da bırakır |
| Topu fırlat | F | Elindeki büyük topu atar |
| Kızağa bin | S | Kızağa ya da arkadaşının arkasına biner, ateşe oturur, suya ve eve girer |
| Evim | | Ev mahallesindeki arsana götürür |

Kardan ev büyük kar topları getirilerek yapılır; içinde XOX, Dörtlü ve Hafıza oynanır. Ev, sahibinin tarayıcısında saklanır.
Gündüz ve gece Türkiye saatine göre değişir.

Oyuncular HiveMQ ve EMQX'in herkese açık MQTT aktarma sunucuları üzerinden buluşur. Oyundaki adlar, mesajlar ve konumlar gizli değildir.
Yerelde denemek için klasörü bir web sunucusuyla aç: `python -m http.server`
