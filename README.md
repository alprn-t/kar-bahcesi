# Kar bahçesi

Tarayıcıda oynanan online kar oyunu: kartopu savaşı ve birlikte kardan adam.

Adını yazan herkes aynı bahçede buluşur, hesap gerekmez. Canlı sohbet vardır (klavyede T).

| Düğme | Klavye | Ne yapar |
|---|---|---|
| ‹ › ve Zıpla | A, D, W | Yürür ve zıplar |
| Kartopu at | F | En yakın rakibi hedefler, basılı tutunca art arda atar |
| Top yuvarla | E | Topu yuvarlar, iter, kaldırır, üst üste koyar ya da bırakır |

Oyuncular HiveMQ ve EMQX'in herkese açık MQTT aktarma sunucuları üzerinden buluşur. Oyundaki adlar, mesajlar ve konumlar gizli değildir.
Yerelde denemek için klasörü bir web sunucusuyla aç: `python -m http.server`
