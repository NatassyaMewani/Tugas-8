# Tugas-8
# Nama : Natassya Mewani
# NIM : 09011382530161
# Kelas : SKU3A

1. Buatlah program myprog.sh yang memproses parameter $1, nilai parameter harus berupa string : start  stop   status   restart  reload
   Bila buka dari string tersebut, maka berikan pesan eror.  Sempurnakan program di bawah ini untuk keperluan tersebut   #!/bin/sh   # See how we were called   case “$1” in   start)   echo “Ini adalah start”   ;;   stop)   echo “Ini adalah stop”   ;;   *)   echo $”Usage:$0 {start|stop|restart|reload|status}” ;; esac return

   <img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 08 05 08" src="https://github.com/user-attachments/assets/e948cc24-75ef-4118-bd26-7774fdb04577" />

1. Buat sebuah fungsi pada script confirm.sh yang memberikan konfirmasi jawaban Yes, No atau Continue. Jika jawaban Yes, maka beri nilai balik 0, No = 1 dan Continue = 2. Modifikasi kerangka program berikut untuk memenuhi permintaan tersebut.  #!/bin/sh   # Confirm whether we really want to run this service confirm() { local YES=”Y”    local NO=”N”    local CONT=”C”   while :   do   echo –n “(Y)es/(N)o/(C)ontinue? {Y] “   read answer   answer=`echo “$answer” | tr ‘[a-z]’ ‘[A-Z]’` if [ “$answer” = “” –0 “$answer” = $YES ]   then   return 0 elif …. Then return 2 elif then return 1 fi done } Test fungsi diatas dengan program berikut : $nano testp.sh confirm.sh confirm   if [ $? –eq 0 ]  then   echo “Jawaban YES OK” elif [ $? =eq 1 ]   then   echo “Jawaban NO” else echo “Jawaban CONTINUE”  fi Perhatikan baris pertama, adalah loading dari fungsi confirm yang terdapat di script confirm.sh. Setelah eksekusi script tersebut, maka fungsi confirm dapat digunakan.

Hasil pengujian jawaban Y.

<img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 08 04 35" src="https://github.com/user-attachments/assets/0b8a809f-8e66-4771-a085-186b91308b34" />

Hasil pengujian jawaban N.

<img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 08 03 34" src="https://github.com/user-attachments/assets/e0be6603-5293-4943-aad2-b4569afb3c08" />

Hasil pengujian jawaban C.
<img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 08 03 34" src="https://github.com/user-attachments/assets/e6997996-8823-49d9-bcfa-910b6cd9ce82" />

<img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 08 02 48" src="https://github.com/user-attachments/assets/35cc3767-95eb-4514-99eb-5fb739d3c234" />

<img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 08 03 10" src="https://github.com/user-attachments/assets/595af622-75ed-4348-83ac-b6ff0e3022c7" />
