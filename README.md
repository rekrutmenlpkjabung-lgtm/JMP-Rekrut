# JMP-Rekrut

Glosarium statis dengan database Supabase.

## Aktivasi Supabase

1. Buka Supabase project.
2. Pilih **SQL Editor**.
3. Jalankan isi `supabase_setup.sql`.
4. Buka **Authentication → Users**, lalu buat satu pengguna admin.
5. Salin UUID pengguna dari halaman Users.
6. Jalankan di SQL Editor:

```sql
insert into public.admins (user_id)
values ('UUID-PENGGUNA');
```

Akun tersebut dapat login dari tombol **Login Admin** pada halaman website.
Pengunjung biasa dapat membaca data, tetapi hanya admin yang dapat menambah, mengubah, atau menghapus data.
