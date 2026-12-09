# ghi
cd /tmp
URL=$(curl -s https://api.github.com/repos/rustdesk/rustdesk/releases/latest \
  | grep browser_download_url \
  | grep 'x86_64.deb' \
  | cut -d '"' -f 4 | head -n 1)
echo "$URL"
wget "$URL" -O rustdesk.deb
sudo apt install -y ./rustdesk.deb

https://drive.google.com/file/d/1Ra7cx0G5sbogzwHZk_6bxfwtCujqPOIS/view?usp=sharing
