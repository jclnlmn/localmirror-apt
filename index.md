# airplay-mirror apt repository

Add the signing key and the repo, then install normally:

```sh
curl -fsSL https://jclnlmn.github.io/airplay-mirror-apt/pubkey.asc | sudo gpg --dearmor -o /usr/share/keyrings/airplay-mirror.gpg
echo "deb [signed-by=/usr/share/keyrings/airplay-mirror.gpg] https://jclnlmn.github.io/airplay-mirror-apt stable main" | sudo tee /etc/apt/sources.list.d/airplay-mirror.list
sudo apt update
sudo apt install airplay-mirror
```
