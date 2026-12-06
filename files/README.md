# Folder file Excalidraw

Taruh file `.excalidraw` (hasil **Export → Excalidraw**) di folder ini.

File di sini di-mount read-only ke container nginx pada
`/usr/share/nginx/html/files`, lalu bisa dibuka otomatis lewat URL:

```
http://localhost:8080/#url=/files/nama-file.excalidraw
```

Contoh:

```bash
cp ~/Downloads/arsitektur.excalidraw ./files/
xdg-open 'http://localhost:8080/#url=%2Ffiles%2Farsitektur.excalidraw'
```

Catatan:

- Ini hanya sumber awal. Edit di browser tidak menulis balik ke file ini.
  Untuk menyimpan perubahan, gunakan **Export** dari aplikasi.
- Nama file dengan spasi harus di-URL-encode (`%20`).
- Setelah dimuat sekali, scene tersimpan di browser (local-first).
