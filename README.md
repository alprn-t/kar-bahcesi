# Kar bahçesi

Tarayıcıda oynanan online kar oyunu: kartopu savaşı ve birlikte kardan adam.

Sayfayı açan herkes aynı bahçede buluşur, giriş gerekmez.

| Düğme | Klavye | Ne yapar |
|---|---|---|
| ‹ › ve Zıpla | A, D, W | Yürür ve zıplar |
| Kartopu at | F | En yakın rakibi hedefler, basılı tutunca art arda atar |
| Top yuvarla | E | Topu yuvarlar, iter, kaldırır, üst üste koyar ya da bırakır |

Oyuncular HiveMQ ve EMQX'in herkese açık MQTT aktarma sunucuları üzerinden buluşur. Oyundaki adlar ve konumlar gizli değildir.
Yerelde denemek için klasörü bir web sunucusuyla aç: `python -m http.server`
