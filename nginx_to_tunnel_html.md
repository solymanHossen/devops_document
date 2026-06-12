# প্রয়োজনীয় টুলস ইনস্টল
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring -y

# Nginx এর অফিসিয়াল সাইনিং কি (Key) যোগ করা
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null

# রিপোজিটরি যোগ করা
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list

# ইনস্টলেশন
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx