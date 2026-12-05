# WhatsApp Web shortcuts

Userscript Violentmonkey untuk shortcut keyboard di `web.whatsapp.com`.

## Cara pasang

1. Pasang [Violentmonkey](https://violentmonkey.github.io/) di browser.
2. Buka link script yang mau dipasang, lalu klik **Install**:
   - https://raw.githubusercontent.com/dzakihf/whatsapp-web-shortcuts/main/whatsapp-chat-nav.user.js
   - https://raw.githubusercontent.com/dzakihf/whatsapp-web-shortcuts/main/whatsapp-message-reply.user.js

## WhatsApp chat navigation

`whatsapp-chat-nav.user.js`:
- **Ctrl + ,** → chat sebelumnya (atas)
- **Ctrl + .** → chat berikutnya (bawah)

## WhatsApp message select + reply

`whatsapp-message-reply.user.js`, di dalam chat yang sedang terbuka:
- **Shift + Tab** (dari kotak ketik) → pilih bubble chat paling bawah
- **↑ / ↓** → navigasi native WhatsApp antar pesan
- **E** → edit pesan yang dipilih (hanya pesan sendiri, maks. 15 menit; kalau tidak bisa, bubble berkedip merah)
- **R** → reply pesan yang dipilih (kotak ketik langsung fokus)
- **Esc** (saat bubble terpilih) → kembali ke kotak ketik, chat tidak ditutup
- **Delete** → hapus pesan yang dipilih **untuk semua orang, tanpa konfirmasi**. Kalau tidak boleh (pesan orang lain / sudah terlalu lama) tidak ada yang dihapus dan bubble berkedip merah. Di chat "You" (Message yourself), yang memang tidak punya opsi itu, pesan dihapus biasa.

Tidak klik-klik menu: script memanggil fungsi internal WhatsApp Web langsung (`Cmd.sendRevokeMsgs`, `chat.composeQuotedMsg` + `ComposeBoxActions.focus`, modal `WAWebMessageEditFlow`). Kalau WhatsApp mengganti nama modulnya, lihat console (`[wa-kbd]`).
