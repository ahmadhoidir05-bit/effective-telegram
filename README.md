#!/usr/bin/env bash
# ML Login Simulator + Auto Open MLBB (Mode peretasan by hoidir)

# Preset data akun target (bisa diganti dinamis dari input)
ID_TARGET_EXPECTED="masukan ID target"
SERVER_EXPECTED="Masukan server"
PRESET_RANK="unknown"
PRESET_LEVEL="unknown"
PRESET_COUNTRY="unknown"
PRESET_TOP_HERO="unknown"
PRESET_TOP_HERO_SCORE="unknown"
PRESET_HERO="unknown"

# Warna
green(){ echo -e "\e[32m$1\e[0m"; }
yellow(){ echo -e "\e[33m$1\e[0m"; }
cyan(){ echo -e "\e[36m$1\e[0m"; }
red(){ echo -e "\e[31m$1\e[0m"; }
white(){ echo -e "\e[37m$1\e[0m"; }

clear
cyan "=============================================="
green "            MLBB LOGIN CHECKER"
cyan "=============================================="
echo
sleep 0.6

yellow "Masukkan ID MLBB:"
read -p "> " INPUT_ID
yellow "Masukkan Server (contoh: 19334):"
read -p "> " INPUT_SERVER
echo

cyan "[+] Menghubungkan ke endpoint autentikasi..."
for i in $(seq 1 36); do
  printf "\rConnecting: ["
  for j in $(seq 1 $i); do printf "#"; done
  for k in $(seq $i 36); do printf "-"; done
  printf "] %d%%" $((i*100/36))
  sleep 0.04
done
echo
sleep 0.6

cyan "[+] Mengautentikasi token..."
sleep 0.7

green "----- INIT AUTH MATRIX -----"
for r in {1..20}; do
  LINE=""
  for c in {1..60}; do LINE="${LINE}$((RANDOM%2))"; done
  echo -e "\e[32m$LINE\e[0m"
  sleep 0.02
done
echo
sleep 0.4

red "!!! FIREWALL RESPONSE: 0xA3F1 !!!"
sleep 0.3
red "OVERRIDE: CORE-ACCESS ENABLED"
sleep 0.5

for i in {1..4}; do
  echo -e "\e[41m   ACCESSING MLBB USER DATABASE   \e[0m"
  sleep 0.14
  echo -e "\e[47m   RETRIEVING PROFILE METADATA    \e[0m"
  sleep 0.14
done
echo
sleep 0.6

cyan "[✓] Profil ditemukan."
echo "--------------------------------------------------"
green "              AKUN TERDETEKSI"
echo "--------------------------------------------------"
printf "ID        : %s (%s)\n" "$INPUT_ID" "$INPUT_SERVER"
printf "Rank      : %s\n" "$PRESET_RANK"
printf "Level     : %s\n" "$PRESET_LEVEL"
printf "Negara    : %s\n" "$PRESET_COUNTRY"
printf "Top Hero  : %s (%s)\n" "$PRESET_TOP_HERO" "$PRESET_TOP_HERO_SCORE"
printf "Hero utama: %s\n" "$PRESET_HERO"
echo "--------------------------------------------------"
sleep 0.7

cyan "Menjalankan Deep Global Scan..."
for i in $(seq 1 24); do
  printf "[GLB-%02d] PING %03d.%03dms\r" "$i" "$((RANDOM%999))" "$((RANDOM%999))"
  sleep 0.06
done
echo
sleep 0.6

white "=============================================="
green "     ★  NOTIFIKASI MLBB  ★"
white "=============================================="
yellow "Akun telah berhasil login ✓"
white "=============================================="
sleep 1

msg="Sistem: Verifikasi selesai. Sinkronisasi data lengkap."
for ((i=0;i<${#msg};i++)); do printf "%s" "${msg:$i:1}"; sleep 0.03; done
echo -e "\n"
sleep 0.7

green "████████████████████████████████████████"
green "██   LOGIN CHECK COMPLETE — STATUS: OK   ██"
green "████████████████████████████████████████"
sleep 1

###############################################
###  SIMULASI HACKER MODE + INFO AKUN       ###
###############################################
cyan "[!] Mengakses sistem keamanan MLBB..."
sleep 0.6
red ">> FIREWALL BYPASS INITIATED..."
sleep 0.4
red ">> Injecting spoofed credentials..."
sleep 0.5
red ">> Elevating privileges to ROOT_ACCESS..."
sleep 0.6
green "[✓] Akses sistem berhasil diperoleh."
sleep 0.4
cyan "[+] Menyusup ke database akun target..."
sleep 0.6

green "██████████████████████████████████████████████████████████████████████████"
green "██                        DATABASE USER PROFILE DUMP                    ██"
green "██████████████████████████████████████████████████████████████████████████"
printf "\n"
sleep 0.4

cyan ">> ID Target     : $ID_TARGET_EXPECTED"
cyan ">> Server        : $SERVER_EXPECTED"
cyan ">> Rank          : $PRESET_RANK"
cyan ">> Level         : $PRESET_LEVEL"
cyan ">> Negara        : $PRESET_COUNTRY"
cyan ">> Top Hero      : $PRESET_TOP_HERO"
cyan ">> Hero Score    : $PRESET_TOP_HERO_SCORE"
cyan ">> Hero Utama    : $PRESET_HERO"
sleep 0.6
echo
green "[✓] Data akun berhasil diambil dan disinkronkan."
sleep 0.5

for i in {1..6}; do
  echo -e "\e[31m[##] SYSTEM GLITCH DETECTED...\e[0m"
  sleep 0.05
  echo -e "\e[34m[##] SYSTEM GLITCH DETECTED...\e[0m"
  sleep 0.05
done
clear

cyan "[+] Menyuntikkan runtime MLBB..."
for i in $(seq 1 30); do
  printf "\rInjecting: ["
  for j in $(seq 1 $i); do printf "#"; done
  for k in $(seq $i 30); do printf "-"; done
  printf "] %d%%" $((i*100/30))
  sleep 0.04
done
echo
sleep 0.5

cyan "[✓] Sinkronisasi runtime selesai."
sleep 0.4
cyan "[✓] Menjalankan handshake ke server MLBB..."
sleep 0.6
green ">>> AKSES DIBERIKAN — MELUNCURKAN GAME <<<"
sleep 0.8

# 🔊 Beep + Getaran (opsional)
echo -ne "\007"
command -v termux-vibrate >/dev/null && termux-vibrate -d 300

# Buka MLBB
am start -n com.mobile.legends/com.mobile.legends.MLMainActivity >/dev/null 2>&1

green "Done. Mobile Legends sedang dibuka..."
echo
